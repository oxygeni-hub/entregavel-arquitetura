# Defesa Arquitetural — Estudo de Caso (Parte 2)

Continuação do estudo de caso da [atividade-02](../atividade-02/): refinamento dos requisitos não-funcionais com mapeamento ISO 25010, formalização das decisões arquiteturais via ADR com alternativas consideradas, diagrama C4 Container, simulação de crise e reflexão sobre comunicação com stakeholders.

Disciplina de **Arquitetura de Software** — Oxygeni Hub.

---

## Parte 1 — Refinamento dos Requisitos Não-Funcionais

### Classificação de RNFs por prioridade e ISO/IEC 25010

Cada sistema tem um atributo de qualidade dominante que guia toda a decisão arquitetural. Os RNFs abaixo estão classificados por prioridade e mapeados para os atributos e **sub-características** da ISO/IEC 25010.

#### 1. E-commerce (loja online de roupas e eletrônicos)

| Prioridade | RNF | Atributo ISO 25010 | Sub-característica | Justificativa |
|:---:|---|---|---|---|
| **1** | Escalabilidade elástica | **Eficiência de Desempenho** | Capacidade | Na Black Friday, o tráfego salta de 10k para 500k acessos em minutos. O sistema precisa escalar automaticamente sem intervenção manual e sem indisponibilidade. |
| **2** | Tolerância a falhas | **Confiabilidade** | Tolerância a falhas | Se o serviço de recomendação cair, o catálogo e o checkout devem continuar operando. Falha parcial não pode derrubar o sistema inteiro — cada domínio deve falhar de forma independente. |
| **3** | Deploy independente | **Manutenibilidade** | Modularidade, Modificabilidade | Equipes diferentes (catálogo, pagamento, logística) precisam atualizar seus domínios sem bloquear umas às outras. O ciclo de deploy do catálogo (diário) é diferente do de pagamentos (semanal). |
| **4** | Consistência eventual aceitável | **Adequação Funcional** | Correção | O estoque pode levar segundos para sincronizar entre regiões, desde que o pagamento seja fortemente consistente. O usuário tolera ver "últimas unidades" com 3s de atraso; não tolera ser cobrado duas vezes. |

**Atributo dominante: Eficiência de Desempenho (sub: capacidade / elasticidade)**

> *Analogia para stakeholders:* um monolito é um "food truck" (uma cozinha, um caixa: simples e barato, mas se a fila cresce só dá para trocar por um caminhão maior). O e-commerce é uma "praça de alimentação" — cada loja (serviço) abre e fecha independente, e se uma loja fechar, as outras continuam funcionando.

---

#### 2. App Bancário (banco digital com Pix, transferências e investimentos)

| Prioridade | RNF | Atributo ISO 25010 | Sub-característica | Justificativa |
|:---:|---|---|---|---|
| **1** | Segurança extrema | **Segurança** | Confidencialidade, Integridade, Autenticidade | Dados financeiros e pessoais são alvos constantes de ataques. Criptografia em trânsito e em repouso, MFA, proteção contra fraude e conformidade com LGPD são obrigatórios por regulação do Banco Central. |
| **2** | Consistência forte (ACID) | **Adequação Funcional** | Correção | Uma transferência de R$ 1.000 deve debitar da conta A **e** creditar na conta B de forma atômica. Se uma etapa falhar, nenhuma deve ser executada. Inconsistência de saldo gera processo judicial e multa regulatória. |
| **3** | Disponibilidade 24/7 | **Confiabilidade** | Disponibilidade | O Pix funciona 24h por dia, 7 dias por semana, incluindo madrugadas e feriados. O app precisa estar acessível a qualquer momento — o SLA esperado é de 99,95%+ de uptime. |
| **4** | Auditoria completa | **Segurança** | Não-repúdio, Responsabilização | Toda transação deve ser rastreável: quem fez, quando, de onde, por quê. Necessária para atender à regulação de segurança cibernética do sistema financeiro (ex.: Resolução CMN nº 4.893/2021) e à LGPD. O audit log deve ser imutável e escrito na mesma transação ACID da operação. |

