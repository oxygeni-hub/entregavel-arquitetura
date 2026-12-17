# ADR-002: Monolito Modular para o App Bancário

**Status:** Aceito
**Data:** 2026-12-03

---

## Contexto

O app bancário é um banco digital que oferece transferências via Pix, pagamento de boletos, investimentos em renda fixa e consulta de extratos. Cada transação envolve dinheiro real e é regulada pelo Banco Central do Brasil, que exige rastreabilidade completa, proteção de dados (LGPD) e consistência transacional absoluta. Uma inconsistência de saldo — debitar da conta A sem creditar na conta B — pode gerar processo judicial, multa regulatória e perda de confiança dos clientes.

## Fatores de Decisão

- **Regulação:** a regulação do sistema financeiro (Banco Central, LGPD) exige rastreabilidade das operações e controles de segurança. Como o app emite cartões, o padrão PCI-DSS também se aplica; a ISO 27001 é desejável para demonstrar maturidade a parceiros e auditores.
- **Risco financeiro:** inconsistência de saldo gera processo judicial e multa. O custo de um bug é ordens de grandeza maior do que em e-commerce.
- **Superfície de ataque:** quanto menos componentes expostos em rede, menos vetores de ataque. Dados financeiros são alvos de alto valor.
- **Volume previsível:** o volume de transações bancárias é alto, mas previsível — não tem "Black Friday de Pix". Escala elástica não é o driver principal.
- **Equipe enxuta:** a equipe de engenharia é de ~15 pessoas. A complexidade operacional de microsserviços não se justifica para o tamanho do time.

## Alternativas Consideradas

### Opção A: Monolito Modular (escolhida)

| Dimensão | Avaliação |
|---|---|
| Complexidade operacional | **Baixa** — um deploy, um processo, um pipeline de CI/CD |
| Custo de infraestrutura | **Baixo** — um servidor + réplicas de leitura |
| Consistência transacional | **Excelente** — transações ACID nativas sem Saga/2PC |
| Segurança | **Excelente** — uma porta, um perímetro, superfície de ataque mínima |
| Auditoria | **Excelente** — logs centralizados no mesmo processo e banco |
| Escalabilidade | **Limitada** — vertical + réplicas de leitura |
| Familiaridade da equipe | **Alta** — modelo tradicional, fácil de auditar e certificar |

**Prós:** transações ACID nativas, superfície de ataque reduzida, auditoria centralizada, simplicidade operacional, conformidade facilitada (PCI-DSS, ISO 27001), menor custo de operação.

**Contras:** escala horizontal limitada, deploy tudo-ou-nada, risco de acoplamento interno, ponto único de falha (mitigado com redundância).

### Opção B: Microsserviços

| Dimensão | Avaliação |
|---|---|
| Complexidade operacional | **Alta** — Kubernetes, service mesh, observabilidade distribuída |
| Custo de infraestrutura | **Alto** — múltiplos serviços, bancos, message broker |
| Consistência transacional | **Fraca** — exige Saga ou Two-Phase Commit para transações cross-service |
| Segurança | **Média** — múltiplas portas, múltiplos perímetros, comunicação entre serviços em rede |
| Auditoria | **Complexa** — traces distribuídos, logs espalhados entre serviços |
| Escalabilidade | **Excelente** — cada serviço escala independente |
| Familiaridade da equipe | **Baixa** — requer maturidade em DevOps que a equipe atual não tem |

**Prós:** escala independente por domínio, deploy isolado por equipe, tolerância a falhas parciais.

**Contras:** transações ACID distribuídas são frágeis (Saga adiciona ~50% de código só para compensação), auditoria distribuída complica compliance, superfície de ataque maior, custo operacional desproporcional para o volume previsível.

**Por que foi descartada:** no domínio financeiro, a consistência transacional é inegociável. Implementar Saga para uma transferência Pix (débito + crédito + notificação + registro de auditoria) adiciona complexidade e pontos de falha em um contexto onde falha = dinheiro perdido + multa regulatória. A equipe de 15 pessoas não tem capacidade de operar Kubernetes e microsserviços com a maturidade necessária.

### Opção C: Monolito Tradicional (sem módulos)

| Dimensão | Avaliação |
|---|---|
| Complexidade operacional | **Muito baixa** — um código, um deploy |
| Consistência transacional | **Excelente** — ACID nativo |
| Segurança | **Excelente** — perímetro único |
| Manutenibilidade | **Péssima** — sem fronteiras internas, código vira "big ball of mud" |
| Escalabilidade | **Limitada** — igual ao modular |
| Testabilidade | **Baixa** — testes são lentos e frágeis sem isolamento de módulos |

**Prós:** a mais simples de todas as opções.

