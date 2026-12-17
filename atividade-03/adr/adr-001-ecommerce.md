# ADR-001: Arquitetura de Microsserviços para o E-commerce

**Status:** Aceito
**Data:** 2026-12-03

---

## Contexto

A plataforma de e-commerce vende roupas e eletrônicos, com catálogo de milhares de produtos, carrinho, checkout com múltiplas formas de pagamento e logística de entrega. O sistema precisa suportar picos extremos de tráfego — na Black Friday, o volume pode saltar de 10 mil para 500 mil acessos simultâneos em minutos. Existem equipes diferentes responsáveis por domínios distintos (catálogo, pagamento, logística), cada um com ciclos de deploy e necessidades de escala diferentes.

## Fatores de Decisão

- O tráfego é altamente variável: picos de 50x na Black Friday, promoções relâmpago imprevisíveis.
- Existem 4+ equipes independentes que precisam fazer deploy sem bloquear umas às outras.
- Domínios diferentes exigem escala diferente: catálogo precisa de 50 réplicas no pico, notificações segue bem com 2.
- Tolerância a falhas parciais é crítica: o checkout deve funcionar mesmo que a recomendação caia.
- O e-commerce já gera receita suficiente para justificar complexidade operacional elevada.

## Alternativas Consideradas

### Opção A: Microsserviços (escolhida)

| Dimensão | Avaliação |
|---|---|
| Complexidade operacional | **Alta** — exige Kubernetes, API Gateway, service discovery, observabilidade distribuída |
| Custo de infraestrutura | **Alto** — múltiplos serviços, bancos de dados dedicados, Kafka |
| Escalabilidade | **Excelente** — cada serviço escala horizontalmente de forma independente |
| Tolerância a falhas | **Excelente** — Circuit Breaker isola falhas; falha parcial não derruba o sistema |
| Velocidade de deploy | **Alta** — cada equipe deploya seu serviço sem coordenação com as demais |
| Familiaridade da equipe | **Média** — requer maturidade em DevOps, containers e comunicação distribuída |

**Prós:** escala independente por serviço, isolamento de falhas, deploy autônomo por equipe, liberdade tecnológica por domínio, alinhamento com a Lei de Conway.

**Contras:** complexidade operacional alta (K8s, Grafana, Jaeger, CI/CD por serviço), consistência eventual entre serviços, latência de rede entre hops, testes de integração mais difíceis.

### Opção B: Monolito Modular

| Dimensão | Avaliação |
|---|---|
| Complexidade operacional | **Baixa** — um deploy, um processo, um pipeline |
| Custo de infraestrutura | **Baixo** — um servidor, um banco de dados |
| Escalabilidade | **Limitada** — escala vertical + réplicas de leitura; todo o monolito escala junto |
| Tolerância a falhas | **Baixa** — se o processo cair, todo o sistema cai |
| Velocidade de deploy | **Baixa** — deploy tudo-ou-nada; equipes se bloqueiam |
| Familiaridade da equipe | **Alta** — modelo tradicional, curva de aprendizado baixa |

**Prós:** simplicidade operacional, transações ACID nativas, menor custo inicial.

**Contras:** não escala independente por domínio (catálogo e notificações escalam juntos), ponto único de falha, deploy tudo-ou-nada bloqueia equipes.

**Por que foi descartada:** o e-commerce tem picos de 50x que exigem escala independente por domínio. Um monolito que escala tudo junto desperdiça recursos e cria acoplamento de deploy entre 4+ equipes.

### Opção C: Serverless (Functions as a Service)

| Dimensão | Avaliação |
|---|---|
| Complexidade operacional | **Média** — sem servidores para gerenciar, mas vendor lock-in e limites de execução |
| Custo de infraestrutura | **Variável** — paga por execução; pode ser barato no baixo e caro no pico |
| Escalabilidade | **Excelente** — escala automática sem configuração |
| Tolerância a falhas | **Boa** — funções isoladas, sem estado |
| Velocidade de deploy | **Alta** — deploy por função |
| Familiaridade da equipe | **Baixa** — paradigma diferente, debugging difícil |

**Prós:** escala automática sem configuração, paga apenas pelo que usa, zero gestão de servidores.

**Contras:** cold start (latência no primeiro request), limite de 15min de execução, vendor lock-in, dificuldade de debugging e testes locais, custo imprevisível em picos extremos.