**Atributo dominante: Segurança (sub: confidencialidade, integridade)**

> *Analogia para stakeholders:* o app bancário é um "cofre com câmeras" — tudo é registrado, tudo é protegido, e a prioridade absoluta é que nenhum centavo se perca.

---

#### 3. Jogo Multiplayer (battle royale com 100 jogadores por partida)

| Prioridade | RNF | Atributo ISO 25010 | Sub-característica | Justificativa |
|:---:|---|---|---|---|
| **1** | Latência ultrabaixa (<50ms) | **Eficiência de Desempenho** | Tempo de resposta | O jogador precisa ver o resultado de sua ação em menos de 50ms. Acima disso, a experiência é inaceitável — o jogo "trava" e o jogador percebe lag, o que causa frustração e desinstalação. |
| **2** | Sincronização em tempo real | **Confiabilidade** | Disponibilidade (durante a partida) | 100 jogadores precisam ver o mesmo estado do mundo ao mesmo tempo. O servidor atualiza o estado 60 vezes por segundo (tick rate 60Hz, ~16ms por tick). Dessincronização causa "teleportação" de jogadores. |
| **3** | Prevenção de trapaças | **Segurança** | Integridade | O servidor deve ser a autoridade sobre o estado do jogo (server-authoritative). Hacks no cliente (aimbot, wallhack, speed hack) devem ser detectáveis pelo servidor via validação de inputs. Trapaça endêmica mata a base de jogadores. |
| **4** | Escala por sala | **Eficiência de Desempenho** | Capacidade | Cada partida é isolada e efêmera (~20min). O sistema cria e destrói game servers dinamicamente conforme a demanda. No lançamento de uma temporada, milhares de servidores sobem em minutos. |

**Atributo dominante: Eficiência de Desempenho (sub: tempo de resposta)**

> *Analogia para stakeholders:* o jogo multiplayer é uma "arena de esportes ao vivo" — cada partida é um evento independente com árbitro (servidor autoritativo), e qualquer atraso na transmissão arruina a experiência.

---

### Matriz de Atributos ISO 25010 por Sistema

| Atributo ISO 25010 | E-commerce | App Bancário | Jogo Multiplayer |
|---|:---:|:---:|:---:|
| Adequação Funcional | Média | **Alta** (ACID) | Média |
| Eficiência de Desempenho | **Crítica** (capacidade) | Média | **Crítica** (tempo de resposta) |
| Compatibilidade | Média | Média | Baixa |
| Usabilidade | Alta | Alta | Alta |
| Confiabilidade | **Alta** (tolerância a falhas) | **Alta** (disponibilidade) | **Alta** (durante partida) |
| Segurança | Média | **Crítica** | Alta (anti-cheat) |
| Manutenibilidade | **Alta** (modularidade) | Média | Média |
| Portabilidade | Baixa | Média | Média |

---

## Parte 2 — ADRs (Architecture Decision Records)

Abaixo, cada decisão está registrada no formato ADR (**Contexto**, **Decisão**, **Status**, **Consequências**). A versão completa de cada ADR, na pasta [`adr/`](adr/), acrescenta **Fatores de Decisão**, **Alternativas Consideradas** (com tabelas comparativas), **Análise de Trade-offs** e o que precisará ser revisitado.

### ADR-001 — E-commerce: Microsserviços

**Status:** Aceito · **Data:** 2026-12-03 · [versão completa](adr/adr-001-ecommerce.md)

**Contexto.** Loja online de roupas e eletrônicos com picos extremos de tráfego: na Black Friday, o volume salta de 10 mil para 500 mil acessos em minutos. Há 4+ equipes por domínio (catálogo, pagamento, logística) com ciclos de deploy diferentes. O problema de negócio: cada minuto fora do ar no pico é venda perdida, e equipes que se bloqueiam atrasam lançamentos.

