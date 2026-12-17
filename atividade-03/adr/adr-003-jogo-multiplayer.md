# ADR-003: Cliente-Servidor Autoritativo (UDP) + Orientado a Eventos para o Jogo Multiplayer

**Status:** Aceito
**Data:** 2026-12-03

---

## Contexto

O jogo é um battle royale online onde 100 jogadores entram em um mapa, coletam itens e se enfrentam até restar um vencedor. Cada partida dura de 15 a 25 minutos. O estado do jogo — posição, vida, inventário de cada jogador — precisa ser sincronizado entre todos os 100 clientes em tempo real, com o servidor atualizando o estado 60 vezes por segundo (tick rate 60Hz). O jogador precisa ver o resultado de sua ação em menos de 50ms; acima disso, o jogo "trava" e a experiência é inaceitável.

## Fatores de Decisão

- **Latência é existencial:** acima de 50ms o jogo é injogável. Qualquer overhead de protocolo (handshake HTTP, serialização JSON) é inaceitável no game loop.
- **Servidor autoritativo:** o servidor deve ser a única fonte de verdade do estado do jogo para prevenir trapaças (aimbot, wallhack, speed hack).
- **Efêmeridade das partidas:** cada partida dura ~20 minutos e é descartável. Dados persistentes (ranking, inventário) vivem fora do game server.
- **Escala por sala:** cada partida é isolada. 1.000 partidas simultâneas = 1.000 servidores independentes.
- **Modelo de receita:** battle pass, skins e moedas virtuais dependem de retenção de jogadores, que depende de experiência fluida (baixa latência).

## Alternativas Consideradas

### Opção A: Cliente-Servidor autoritativo com UDP + Eventos (escolhida)

| Dimensão | Avaliação |
|---|---|
| Latência | **Excelente** — UDP sem handshake por mensagem e sem bloqueio por pacote perdido; o próximo snapshot substitui o anterior |
| Prevenção de trapaças | **Excelente** — servidor autoritativo, clientes enviam apenas inputs |
| Escalabilidade | **Excelente** — horizontal por sala; cada partida = 1 game server isolado |
| Complexidade | **Alta** — sincronização de estado a 60Hz, prediction, interpolação, reconciliation |
| Resiliência | **Média** — game server stateful; crash = partida perdida |
| Custo | **Alto** — servidores dedicados por partida com CPU e memória reservados |

**Prós:** latência mínima, servidor autoritativo previne trapaças, escala elástica por sala, backend desacoplado via eventos para dados persistentes.

**Contras:** game server stateful (crash perde a partida), complexidade de sincronização, protocolo próprio sobre UDP, custo de servidores dedicados, dependência de qualidade de rede do jogador.

**Por que UDP e não WebSocket:** WebSocket roda sobre TCP, que entrega tudo em ordem. Se um pacote se perde, todos os seguintes ficam retidos até o reenvio (*head-of-line blocking*), o que gera picos de lag justamente em redes móveis instáveis. Num jogo cujo estado é renovado 60 vezes por segundo, um snapshot perdido não precisa ser reenviado: o próximo já o substitui. Por isso o loop de jogo usa UDP, e WebSocket fica só como alternativa para a versão web, aceitando latência pior.

### Opção B: Peer-to-Peer (P2P)

| Dimensão | Avaliação |
|---|---|
| Latência | **Variável** — depende da conexão entre os peers; boa entre vizinhos, ruim entre continentes |
| Prevenção de trapaças | **Péssima** — sem servidor central, cada peer pode manipular seu estado |
| Escalabilidade | **Boa** — sem servidor central, custo de infra é zero |
| Complexidade | **Muito alta** — NAT traversal, sincronização de estado distribuída entre 100 peers |
| Resiliência | **Baixa** — se o peer host sair, a partida pode cair |
| Custo | **Muito baixo** — sem servidores dedicados |

**Prós:** custo de infraestrutura quase zero, sem servidor central para gerenciar.

**Contras:** sem servidor autoritativo (trapaça endêmica), NAT traversal complexo, latência variável e imprevisível entre 100 peers, sincronização de estado distribuída entre 100 nós é exponencialmente complexa.

