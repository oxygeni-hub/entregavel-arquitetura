# Projeto Final — Arquitetura do RangoJá (app de delivery)

Documentação completa da arquitetura de um marketplace de delivery: análise do cenário, requisitos não-funcionais, atributos de qualidade priorizados (ISO/IEC 25010), Diagrama de Componentes, Diagrama de Implantação, decisões justificadas, apresentação e rubrica de peer review.

Disciplina de **Arquitetura de Software** — Oxygeni Hub. Entrega 100% conceitual, sem código.

**Integrantes:** [Integrante 1] · [Integrante 2] · [Integrante 3] · [Integrante 4]

> **Sobre o cenário.** O enunciado prevê uma descrição de sistema entregue pelo professor. Este grupo trabalhou com a descrição em [`docs/descricao-do-sistema.md`](docs/descricao-do-sistema.md), **elaborada pelo grupo** no formato de um briefing de cliente. Volumes, equipe, orçamento e prazos são **premissas fictícias**, usadas para que cada requisito tenha uma meta mensurável.

---

## Sumário

- [Resumo da arquitetura](#resumo-da-arquitetura)
- [Parte 1 — Análise do cenário e requisitos](#parte-1--análise-do-cenário-e-requisitos)
- [Parte 2 — Documentação arquitetural](#parte-2--documentação-arquitetural)
- [Parte 3 — Apresentação e peer review](#parte-3--apresentação-e-peer-review)
- [Parte 4 — Reflexão](#parte-4--reflexão)
- [Estrutura do repositório](#estrutura-do-repositório)

---

## Resumo da arquitetura

O RangoJá é um **monolito modular** (API Core, com 8 módulos) acompanhado de **dois componentes separados** onde o perfil de carga é diferente: um **Serviço de Tempo Real** (WebSocket, para o rastreamento do entregador e o alerta de novos pedidos) e um **Worker de Notificações** (push, SMS e e-mail). Os componentes se comunicam por **eventos assíncronos** (Amazon SNS + SQS). Tudo roda em **serviços gerenciados da AWS**, em **duas zonas de disponibilidade** da região de São Paulo.

Em uma frase: **o menor número de partes que ainda atende aos requisitos críticos**, porque a equipe tem 6 desenvolvedores, o orçamento é limitado e o MVP precisa estar no ar em 6 meses.

| Atributo nº 1 | Estilo | Implantação | Maior custo assumido |
|---|---|---|---|
| Disponibilidade no horário de pico | Monolito modular + tempo real e notificações separados, comunicando por eventos | AWS gerenciada (ECS Fargate, RDS, ElastiCache), Multi-AZ, região sa-east-1 | Uma queda da região inteira da AWS não é coberta (risco aceito, ver D-05) |

---

## Parte 1 — Análise do cenário e requisitos

### 1.1 Leitura do cenário

O briefing descreve um marketplace com **três tipos de usuário** (cliente, restaurante, entregador), dinheiro envolvido em toda transação e **demanda concentrada no jantar**: de 500 a 1.500 pedidos/hora entre 19h e 21h, com picos de até 3× em eventos como final de campeonato. As frases do cliente revelam o que é crítico para o negócio:

| O cliente disse | O que isso significa para a arquitetura |
|---|---|
| *"Se o app cair numa sexta à noite, o restaurante volta para o concorrente."* | Disponibilidade no pico é o atributo nº 1. |
| *"O restaurante não pode perder pedido. O alerta tem que tocar na hora."* | Entrega garantida de eventos + canal em tempo real para o painel. |
| *"Não queremos guardar cartão de ninguém."* | Tokenização no gateway: dados de cartão nunca passam pelos nossos servidores. |
| *"A busca tem que ser instantânea."* | Meta de latência na busca, com cache. |
| *"Temos que lançar em 6 meses e começar a expandir logo depois."* | Poucas partes móveis agora, mas com fronteiras que permitam crescer. |

### 1.2 Restrições

Restrições não são negociáveis: elas limitam as opções de arquitetura antes mesmo de comparar estilos.

| ID | Restrição | Impacto na arquitetura |
|---|---|---|
| C-01 | **Equipe pequena:** 6 desenvolvedores, só 1 com experiência em infraestrutura, sem plantão 24h | Poucos artefatos para implantar (3) e serviços gerenciados no lugar de servidores próprios. Microsserviços completos e Kubernetes ficam fora. |
| C-02 | **Orçamento:** teto de R$ 15 mil/mês em infraestrutura | Sem Kafka próprio, sem multirregião, sem servidores ociosos. A escala automática tem teto configurado. |
| C-03 | **Prazo:** MVP em 6 meses | Estilo e tecnologias que a equipe domina; nada de infraestrutura que precise ser construída do zero. |
| C-04 | **Nuvem:** AWS (créditos promocionais) | Serviços AWS. Aceitamos dependência do fornecedor (lock-in). |
| C-05 | **LGPD:** dados pessoais e de localização | Dados armazenados no Brasil (sa-east-1), criptografia, prazo de retenção para o histórico de localização. |
| C-06 | **PCI-DSS:** pagamentos com cartão | Dados de cartão nunca passam pelos nossos servidores (tokenização no gateway), o que reduz o escopo de conformidade. |
| C-07 | **Integrações obrigatórias:** gateway de pagamento, mapas, push e SMS | Dependências externas exigem timeouts, retentativas e degradação controlada. |
| C-08 | **Operação** das 10h às 2h, todos os dias | Deploy sem indisponibilidade; manutenções planejadas entre 2h e 10h. |

### 1.3 Requisitos Não-Funcionais (RNFs)

Cada RNF tem uma meta verificável e está ligado a um atributo e subcaracterística da ISO/IEC 25010.

| ID | Requisito (com meta mensurável) | Atributo ISO 25010 · subcaracterística |
|---|---|---|
| RNF-01 | O fluxo "buscar → pedir → pagar" fica disponível **99,9% do tempo** no horário de operação, medido por mês (no máximo ~29 min fora do ar por mês). | Confiabilidade · Disponibilidade |
| RNF-02 | A falha de uma zona de disponibilidade (data center) **não interrompe pedidos por mais de 5 minutos**, sem perda de pedidos já confirmados. | Confiabilidade · Tolerância a falhas, Recuperabilidade |
| RNF-03 | A **busca de restaurantes** responde em **até 200 ms** no percentil 95 (medido no servidor). | Eficiência de Desempenho · Comportamento temporal |
| RNF-04 | A **confirmação do pedido** responde em **até 800 ms** no p95, sem contar o tempo de resposta do gateway de pagamento. | Eficiência de Desempenho · Comportamento temporal |
| RNF-05 | O **alerta de novo pedido** chega ao painel do restaurante em **até 3 s** (p95) após o pagamento aprovado, e **nenhum pedido pode se perder** no caminho. | Eficiência de Desempenho · Comportamento temporal; Confiabilidade · Maturidade |
| RNF-06 | A posição do entregador aparece no app do cliente com **no máximo 10 s de atraso**. | Eficiência de Desempenho · Comportamento temporal |
| RNF-07 | O sistema suporta **4.500 pedidos/hora** (3× o pico previsto para 12 meses) **sem intervenção manual**. | Eficiência de Desempenho · Capacidade |
| RNF-08 | Dados de cartão **nunca trafegam nem ficam armazenados** nos servidores do RangoJá. | Segurança · Confidencialidade |
| RNF-09 | Dados pessoais e de localização são criptografados **em trânsito (TLS 1.2+) e em repouso**. O histórico de localização é apagado após **90 dias** (premissa, a validar com o jurídico). | Segurança · Confidencialidade |
| RNF-10 | Toda alteração de pedido, pagamento e repasse fica registrada com **autor, data e hora** (trilha de auditoria). | Segurança · Não repúdio, Responsabilização |
| RNF-11 | Deploy **sem indisponibilidade**, concluído em **até 15 minutos**, podendo ocorrer **todo dia**. | Manutenibilidade · Modificabilidade |
| RNF-12 | Nenhum módulo lê ou grava dados de outro módulo diretamente; a regra é **verificada automaticamente** no pipeline de CI. | Manutenibilidade · Modularidade |
| RNF-13 | A falha de um serviço externo de apoio (mapas, push, SMS) **não impede a criação de pedidos**. | Confiabilidade · Tolerância a falhas |

### 1.4 Atributos de qualidade priorizados

Priorizar é decidir **o que vence quando dois atributos entram em conflito**. A ordem abaixo é a regra de desempate que o grupo usou em todas as decisões da Parte 2.

| # | Atributo (ISO 25010) | Meta principal | Por que nesta posição |
|:---:|---|---|---|
| **1** | **Confiabilidade** (disponibilidade e tolerância a falhas) | 99,9% no horário de operação; falha de uma zona não para os pedidos por mais de 5 min (RNF-01, 02, 05, 13) | É o que o cliente mais teme: **cada minuto fora do ar no jantar é receita perdida e restaurante migrando para o concorrente**. Em marketplace, a confiança do restaurante é o ativo mais difícil de reconquistar. |
| **2** | **Eficiência de Desempenho** (comportamento temporal e capacidade) | Busca ≤ 200 ms; alerta ao restaurante ≤ 3 s; 4.500 pedidos/hora (RNF-03 a 07) | A demanda é concentrada: **duas horas por dia geram a maior parte da receita**. Cliente com fome desiste de um app lento, e o pico de evento não avisa antes. |
| **3** | **Segurança** (confidencialidade, integridade, responsabilização) | Cartão nunca passa por nós; dados criptografados; auditoria (RNF-08 a 10) | Os requisitos de segurança são **todos obrigatórios** e não entram em negociação. Ficam em 3º apenas como regra de desempate, porque a decisão de não processar cartão (tokenização, D-06) já elimina o maior risco do sistema. |
| **4** | **Manutenibilidade** (modularidade e modificabilidade) | Deploy diário sem parada; fronteiras entre módulos verificadas (RNF-11, 12) | Com 6 desenvolvedores e prazo de 6 meses, **a velocidade da equipe é o recurso mais escasso**. A modularidade também é o que permite crescer depois sem reescrever. |

**Atributos conscientemente rebaixados.** Também é decisão o que *não* é prioridade:

- **Portabilidade:** aceitamos depender da AWS (C-04). Trocar de nuvem custaria reescrever a implantação, mas não a lógica de negócio.
- **Compatibilidade:** só os apps do próprio RangoJá consomem a API. Não há parceiros externos integrando.
- **Usabilidade:** é essencial para o produto, mas é tratada no design de interface, não na arquitetura.

> *Nota sobre a norma:* usamos os nomes da ISO/IEC 25010:2011, os mais comuns no material da disciplina. A revisão de 2023 renomeou algumas características (por exemplo, Usabilidade passou a se chamar "Capacidade de interação"), sem alterar as que priorizamos.

---

## Parte 2 — Documentação arquitetural

### 2.1 Estilo escolhido e por quê

**Monolito modular** para o núcleo de negócio, com **dois componentes separados** e **comunicação por eventos** entre eles.

- **Por que não microsserviços?** Com 6 desenvolvedores (C-01), cada serviço a mais é um pipeline, um painel de monitoramento e uma fonte de falha de rede para a mesma equipe cuidar. O volume previsto (até 4.500 pedidos/hora) cabe com folga num núcleo único que escala horizontalmente.
- **Por que não um monolito simples?** Rastreamento e alertas mantêm **milhares de conexões abertas** e escalam pelo número de conexões, não de requisições. Notificações dependem de provedores externos lentos ou instáveis. Separar essas duas partes impede que um problema nelas derrube a criação de pedidos (RNF-13).
- **Por que módulos com fronteiras rígidas?** Para que, se o RangoJá crescer muito, um módulo (por exemplo, Pedidos) possa virar um serviço próprio **sem reescrever o sistema**.

> **Comparação com a atividade-01.** No diagrama do iFood ([atividade-01](../atividade-01/)) usamos microsserviços, e faz sentido: escala nacional, centenas de engenheiros. O RangoJá tem o mesmo domínio, mas **outras restrições**. Por isso a arquitetura é outra: o estilo certo depende dos requisitos e das restrições, não do tipo de aplicativo.

### 2.2 Diagrama de Componentes

![Diagrama de Componentes do RangoJá](diagramas/diagrama-componentes.png)

*Arquivo vetorial: [`diagramas/diagrama-componentes.svg`](diagramas/diagrama-componentes.svg)*

#### Componentes e responsabilidades

| Componente | Tipo | Responsabilidade | Interface oferecida |
|---|---|---|---|
| **App Cliente** | Cliente (Android/iOS) | Busca, carrinho, pagamento, acompanhamento e avaliação | — |
| **Painel do Restaurante** | Cliente (web SPA) | Recebe pedidos com alerta sonoro, atualiza status, gerencia cardápio e consulta repasses | — |
| **App Entregador** | Cliente (Android) | Recebe e aceita corridas, envia GPS a cada 5 s, confirma a entrega | — |
| **API Core** | Monolito modular | Todas as regras de negócio, divididas em 8 módulos (abaixo) | API REST (HTTPS/JSON) |
| **Serviço de Tempo Real** | Serviço | Mantém as conexões WebSocket; recebe GPS; envia posição ao cliente e alertas ao restaurante | WebSocket (WSS `/ws`) |
| **Worker de Notificações** | Processo em segundo plano | Consome eventos e envia push, SMS e e-mail, com retentativa | Consome a fila `fila-notificacoes` |
| **Barramento de Eventos** | Mensageria (SNS + SQS) | Distribui eventos de negócio para os consumidores, com fila de mensagens mortas (DLQ) | Tópico `eventos-pedido` |
| **PostgreSQL + PostGIS** | Banco relacional | Dados de negócio, um schema por módulo; consultas geográficas | SQL |
| **Redis** | Cache em memória | Cache de cardápio, posições dos entregadores (GEO) e pub/sub entre as instâncias do Tempo Real | Protocolo Redis |
| **Armazenamento S3** | Objetos | Fotos de cardápio e arquivos do painel web | HTTPS |

#### Módulos do API Core

| Módulo | Responsabilidade |
|---|---|
| Identidade e Acesso | Cadastro e login por código SMS, emissão de tokens JWT, perfis e permissões |
| Catálogo e Busca | Restaurantes, cardápios, fotos e horários; busca por proximidade (PostGIS) com cache no Redis |
| Pedidos | Carrinho e ciclo de vida do pedido (criado → aceito → pronto → a caminho → entregue/cancelado) |
| Pagamentos | Cobrança no gateway com cartão tokenizado ou Pix, webhook de confirmação, estornos e conciliação |
| Despacho | Encontra entregadores próximos (Redis GEO), oferece a corrida e calcula o tempo estimado (ETA) |
| Repasses | Comissão por pedido, extratos e repasse semanal (tarefa agendada) |
| Avaliações | Notas e comentários sobre restaurante e entregador |
| Publicador de Eventos | Grava cada evento numa tabela *outbox* **na mesma transação** da mudança de negócio e depois o publica no barramento |

#### Como os componentes se comunicam

| De → Para | Forma | Síncrono? | Exemplo |
|---|---|:---:|---|
| Apps → API Core | REST (HTTPS/JSON) | Sim | Buscar restaurantes, criar pedido |
| Apps ↔ Tempo Real | WebSocket (WSS) | Conexão contínua | GPS do entregador; posição para o cliente; alerta ao restaurante |
| Entre módulos do API Core | Chamada em memória, por interface | Sim | Pedidos pede ao Pagamentos a cobrança |
| API Core → Barramento | Evento (padrão Outbox) | Não | `pedido_criado` |
| Barramento → Tempo Real / Worker | Fila SQS | Não | Alerta ao restaurante; push "saiu para entrega" |
| Gateway → API Core | Webhook (HTTPS) | Não | Confirmação do Pix |
| API Core → Mapas / Gateway | HTTPS com timeout e retentativa | Sim | Calcular ETA; criar cobrança |

**Eventos publicados:** `codigo_verificacao_solicitado`, `pedido_criado`, `pagamento_aprovado`, `pagamento_recusado`, `pedido_aceito`, `pedido_pronto`, `entregador_atribuido`, `pedido_entregue`, `pedido_cancelado`.

**Por que o padrão Outbox?** Se o API Core gravasse o pedido e depois publicasse o evento em dois passos, uma queda entre eles faria o restaurante nunca ser avisado. Com o Outbox, pedido e evento são gravados juntos ou nenhum dos dois é gravado. O evento pode chegar duas vezes, então os consumidores são **idempotentes**: ignoram um evento que já processaram (RNF-05).

### 2.3 Diagrama de Implantação

![Diagrama de Implantação do RangoJá](diagramas/diagrama-implantacao.png)

*Arquivo vetorial: [`diagramas/diagrama-implantacao.svg`](diagramas/diagrama-implantacao.svg)*

#### Nós de infraestrutura

| Nó | Função | Por que este |
|---|---|---|
| **CloudFront + AWS WAF** | Entrada única: TLS, cache de conteúdo estático, regras contra abuso e limite de requisições | Protege a borda e reduz carga e latência (RNF-03) sem servidor para manter |
| **Route 53** | DNS | Gerenciado, integrado ao CloudFront |
| **Application Load Balancer** | Distribui `/api` e `/ws` entre as tarefas nas duas zonas; verifica a saúde das tarefas | Suporta WebSocket; tira do ar automaticamente uma tarefa com problema |
| **ECS Fargate (2 zonas)** | Executa os 3 contêineres: `api-core`, `tempo-real`, `worker-notificacoes` | Contêineres sem gerenciar servidores nem cluster Kubernetes (C-01) |
| **RDS PostgreSQL Multi-AZ** | Banco primário em uma zona, standby síncrono na outra | Failover automático sem perda de dados confirmados (RNF-02) |
| **ElastiCache Redis** | Primário e réplica em zonas diferentes | Cache e GEO com baixa latência; réplica promovida em caso de falha |
| **SNS + SQS** | Barramento de eventos com DLQ | Gerenciado e cobrado por uso: mais barato que manter Kafka para este volume (C-02) |
| **EventBridge Scheduler** | Dispara a tarefa `job-repasse` toda segunda às 3h | O repasse roda fora do horário de operação, sem servidor dedicado |
| **NAT Gateway** | Saída das sub-redes privadas para os serviços externos | As tarefas ficam sem IP público |
| **Secrets Manager · CloudWatch · ECR** | Segredos, observabilidade (logs, métricas, alarmes) e registro de imagens | Serviços gerenciados de apoio |
| **GitHub Actions** | CI/CD: testa, gera a imagem, publica no ECR e atualiza o ECS (substituição gradual das tarefas) | Deploy sem parada (RNF-11) |

#### Consistência: onde cada componente roda

Todo componente do Diagrama de Componentes tem um lugar no Diagrama de Implantação:

| Componente | Nó de implantação | Artefato |
|---|---|---|
| App Cliente | Smartphone do Cliente | `app-cliente` (.aab / .ipa) |
| App Entregador | Smartphone do Entregador | `app-entregador` (.aab) |
| Painel do Restaurante | Executa no navegador do restaurante; arquivos hospedados no S3 e servidos pelo CloudFront | `painel-restaurante` (build estático) |
| API Core (8 módulos) | ECS Fargate nas duas zonas | `api-core` (contêiner) |
| Repasses (execução semanal) | Tarefa ECS disparada pelo EventBridge Scheduler | `job-repasse` (mesma imagem do `api-core`) |
| Serviço de Tempo Real | ECS Fargate nas duas zonas | `tempo-real` (contêiner) |
| Worker de Notificações | ECS Fargate nas duas zonas | `worker-notificacoes` (contêiner) |
| Barramento de Eventos | Amazon SNS + SQS (serviço regional) | Tópico `eventos-pedido`, filas e DLQs |
| PostgreSQL + PostGIS | RDS Multi-AZ (primário na zona a, standby na zona b) | — |
| Redis | ElastiCache (primário na zona a, réplica na zona b) | — |
| Armazenamento S3 | Amazon S3 | `painel-restaurante/`, `fotos/` |
| Sistemas externos | Fora da AWS; acesso de saída pelo NAT Gateway; webhook de entrada pelo CloudFront | — |

CloudFront, WAF, Route 53, ALB, NAT, Secrets Manager, CloudWatch, ECR e GitHub Actions aparecem **apenas** na implantação, porque são infraestrutura, e não componentes de software do RangoJá.

### 2.4 Decisões arquiteturais

Cada decisão indica o requisito que atende, a alternativa descartada e o custo que o grupo aceitou. *Não existe almoço grátis.*

| ID | Decisão | Atende a | Alternativa descartada (motivo) | Custo assumido |
|---|---|---|---|---|
| D-01 | **Monolito modular** para o núcleo | C-01, C-03, RNF-11, RNF-12 | Microsserviços (equipe de 6 não sustenta a operação); monolito sem módulos (vira emaranhado e impede crescer) | O núcleo escala e é implantado em bloco; exige disciplina para manter as fronteiras |
| D-02 | **Tempo Real e Notificações separados** do núcleo | RNF-05, RNF-06, RNF-13 | Tudo no monolito (conexões longas e provedores lentos afetariam a criação de pedidos) | Dois artefatos a mais; o JWT precisa ser validado também no Tempo Real |
| D-03 | **Eventos via SNS + SQS com Outbox** | RNF-05, RNF-13, C-02 | Kafka (caro e complexo para o volume); chamada direta (acopla e perde eventos em falha) | Consistência eventual nas notificações; consumidores idempotentes; DLQ precisa de alarme |
| D-04 | **Serviços gerenciados AWS** (ECS Fargate, RDS, ElastiCache) | C-01, C-04, RNF-02 | Kubernetes (EKS) ou servidores EC2 próprios (exigem um especialista que a equipe não tem) | Dependência da AWS; preço por unidade de computação maior que o de servidores próprios |
| D-05 | **Duas zonas de disponibilidade em uma região**, sem multirregião | RNF-01, RNF-02, C-02 | Multirregião ativa (dobra o custo e a complexidade) | **Risco aceito:** se a região inteira cair, a volta depende de restaurar backup em outra região, e isso leva horas. É um evento raro, e o custo de cobri-lo não cabe no orçamento atual |
| D-06 | **Tokenização no gateway** + webhook para Pix | RNF-08, C-06 | Receber dados de cartão no backend (escopo PCI-DSS completo) | Dependência do gateway; trocá-lo exige migrar os cartões salvos dos clientes |
| D-07 | **CloudFront + WAF + ALB como entrada**, sem API Gateway dedicado | RNF-03, RNF-08, C-02 | API Gateway gerenciado (custo por requisição; recursos de portal e cotas desnecessários, pois só nossos apps usam a API) | Autenticação fica no módulo Identidade; se surgirem parceiros externos, reavaliar |
| D-08 | **Redis** para cache, GEO e pub/sub | RNF-03, RNF-06 | Consultar sempre o banco (não atinge 200 ms no pico) | Componente extra; se o Redis falhar, busca e rastreio degradam, mas **nenhum pedido se perde** |
| D-09 | **Um PostgreSQL com schema por módulo** | C-01, C-02, RNF-12 | Um banco por serviço (só faz sentido com microsserviços) | O banco escala verticalmente; plano de réplica de leitura (ver 2.6) |

### 2.5 Rastreabilidade: atributos → decisões → diagramas

| Atributo priorizado | Decisões | Onde aparece nos diagramas |
|---|---|---|
| 1. Confiabilidade | D-02, D-03, D-04, D-05 | Duas zonas, RDS primário/standby, Redis primário/réplica, filas com DLQ, Tempo Real isolado do núcleo |
| 2. Desempenho | D-02, D-07, D-08 | CloudFront, Redis (GEO e cache), escala automática no ECS, WebSocket |
| 3. Segurança | D-06, D-07 | WAF na borda, sub-redes privadas, Secrets Manager, gateway externo com tokenização |
| 4. Manutenibilidade | D-01, D-04, D-09 | Módulos do API Core, 3 artefatos, pipeline GitHub Actions → ECR → ECS |

### 2.6 Riscos e gatilhos de evolução

A arquitetura foi pensada para o primeiro ano. Estes são os sinais que indicam a hora de mudá-la:

| Sinal observado | Ação planejada |
|---|---|
| CPU do banco primário acima de 70% nos picos | Adicionar réplica de leitura para busca e relatórios |
| Mais de 15 mil pedidos/hora, ou equipe com mais de 15 desenvolvedores | Extrair Pedidos e Pagamentos para serviços próprios (as fronteiras já existem) |
| Custo mensal se aproximando de R$ 15 mil | Revisar o teto da escala automática e contratar capacidade reservada para a base fixa |
| Mensagens acumulando na DLQ | Alarme no CloudWatch; analisar a causa e reprocessar |
| Instabilidade frequente do gateway de pagamento | Contratar um segundo gateway para Pix como contingência |

> **Custo.** O grupo não incluiu uma estimativa em reais porque ela depende dos preços vigentes da AWS e dos créditos recebidos. Antes do lançamento, os valores devem ser validados na calculadora oficial da AWS (AWS Pricing Calculator) e confrontados com o teto da C-02.

---

## Parte 3 — Apresentação e peer review

| Entregável | Arquivo |
|---|---|
| Slides do pitch (PDF, 13 slides) | [`apresentacao/apresentacao.pdf`](apresentacao/apresentacao.pdf) |
| Slides em HTML (abrir no navegador) | [`apresentacao/apresentacao.html`](apresentacao/apresentacao.html) |
| Roteiro de fala com tempo por slide (12–14 min) | [`docs/roteiro-apresentacao.md`](docs/roteiro-apresentacao.md) |
| Rubrica de avaliação entre pares | [`docs/rubrica-peer-review.md`](docs/rubrica-peer-review.md) |

O pitch é voltado aos stakeholders do RangoJá (sócios e investidores). Ele começa pelo problema de negócio, traduz cada decisão em impacto (dinheiro, prazo, risco), mostra os custos assumidos e termina com uma simulação de crise: uma final de campeonato no mesmo dia do lançamento em Fortaleza.

---

## Parte 4 — Reflexão

### Qual a importância do Diagrama de Implantação para a equipe de infraestrutura/DevOps?

O Diagrama de Componentes responde **o que** o software faz e como as partes conversam. O Diagrama de Implantação responde **onde e como ele existe no mundo físico**: em quais máquinas ou serviços de nuvem cada parte roda, quantas cópias existem, em quais data centers, por quais portas e protocolos elas se falam e o que fica exposto à internet. Para quem opera o sistema, essa é a informação que importa.

Para a equipe de infraestrutura/DevOps, ele é útil de cinco formas:

1. **É a planta da obra.** Da mesma forma que um eletricista não trabalha com a perspectiva do arquiteto, e sim com a planta elétrica, o time de DevOps provisiona redes, sub-redes, balanceadores e bancos a partir do Diagrama de Implantação. No RangoJá, ele diz exatamente o que criar: uma VPC, duas zonas, três serviços ECS, um RDS Multi-AZ, filas com DLQ.
2. **Mostra os pontos únicos de falha.** Basta olhar o diagrama para perguntar "e se este nó cair?". Foi assim que o grupo decidiu duplicar banco, cache e contêineres em duas zonas, e também foi assim que ficou visível o risco aceito de uma falha da região inteira (D-05).
3. **Define a superfície de segurança.** O diagrama mostra o que é público (CloudFront, ALB) e o que é privado (contêineres, banco), por onde o tráfego entra e por onde sai (NAT). É com base nisso que se escrevem as regras de firewall e de acesso.
4. **Permite estimar custo e capacidade.** Cada nó do diagrama vira uma linha na planilha de custos e uma métrica de escala automática. Sem o diagrama, o orçamento de infraestrutura é palpite.
5. **Orienta o plantão.** Quando algo quebra às 20h de uma sexta, o diagrama é o mapa que a pessoa de plantão usa para seguir o caminho de uma requisição e achar onde ela parou.

Em resumo: **o Diagrama de Implantação traduz o software para o mundo físico e para a nuvem**. Sem ele, a arquitetura fica no plano das ideias, e cada pessoa de infraestrutura monta o ambiente do seu jeito.

### Por que o Peer Review é uma ferramenta poderosa de aprendizado em arquitetura de software?

1. **Arquitetura não tem gabarito.** A mesma descrição pode gerar arquiteturas diferentes e igualmente válidas, dependendo das prioridades. Ver como outro grupo resolveu o mesmo tipo de problema amplia o repertório de soluções de um jeito que nenhuma aula expositiva consegue.
2. **Desenvolve senso crítico.** Para avaliar, é preciso perguntar "isso atende ao requisito?", "qual o custo dessa escolha?", "o que acontece se este componente cair?". São exatamente as perguntas que um arquiteto faz sobre o **próprio** projeto, e é mais fácil aprender a fazê-las olhando para o trabalho de outra pessoa.
3. **Treina o reconhecimento de padrões e antipadrões.** Avaliando vários projetos, fica fácil reconhecer o que se repete: o API Gateway que nunca aparece no diagrama, o banco compartilhado entre "microsserviços", o componente que existe num diagrama mas não tem onde rodar no outro. Reconhecer um antipadrão no trabalho dos colegas é o primeiro passo para não repeti-lo.
4. **Exercita a comunicação técnica.** Um feedback útil precisa ser específico, apontar o requisito afetado e sugerir uma alternativa, como numa revisão de código ou numa reunião de revisão de arquitetura no mercado. "Achei legal" não ajuda ninguém. *"A escolha de microsserviços atende à escalabilidade, mas o diagrama não mostra o API Gateway, o que pode gerar acoplamento entre apps e serviços"* ajuda.
5. **Revela pontos cegos do próprio projeto.** Quem desenhou a arquitetura conhece as premissas que não escreveu. O revisor só vê o que está documentado. Se ele não entendeu uma decisão, a documentação precisa melhorar.

A rubrica que o grupo usará para avaliar os colegas está em [`docs/rubrica-peer-review.md`](docs/rubrica-peer-review.md).

---

## Estrutura do repositório

```
atividade-04/
├── README.md                      ← documento de arquitetura (este arquivo)
├── docs/
│   ├── descricao-do-sistema.md    ← cenário (premissa do grupo)
│   ├── roteiro-apresentacao.md    ← roteiro do pitch, com tempo por slide
│   └── rubrica-peer-review.md     ← rubrica de avaliação entre pares
├── diagramas/
│   ├── diagrama-componentes.png   ← alta resolução (3080 × 2300)
│   ├── diagrama-componentes.svg
│   ├── diagrama-implantacao.png   ← alta resolução (3440 × 2400)
│   └── diagrama-implantacao.svg
└── apresentacao/
    ├── apresentacao.pdf           ← slides do pitch
    └── apresentacao.html
```

O README fica na raiz de `atividade-04/` para o GitHub exibi-lo automaticamente ao abrir a pasta. Os demais textos ficam em `docs/`, como sugere o enunciado.