**Decisão.** Arquitetura de **Microsserviços** por domínio (Catálogo, Carrinho, Pagamento, Pedidos, Notificações, Recomendação), com banco de dados por serviço, API Gateway como entrada única, Apache Kafka para eventos de domínio, Kubernetes com auto-scaling (HPA) e Circuit Breaker entre serviços.

**Consequências.**

| ✅ Prós (benefícios) | ⚠️ Contras (dívidas técnicas / desafios) |
|---|---|
| Cada serviço escala sozinho: o Catálogo multiplica réplicas no pico sem levar Notificações junto | Complexidade operacional alta: Kubernetes, service discovery, CI/CD por serviço |
| Falha isolada: se a Recomendação cair, catálogo e checkout continuam vendendo | Monitoramento distribuído obrigatório (métricas, tracing, logs centralizados) |
| Deploy independente: Pagamentos publica sem esperar Catálogo | Consistência eventual entre serviços; fluxos que cruzam domínios exigem Saga |
| Equipes autônomas, alinhadas aos domínios (Lei de Conway) | Latência de rede entre serviços (~1–5 ms por chamada) e testes de integração mais difíceis |

> *Ao escolher Microsserviços para o E-commerce, ganhamos escalabilidade independente e isolamento de falhas, mas assumimos a consequência de maior complexidade de monitoramento, comunicação de rede e consistência eventual entre serviços.*

---

### ADR-002 — App Bancário: Monolito Modular

**Status:** Aceito · **Data:** 2026-12-03 · [versão completa](adr/adr-002-app-bancario.md)

**Contexto.** Banco digital com Pix, boletos, investimentos e extratos, regulado pelo Banco Central e sujeito à LGPD. Uma inconsistência de saldo (debitar da conta A sem creditar na conta B) gera processo, sanção regulatória e perda de confiança. O volume é alto, mas previsível, e a equipe tem cerca de 15 engenheiros.

**Decisão.** **Monolito Modular**: um único processo com módulos de fronteiras rígidas (Transferências, Investimentos, Cartões, Autenticação, Auditoria, Notificações), um banco transacional (PostgreSQL) com transações ACID, audit log gravado na mesma transação da operação, perímetro de segurança único (MFA, WAF, rate limiting), escala vertical com réplicas de leitura e deploy blue-green.

**Consequências.**

| ✅ Prós (benefícios) | ⚠️ Contras (dívidas técnicas / desafios) |
|---|---|
| Consistência forte nativa: débito, crédito e auditoria no mesmo `COMMIT` | Escala de escrita limitada ao banco primário (escala vertical tem teto) |
| Menor superfície de ataque: um perímetro, menos componentes expostos em rede | Deploy tudo-ou-nada (mitigado com blue-green) |
| Auditoria centralizada e mais simples de apresentar a auditores | Risco de os módulos se acoplarem com o tempo; exige disciplina (ArchUnit, code review) |
| Operação simples para uma equipe de 15 pessoas; módulos podem virar serviços no futuro | Ponto único de falha se o processo cair (mitigado com várias instâncias atrás de load balancer) |

> *Ao escolher Monolito Modular para o App Bancário, ganhamos consistência transacional e um perímetro de segurança mais fácil de proteger e auditar, mas assumimos a consequência de um teto de escala nas escritas e da disciplina constante para manter os módulos desacoplados.*

---

### ADR-003 — Jogo Multiplayer: Cliente-Servidor Autoritativo + Eventos

**Status:** Aceito · **Data:** 2026-12-03 · [versão completa](adr/adr-003-jogo-multiplayer.md)

**Contexto.** Battle royale com 100 jogadores por partida, partidas de 15 a 25 minutos, estado sincronizado 60 vezes por segundo e tolerância máxima de 50 ms de latência. Trapaça e lag destroem a base de jogadores, e a receita (battle pass, skins) depende de retenção.

**Decisão.** **Cliente-Servidor com game server autoritativo** por partida, comunicando com os clientes por **UDP** com protocolo binário (WebSocket apenas como alternativa para a versão web), mais um **backend orientado a eventos** (Kafka) para ranking, perfil e analytics. Matchmaking e autenticação são serviços REST separados; game servers são criados e destruídos sob demanda no Kubernetes.