**Por que foi descartada:** em um battle royale competitivo, a ausência de servidor autoritativo torna trapaça trivial e indetectável. Além disso, sincronizar estado entre 100 peers é exponencialmente mais complexo do que entre 100 clientes e 1 servidor (100 conexões vs. 4.950 conexões). P2P funciona para jogos cooperativos 1v1 ou 4-player, não para 100-player.

### Opção C: HTTP REST com Polling

| Dimensão | Avaliação |
|---|---|
| Latência | **Inaceitável** — handshake HTTP + serialização JSON a cada request; mínimo ~50-100ms por round-trip |
| Prevenção de trapaças | **Boa** — servidor central processa tudo |
| Escalabilidade | **Boa** — stateless, fácil de escalar horizontalmente |
| Complexidade | **Baixa** — modelo request-response familiar |
| Resiliência | **Alta** — stateless, fácil de recuperar |
| Custo | **Médio** — sem estado no servidor, mas alto volume de requests (60 req/s × 100 jogadores) |

**Prós:** modelo familiar, stateless, fácil de debugar, tecnologia madura.

**Contras:** latência de handshake HTTP inviabiliza tempo real a 60Hz. 100 jogadores × 60 requests/segundo = 6.000 req/s por partida, cada um com overhead de HTTP (headers, TLS handshake). O jogo "travaria" constantemente.

**Por que foi descartada:** o overhead de HTTP (handshake + headers + TLS) adiciona ~20-50ms por request. Com tick rate de 60Hz (16ms por tick), é matematicamente impossível: o tempo do protocolo é maior que o tempo disponível entre ticks.

### Opção D: Microsserviços Tradicionais (REST entre serviços)

| Dimensão | Avaliação |
|---|---|
| Latência | **Alta** — chamadas REST entre serviços adicionam 1-5ms por hop; game loop com 3 hops = 3-15ms extras |
| Prevenção de trapaças | **Boa** — servidor central |
| Escalabilidade | **Excelente** — cada serviço escala independente |
| Complexidade | **Alta** — distribuído + game loop |
| Resiliência | **Média** — Circuit Breaker entre serviços |
| Custo | **Alto** — Kubernetes, observabilidade, múltiplos serviços |

**Prós:** separação de responsabilidades, deploy independente, tolerância a falhas parciais.

**Contras:** a latência acumulada entre serviços no game loop torna impossível manter o tick rate de 60Hz. Se o game server precisa consultar um serviço de inventário e um serviço de colisão a cada tick, os ~5-10ms extras são inaceitáveis. O game loop precisa ser monolítico e in-memory por design.

**Por que foi descartada:** o game loop a 60Hz (16ms por tick) não tolera chamadas de rede entre serviços. O game server deve ter tudo que precisa em memória: posições, hitboxes, inventários. Microsserviços fazem sentido para o backend (ranking, perfil, analytics), não para o loop de jogo em tempo real.

## Análise de Trade-offs

| Trade-off | Cliente-Servidor UDP + Eventos | P2P | HTTP Polling | Microsserviços |
|---|---|---|---|---|
| Latência (<50ms) | ✅ Sem handshake nem bloqueio por perda | ❌ Variável, imprevisível | ❌ ~50-100ms por request | ⚠️ 3-15ms extras por hop |
| Anti-cheat | ✅ Server autoritativo | ❌ Sem autoridade central | ✅ Server central | ✅ Server central |
| Escala por sala | ✅ 1 server por partida | ❌ P2P não escala para 100 | ✅ Stateless | ✅ Por serviço |
| Game server crash | ❌ Partida perdida | ❌ Partida perdida | ✅ Stateless, retomável | ⚠️ Depende do design |
| Custo | ⚠️ Servidores dedicados | ✅ Quase zero | ⚠️ Alto volume de requests | ⚠️ K8s + observabilidade |
| Complexidade | ⚠️ Prediction, interpolação | ❌ NAT, sinc. distribuída | ✅ Request-response simples | ⚠️ Game loop + distribuído |