**Contras:** sem fronteiras entre módulos, o código se acopla rapidamente. Em 1-2 anos, qualquer mudança no módulo de Pix pode quebrar investimentos. Testes ficam lentos e frágeis. Migração futura para microsserviços é muito mais cara.

**Por que foi descartada:** a ausência de fronteiras internas leva ao "big ball of mud" em médio prazo. O monolito **modular** preserva a simplicidade operacional do monolito tradicional enquanto mantém fronteiras claras que facilitam evolução futura e testes isolados.

## Análise de Trade-offs

| Trade-off | Monolito Modular | Microsserviços | Monolito Tradicional |
|---|---|---|---|
| Consistência (Pix) | ACID nativo (simples, confiável) | Saga/2PC (complexo, frágil) | ACID nativo |
| Segurança (superfície) | 1 perímetro | N perímetros | 1 perímetro |
| Auditoria (compliance) | Centralizada | Distribuída (complexa) | Centralizada |
| Escala horizontal | Limitada (vertical) | Excelente (por serviço) | Limitada |
| Evolução futura | Módulos extraíveis | Já distribuído | Difícil (tudo acoplado) |
| Custo operacional | Baixo | Alto | Muito baixo |

**Decisão:** o monolito modular vence no cenário bancário porque a **consistência transacional** e a **segurança** são inegociáveis, e a escala elástica não é o driver — o volume é previsível. O custo de complexidade dos microsserviços não se justifica quando a consequência de falha é multa regulatória e processo judicial.

## Decisão

Adotamos **Monolito Modular** com:

- **Processo único** onde todos os módulos rodam juntos, compartilhando o mesmo runtime e banco de dados transacional (PostgreSQL).
- **Módulos internos** com fronteiras claras e interfaces bem definidas: Transferências, Investimentos, Cartões, Autenticação, Auditoria, Notificações. Cada módulo expõe uma API interna (interface Java/Kotlin) e não acessa diretamente tabelas de outros módulos.
- **Transações ACID nativas:** `BEGIN → DEBIT → CREDIT → AUDIT_LOG → COMMIT` no mesmo processo.
- **Camada de segurança unificada:** um único perímetro de rede, criptografia TLS centralizada, autenticação multifator (MFA), WAF e rate limiting no ponto de entrada.
- **Logs centralizados:** toda ação é registrada em um audit log transacional no mesmo banco (na mesma transação ACID), garantindo rastreabilidade completa.
- **Escala vertical** (servidores maiores) + **réplicas de leitura** (para consultas de extrato e relatórios) + **blue-green deployment** (para deploys sem downtime).

## Consequências

### Positivas (benefícios)

- **Consistência forte garantida:** todas as operações financeiras acontecem dentro de uma transação ACID nativa. `BEGIN → DEBIT → CREDIT → COMMIT` — simples, confiável, auditável.
- **Superfície de ataque reduzida:** um único deploy, uma única porta de rede, um único perímetro de segurança. Menos componentes expostos = menos vetores de ataque.
- **Auditoria centralizada:** todos os logs estão no mesmo processo e banco. O audit log é escrito na mesma transação ACID da operação. Auditores do Banco Central acessam um único ponto.
- **Simplicidade operacional:** um pipeline de CI/CD, um artefato de deploy, um processo para monitorar. Certificações (PCI-DSS, ISO 27001) são mais simples de obter.
- **Evolução facilitada:** módulos com fronteiras claras podem ser extraídos para serviços independentes no futuro, quando (e se) a escala justificar. É o "caminho pavimentado" para microsserviços.

### Negativas (dívidas técnicas / desafios)

- **Escala horizontal limitada:** o monolito escala verticalmente (servidor maior), com teto físico. Réplicas de leitura absorvem consultas, mas escritas ficam concentradas no primário.
- **Deploy tudo-ou-nada:** uma atualização no módulo de Investimentos exige reimplantar todo o monolito. Mitigado com blue-green deployment para zero-downtime.
- **Risco de acoplamento interno:** se as fronteiras entre módulos não forem respeitadas (ex: módulo de Transferências acessando tabelas do módulo de Cartões), o monolito se degenera. Exige disciplina via code reviews, ArchUnit e regras de linting.
- **Ponto único de falha:** se o processo cair, todo o sistema fica indisponível. Mitigado com múltiplas instâncias atrás de load balancer e health checks automáticos.

### O que precisará ser revisitado

- Se o banco crescer para 50M+ de clientes e o volume de Pix saturar o banco primário, extrair o módulo de Pix para um serviço isolado (o "Strangler Fig" gradual).
- Se a equipe crescer para 50+ engenheiros, o deploy tudo-ou-nada pode se tornar gargalo. Nesse ponto, microsserviços fazem sentido organizacionalmente (Lei de Conway).
- Monitorar o acoplamento entre módulos com métricas de ArchUnit a cada sprint.