**Consequências.**

| ✅ Prós (benefícios) | ⚠️ Contras (dívidas técnicas / desafios) |
|---|---|
| Latência mínima: UDP não trava esperando reenvio de pacote perdido; o próximo snapshot substitui o anterior | Game server stateful: se cair, a partida de 100 jogadores é perdida |
| Servidor é o árbitro: cliente só envia comandos, o que dificulta trapaças | Sincronização complexa (predição no cliente, interpolação, reconciliação) |
| Escala por sala: 1 partida = 1 servidor, fácil de multiplicar | Protocolo de rede próprio sobre UDP (confiabilidade seletiva, criptografia) para manter |
| Backend assíncrono não interfere no loop do jogo | Custo alto de servidores dedicados e dependência da rede do jogador |

> *Ao escolher Cliente-Servidor autoritativo sobre UDP para o Jogo, ganhamos latência baixa e controle contra trapaças, mas assumimos a consequência de servidores com estado (crash = partida perdida), custo de infraestrutura dedicada e um protocolo de rede próprio para manter.*

---

### Índice dos ADRs completos

| ADR | Sistema | Estilo Escolhido | Documento |
|---|---|---|---|
| ADR-001 | E-commerce | Microsserviços | [`adr/adr-001-ecommerce.md`](adr/adr-001-ecommerce.md) |
| ADR-002 | App Bancário | Monolito Modular | [`adr/adr-002-app-bancario.md`](adr/adr-002-app-bancario.md) |
| ADR-003 | Jogo Multiplayer | Cliente-Servidor autoritativo (UDP) + Eventos | [`adr/adr-003-jogo-multiplayer.md`](adr/adr-003-jogo-multiplayer.md) |

### Resumo das decisões

| Sistema | Estilo | RNF dominante | Maior benefício | Maior custo | Alternativa descartada (principal motivo) |
|---|---|---|---|---|---|
| E-commerce | Microsserviços | Escalabilidade elástica | Escala independente por serviço | Complexidade operacional (K8s) | Monolito Modular (não escala independente por domínio) |
| App Bancário | Monolito Modular | Segurança + ACID | Transações ACID nativas | Escala horizontal limitada | Microsserviços (Saga é frágil para transações financeiras) |
| Jogo Multiplayer | Cliente-Servidor (UDP) + Eventos | Latência <50ms | Latência mínima, servidor autoritativo | Game server stateful | P2P (sem anti-cheat, não escala para 100 jogadores) |

---

## Parte 3 — Diagrama C4 e Apresentação

### Diagrama C4 Container: E-commerce

O diagrama de container (C4 nível 2) do e-commerce está em [`diagramas/ecommerce-c4-container.svg`](diagramas/ecommerce-c4-container.svg).

Ele mostra:
- **Pessoa:** Cliente que navega e compra produtos
- **API Gateway** (Kong/NGINX) como ponto de entrada único
- **6 microsserviços** com banco de dados dedicado por serviço:
  - Catálogo (Java/Spring + PostgreSQL)
  - Carrinho (Node.js + Redis)
  - Pagamento (Java/Spring + PostgreSQL)
  - Pedidos (Java/Spring + PostgreSQL)
  - Notificações (Python/FastAPI + MongoDB)
  - Recomendação (Python/ML + Elasticsearch)
- **Message Broker (Apache Kafka)** para comunicação assíncrona (eventos de domínio)
- **Sistemas externos:** Gateway de Pagamento (Stripe/PagSeguro), Serviço de Email (SendGrid/SES)
- Comunicação **síncrona** (REST) em linhas sólidas e **assíncrona** (eventos) em linhas tracejadas

### Simulação de Crise: "10× em 1 mês"

> **"O que acontece se esse sistema crescer 10x em 1 mês?"**
>
> Para cada sistema, analisamos dois cenários: o **pico** (o crescimento vem concentrado em poucos dias) e o **crescimento sustentado** (a nova base de usuários veio para ficar).