**Por que foi descartada:** o cold start prejudica a experiência de checkout, e o custo em picos extremos (500k acessos) pode ultrapassar o custo de microsserviços com instâncias reservadas. Além disso, fluxos de checkout com múltiplos passos são difíceis de orquestrar em funções stateless.

## Análise de Trade-offs

| Trade-off | Microsserviços | Monolito | Serverless |
|---|---|---|---|
| Escala na Black Friday | Cada serviço escala independente | Escala tudo junto (desperdício) | Escala automática, mas cold start |
| Tolerância a falhas | Falha parcial isolada | Falha total | Falha por função |
| Velocidade de entrega | Equipes autônomas | Equipes se bloqueiam | Equipes autônomas |
| Custo operacional | Alto (K8s, observabilidade) | Baixo | Imprevisível em pico |
| Consistência de dados | Eventual (Saga) | Forte (ACID) | Eventual |
| Curva de aprendizado | Alta | Baixa | Média-alta |

**Decisão:** microsserviços vencem no cenário do e-commerce porque a **escala independente por domínio** é o fator determinante. O custo operacional alto é justificado pela receita que a Black Friday gera, e a consistência eventual é aceitável para catálogo e estoque (o pagamento usa transação local forte).

## Decisão

Adotamos **Arquitetura de Microsserviços** com:

- **API Gateway** (Kong/NGINX) como ponto de entrada único, roteando requisições para os serviços internos.
- **Serviços independentes** por domínio de negócio: Catálogo, Carrinho, Pagamento, Pedidos, Notificações, Recomendação.
- **Banco de dados por serviço** (database-per-service): PostgreSQL para Pedidos e Pagamento, Redis para Carrinho, Elasticsearch para Recomendação, MongoDB para Notificações.
- **Comunicação síncrona** via REST/gRPC para operações de leitura e consulta.
- **Comunicação assíncrona** via Message Broker (Apache Kafka) para eventos de domínio (pedido criado, pagamento confirmado, etc.).
- **Circuit Breaker** (Resilience4j) para isolar falhas entre serviços.
- **Orquestração** com Kubernetes para escala automática (HPA — Horizontal Pod Autoscaler).
- **Observabilidade** com Grafana (métricas), Jaeger (tracing distribuído) e ELK (logs centralizados).

## Consequências

### Positivas (benefícios)

- **Escalabilidade independente:** o serviço de Catálogo pode escalar para 50 réplicas na Black Friday enquanto o serviço de Notificações mantém 2 réplicas. Pagamos apenas pelo que usamos.
- **Tolerância a falhas:** se o serviço de Recomendação cair, o Catálogo e o Checkout continuam funcionando. O Circuit Breaker impede que a falha se propague em cascata.
- **Deploy independente:** a equipe de Pagamentos faz deploy sem bloquear a equipe de Catálogo. Isso reduz o time-to-market de novas features.
- **Liberdade tecnológica:** cada serviço pode usar a linguagem e o banco de dados mais adequados para seu domínio.
- **Alinhamento organizacional:** a arquitetura reflete a estrutura das equipes (Lei de Conway), dando autonomia a cada time.

### Negativas (dívidas técnicas / desafios)

- **Complexidade operacional alta:** exige Kubernetes, API Gateway, service discovery, monitoramento distribuído (Grafana + Jaeger), CI/CD por serviço. A equipe precisa de maturidade em DevOps.
- **Consistência eventual:** o estoque pode levar segundos para sincronizar entre serviços. Operações que cruzam domínios (ex: pedido que envolve estoque + pagamento) exigem padrões como Saga, que são complexos de implementar e debugar.
- **Latência de rede:** chamadas entre serviços adicionam overhead de rede (~1-5ms por hop). Em fluxos que encadeiam 3-4 serviços, isso pode impactar o tempo de resposta.
- **Complexidade de testes:** testes de integração end-to-end são mais difíceis quando o sistema é distribuído. É necessário investir em Contract Testing (Pact) e ambientes de staging fidedignos.
- **Custo de infraestrutura:** a operação de Kubernetes, observabilidade e múltiplos bancos de dados é mais cara do que um monolito. Justifica-se pelo volume de receita que a Black Friday gera.

### O que precisará ser revisitado

- Se o custo de Kafka se tornar proibitivo, avaliar alternativas como Amazon SQS ou RabbitMQ para filas mais simples.
- Se a latência entre serviços crescer além do aceitável, considerar consolidar serviços com alto acoplamento de dados (ex: Carrinho + Pedidos).
- Monitorar a dívida de testes distribuídos e investir em Contract Testing antes que o número de serviços ultrapasse 10.
