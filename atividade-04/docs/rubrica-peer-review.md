# Rubrica de Peer Review — Projeto Final de Arquitetura

Rubrica criada pelo grupo do **RangoJá** para avaliar os projetos dos outros grupos, no estilo da avaliação entre pares do Capstone da Coursera.

**Como usar:** copie a seção [Formulário de avaliação](#formulário-de-avaliação) para um arquivo novo (ex.: `peer-review-grupo-X.md`), preencha uma nota de 1 a 4 em cada critério e escreva os comentários. Para cada critério, cite **onde** viu o problema ou o acerto (diagrama, seção do README, slide).

---

## Princípios de um bom feedback

1. **Específico:** aponte o elemento exato ("o serviço de Pagamento no Diagrama de Componentes"), não o projeto em geral.
2. **Ligado a um requisito:** diga qual RNF ou atributo de qualidade é afetado.
3. **Com alternativa:** toda oportunidade de melhoria vem com uma sugestão concreta.
4. **Com o vocabulário da disciplina:** acoplamento, ponto único de falha, consistência eventual, trade-off, escalabilidade horizontal...
5. **Sobre o trabalho, nunca sobre as pessoas.**

| ❌ Feedback raso | ✅ Feedback profissional |
|---|---|
| "Achei legal." | "A escolha de microsserviços atende ao requisito de escalabilidade, mas o diagrama não mostra o API Gateway. Sem ele, os apps chamam cada serviço diretamente, o que gera acoplamento. Sugestão: incluir o gateway e mostrar o roteamento." |
| "Faltou coisa no diagrama." | "O Serviço de Notificações aparece no Diagrama de Componentes, mas não está em nenhum nó do Diagrama de Implantação. Onde ele roda? Sugestão: adicioná-lo ao cluster de contêineres." |
| "Tem que ser mais rápido." | "O RNF de desempenho diz apenas 'o sistema deve ser rápido'. Sem meta, não dá para testar. Sugestão: 'busca em até 200 ms no p95'." |
| "Muito complexo." | "Para uma equipe de 4 pessoas, 12 microsserviços parecem desproporcionais: cada um precisa de pipeline e monitoramento. Vale justificar ou considerar um monolito modular com 3 ou 4 módulos." |

---

## Critérios e níveis

Escala: **4 = Excelente · 3 = Bom · 2 = Parcial · 1 = Insuficiente**. Pontuação máxima: **28 pontos** (7 critérios).

### C1. Análise do cenário e restrições
| 4 | 3 | 2 | 1 |
|---|---|---|---|
| Extrai do texto todas as restrições relevantes (equipe, orçamento, prazo, regulação) e mostra o impacto de cada uma na arquitetura | Lista as restrições principais, mas o impacto de algumas não fica claro | Lista poucas restrições, sem relacioná-las às decisões | Não identifica restrições |

### C2. RNFs e priorização de atributos (ISO 25010)
| 4 | 3 | 2 | 1 |
|---|---|---|---|
| RNFs com **metas mensuráveis**, ligados à ISO 25010; prioridade explícita com justificativa de negócio; diz o que foi rebaixado | RNFs ligados à ISO 25010 e priorizados, mas algumas metas são vagas | Lista atributos sem metas ou sem justificar a ordem | Atributos genéricos ("rápido", "seguro"), sem priorização |

### C3. Diagrama de Componentes
| 4 | 3 | 2 | 1 |
|---|---|---|---|
| Mostra os principais componentes, **responsabilidades**, interfaces e **formas de comunicação** (síncrona × assíncrona) com legenda; segue a notação UML | Componentes e comunicação claros, mas faltam responsabilidades ou legenda | Componentes sem indicar como se comunicam | Diagrama ausente ou ilegível |

### C4. Diagrama de Implantação
| 4 | 3 | 2 | 1 |
|---|---|---|---|
| Mostra nós, ambientes de execução e artefatos (UML); redundância, redes pública e privada, bancos, CDN e balanceadores; protocolos nas conexões | Infraestrutura principal clara, mas faltam protocolos ou a visão de redundância | Mostra servidores soltos, sem artefatos nem conexões | Diagrama ausente ou é uma cópia do de componentes |

### C5. Consistência entre os diagramas
| 4 | 3 | 2 | 1 |
|---|---|---|---|
| **Todo** componente tem um lugar na implantação, e isso é explicitado (ex.: tabela de mapeamento); nomes iguais nos dois diagramas | Quase todos os componentes aparecem na implantação; pequenas diferenças de nome | Vários componentes sem lugar na implantação | Os diagramas parecem de sistemas diferentes |

### C6. Justificativa e trade-offs
| 4 | 3 | 2 | 1 |
|---|---|---|---|
| Cada decisão aponta o requisito que atende, a **alternativa descartada** e o **custo assumido**; riscos e gatilhos de evolução documentados | Decisões justificadas, mas os custos aparecem só em parte | Justifica o estilo sem falar em custos ou alternativas ("escolhemos porque é moderno") | Sem justificativa |

### C7. Apresentação (pitch)
| 4 | 3 | 2 | 1 |
|---|---|---|---|
| Fala a língua do stakeholder (dinheiro, prazo, risco); usa analogias; mostra os diagramas; responde ao cenário de crise; cabe em 10–15 min | Clara e no tempo, mas técnica demais em alguns trechos | Lê slides ou foge muito do tempo; não traduz para o negócio | Desorganizada ou incompleta |

---

## Formulário de avaliação

```markdown
# Peer Review — Grupo [nome/número do grupo avaliado]

**Sistema avaliado:** [ex.: plataforma de streaming]
**Avaliado por:** Grupo RangoJá — [nomes]
**Data:** [dd/mm/aaaa]

## Notas

| Critério | Nota (1–4) | Evidência (onde vimos) |
|---|:---:|---|
| C1. Cenário e restrições | | |
| C2. RNFs e priorização ISO 25010 | | |
| C3. Diagrama de Componentes | | |
| C4. Diagrama de Implantação | | |
| C5. Consistência entre diagramas | | |
| C6. Justificativa e trade-offs | | |
| C7. Apresentação | | |
| **Total** | **/28** | |

## Pontos fortes (pelo menos 2)
1. [O quê] — [por que é bom, ligado a qual requisito]
2.

## Oportunidades de melhoria (pelo menos 2, cada uma com sugestão)
1. [Problema] — [requisito ou atributo afetado] — **Sugestão:** [alternativa concreta]
2.

## Pergunta para o grupo
[Uma pergunta que ajude o grupo a pensar num cenário que não cobriu. Ex.: "O que acontece com os pedidos em andamento se o banco principal cair?"]

## Padrões e antipadrões identificados
- Padrões bem aplicados: [ex.: Outbox, Circuit Breaker, CDN para conteúdo estático]
- Antipadrões ou riscos: [ex.: banco compartilhado entre microsserviços, ponto único de falha]
```

---

## Checklist rápido para o avaliador

Antes de entregar a avaliação, confira:

- [ ] Toda nota abaixo de 4 tem uma evidência e uma sugestão
- [ ] Há pelo menos 2 pontos fortes e 2 oportunidades de melhoria
- [ ] Nenhum comentário é genérico ("legal", "bom", "faltou coisa")
- [ ] Os comentários citam requisitos ou atributos de qualidade
- [ ] O tom é construtivo e fala do trabalho, não das pessoas