#### E-commerce: 10× clientes (pico de Black Friday ou nova base permanente)

**✅ Aguenta.** A arquitetura de microsserviços com Kubernetes foi projetada para esse cenário. O HPA escala cada serviço independentemente: o Catálogo sobe de 10 para 100 réplicas, enquanto serviços fora do caminho de compra (ex.: Notificações) crescem pouco.

- **Se for pico:** a conta de cloud multiplica só durante o pico. Com auto-scaling down e instâncias spot, o custo volta ao normal depois da Black Friday.
- **Se for sustentado:** o custo de infraestrutura sobe de forma permanente, mas acompanha a receita, já que são 10× mais clientes comprando. Para baixar a conta, a capacidade que virou base fixa passa de instâncias sob demanda para instâncias reservadas, que são mais baratas no longo prazo. Também passam a pesar os bancos de cada serviço: Catálogo e Pedidos precisam de réplicas de leitura e, depois, de particionamento dos dados.
- **Risco:** o Kafka pode virar gargalo se os consumidores não acompanharem. Exige particionamento adequado e consumer groups bem dimensionados.
- **Mitigação:** pre-warming de instâncias antes do pico, rate limiting por cliente, cache agressivo no CDN para catálogo.

#### App Bancário: 10× clientes fazendo Pix

**⚠️ Parcialmente.** A escala vertical tem teto físico. Com 10× usuários, as réplicas de leitura seguram consultas de extrato e saldo, mas as escritas (Pix, transferências) ficam concentradas no banco primário.

- **Plano de contingência:** extrair o módulo de Pix para um serviço isolado com seu próprio banco de dados — o primeiro passo rumo a microsserviços, guiado pela demanda real. O monolito modular facilita essa extração porque os módulos já têm fronteiras claras (Strangler Fig pattern).
- **Risco:** se o pico vier antes da migração, o banco primário pode saturar. Mitigado com connection pooling agressivo (PgBouncer), rate limiting e fila de processamento para Pix não-instantâneo.
- **Mitigação de curto prazo:** escala vertical do banco primário (CPU/memória), sharding do audit log para banco separado, fila de prioridade para Pix instantâneo vs. agendado.

#### Jogo Multiplayer: lançamento viral (10× jogadores)

**✅ Aguenta, por design.** Cada partida roda em um game server isolado. 10× jogadores = 10× servidores, provisionados automaticamente pelo Kubernetes.

- **Custo:** a infraestrutura de game servers dispara. Mitigado com instâncias spot/preemptive (até 70% mais baratas) e auto-scaling down nos horários de baixa.
- **Risco:** o Matchmaking pode ficar lento com 10× a fila, aumentando o tempo de espera para >30s. Jogadores abandonam filas longas.
- **Mitigação:** cache de ranking no Matchmaking, algoritmos de relaxamento progressivo de critérios (aceitar ±200 MMR em vez de ±50), servidores regionais adicionais (São Paulo, Santiago, Miami).

---

## Parte 4 — Reflexão

### Por que a documentação de uma decisão arquitetural (ADR) é tão importante quanto o diagrama em si?

O diagrama mostra o **"o quê"**: quais componentes existem, como se comunicam, quais tecnologias foram usadas. Ele é uma fotografia do presente. Mas ele não responde as perguntas mais importantes para o futuro da equipe:

- **Por que** escolhemos microsserviços em vez de monolito?
- **Quais alternativas** foram consideradas e descartadas — e por quê?
- **Quais custos** a equipe aceitou conscientemente?
- **Em que contexto** essa decisão faz sentido — e quando deixa de fazer?

O ADR registra essas respostas de forma permanente. Sem ele, quando um novo desenvolvedor entra na equipe 6 meses depois e pergunta "por que isso é assim?", a resposta se perde — porque quem tomou a decisão pode não estar mais no time, e o diagrama sozinho não explica a motivação.