**Decisão:** Cliente-Servidor autoritativo sobre UDP vence porque é a **única opção que atende ao requisito de latência <50ms** com 100 jogadores e servidor autoritativo. P2P não escala e não previne trapaça. HTTP polling é matematicamente inviável a 60Hz. Microsserviços adicionam latência no game loop. O backend orientado a eventos resolve os dados persistentes (ranking, perfil, analytics) sem afetar o tempo real.

## Decisão

Adotamos **Cliente-Servidor autoritativo sobre UDP (tempo real) + Arquitetura Orientada a Eventos (backend assíncrono)**:

- **Game Server autoritativo** por partida: mantém o estado verdadeiro do mundo em memória (posições, hitboxes, inventários, vida). Os clientes enviam apenas inputs (teclas); o servidor calcula o resultado e distribui o snapshot atualizado.
- **Transporte UDP** entre cada cliente e o game server, com serialização binária compacta a 60 ticks/segundo: snapshots de estado sem reenvio (o próximo substitui o perdido) e confiabilidade seletiva só para eventos críticos (ex.: eliminação, compra de item). Tráfego criptografado (ex.: DTLS). WebSocket apenas como alternativa para clientes web.
- **Escala horizontal por sala:** cada partida roda em um game server dedicado, provisionado por Kubernetes. Partidas terminadas liberam o servidor.
- **Matchmaking** como serviço REST separado que agrupa jogadores por ranking (MMR) e provisiona game servers via Kubernetes API.
- **Autenticação** via serviço REST separado (JWT), validado na conexão com o game server.
- **Event Bus (Apache Kafka)** para o backend assíncrono: eventos `partida_finalizada`, `jogador_eliminado`, `conquista_desbloqueada` são consumidos por serviços de Ranking, Perfil e Analytics.
- **Técnicas de compensação de latência:** client-side prediction, interpolação de estado e server reconciliation.

## Consequências

### Positivas (benefícios)

- **Latência mínima:** UDP não tem handshake por mensagem nem trava esperando o reenvio de um pacote perdido. Com serialização binária, cada pacote tem poucos bytes, o que ajuda a manter o round-trip abaixo de 50ms.
- **Prevenção de trapaças:** o servidor é a autoridade. Clientes enviam inputs e recebem estado — não calculam nada. Hacks no cliente são detectáveis (server-side validation).
- **Escala elástica por demanda:** no lançamento de uma temporada, o sistema sobe centenas de game servers em minutos. Quando o pico passa, servidores são destruídos.
- **Isolamento de falhas:** se um game server crasha, apenas 1 partida de 100 jogadores é afetada. As demais partidas continuam normalmente.
- **Backend desacoplado:** Ranking, Perfil e Analytics não afetam o game loop. Consomem eventos assíncronos, sem adicionar latência.

### Negativas (dívidas técnicas / desafios)

- **Game server stateful:** se o servidor crashar, a partida é perdida irreversivelmente. Aceitável porque partidas duram ~20 minutos — o jogador entra em outra.
- **Complexidade de sincronização:** manter 100 clientes sincronizados a 60Hz exige prediction, interpolação e reconciliation. Bugs causam "teleportação" de jogadores e hits que não registram.
- **Custo de infraestrutura:** servidores dedicados por partida com CPU e memória reservados. Com milhares de partidas simultâneas, o custo é alto. Mitigado com instâncias spot/preemptive (até 70% mais baratas).
- **Protocolo de rede próprio:** ordenação, confiabilidade seletiva e criptografia, que o TCP/TLS dariam prontos, precisam ser implementados (ou adotados de uma biblioteca de netcode) e testados pela equipe.
- **Dependência de rede:** experiência depende da conexão do jogador. Ping alto (>100ms) degrada a experiência independentemente da arquitetura. Mitigado com servidores regionais (São Paulo, Virgínia, Frankfurt).

### O que precisará ser revisitado

- Se o custo de game servers se tornar proibitivo, avaliar containers mais leves (ex: Firecracker microVMs) ou serverless gaming (AWS GameLift Anywhere).
- Se o tick rate de 60Hz for excessivo para mobile, considerar tick rate adaptativo (30Hz para mobile, 60Hz para PC/console).
- Se o matchmaking demorar mais de 30s com base grande, investir em algoritmos de relaxamento progressivo de critérios.