O ADR funciona como um **contrato com o futuro**. Ele explicita as consequências que a equipe aceitou. Se daqui a 1 ano a complexidade operacional dos microsserviços estiver insustentável, o ADR já previa isso como trade-off — e a equipe pode tomar uma decisão informada sobre pivotar, em vez de descobrir o problema de surpresa. Isso é o que separa a *engenharia* de software do *improviso* de software.

O formato foi popularizado por Michael Nygard (2011) e é adotado por muitas equipes de tecnologia justamente por isso: a decisão técnica muda ao longo dos anos, mas o *raciocínio* por trás dela precisa ser preservado para que a próxima decisão seja melhor do que a anterior.

### Como defender uma escolha técnica para um stakeholder que só se importa com dinheiro e prazos?

A defesa técnica precisa ser **traduzida em impacto de negócio**. O stakeholder não quer saber o que é "Event-Driven" ou "Circuit Breaker" — ele quer saber quanto custa, quanto tempo leva, e o que acontece se der errado. A linguagem do engenheiro precisa virar a linguagem do negócio.

**Exemplos práticos de tradução:**

| Linguagem técnica | Tradução para o negócio |
|---|---|
| "Escolhemos microsserviços com Kubernetes" | "Cada equipe entrega features sem esperar pelas outras, e o sistema aguenta a Black Friday sem cair — o que evita milhões em perda de receita" |
| "Adotamos monolito modular com ACID" | "Garantimos que nenhum centavo se perde em transferências, o que nos protege de processos judiciais e multas do Banco Central" |
| "Usamos servidor autoritativo com UDP" | "O jogo não trava, o que mantém os jogadores engajados e gerando receita com battle pass e skins" |
| "O trade-off é consistência eventual" | "O estoque pode levar 3 segundos para atualizar entre regiões, mas o checkout nunca cobra duas vezes — isso custa R$ 0 em reclamação" |
| "Precisamos investir em observabilidade" | "Sem monitoramento, demoramos 2 horas para achar um bug em produção. Com ele, 5 minutos — e cada hora de sistema fora do ar custa R$ X" |

**Três princípios para defender uma arquitetura:**

1. **Comece pelo problema, não pela solução.** "O sistema cai toda Black Friday e perdemos R$ 2M" é mais persuasivo do que "precisamos de Kubernetes".
2. **Mostre o custo de *não* fazer.** O stakeholder avalia risco, não elegância técnica. "Se não fizermos isso, o risco é X" é a frase mais poderosa de uma defesa arquitetural.
3. **Nomeie o trade-off.** Se a justificativa não mencionar o "lado ruim" (custo, complexidade, limitação), perde credibilidade. "Ganhamos X, mas o custo é Y" mostra que a decisão foi ponderada, não ingênua.

A chave é: **nunca apresente a solução técnica sem o problema de negócio que ela resolve**. Se a justificativa não mencionar dinheiro, prazo ou risco, ela não convence quem assina o cheque.

---

## Arquivos

| Pasta | Conteúdo |
|---|---|
| [`README.md`](README.md) | Documento completo: refinamento de RNFs, ADRs, diagrama, simulação de crise e reflexão |
| [`adr/`](adr/) | Architecture Decision Records formais para cada sistema |
| [`adr/adr-001-ecommerce.md`](adr/adr-001-ecommerce.md) | ADR-001: Microsserviços para o E-commerce |
| [`adr/adr-002-app-bancario.md`](adr/adr-002-app-bancario.md) | ADR-002: Monolito Modular para o App Bancário |
| [`adr/adr-003-jogo-multiplayer.md`](adr/adr-003-jogo-multiplayer.md) | ADR-003: Cliente-Servidor autoritativo (UDP) + Eventos para o Jogo Multiplayer |
| [`diagramas/ecommerce-c4-container.svg`](diagramas/ecommerce-c4-container.svg) | Diagrama C4 Container do E-commerce (SVG com gradientes e legenda) |
| [`slides/apresentacao.html`](slides/apresentacao.html) | 13 slides da apresentação oral (abrir no navegador, imprimir como PDF) |
