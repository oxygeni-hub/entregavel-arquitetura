# Roteiro da Apresentação — Pitch do RangoJá

**Duração-alvo:** 13 minutos (faixa permitida: 10 a 15) + perguntas.
**Público:** sócios e investidores do RangoJá. Pouco vocabulário técnico, muito interesse em **dinheiro, prazo e risco**.
**Slides:** [`../apresentacao/apresentacao.pdf`](../apresentacao/apresentacao.pdf)

> Distribua os slides entre os integrantes e ensaie com cronômetro. Se estourar o tempo, encurte os slides 8 e 12, nunca o 9 (custos) e o 10 (crise).

| Slide | Tema | Tempo | Quem fala | Mensagem principal (o que a plateia precisa lembrar) |
|:---:|---|:---:|---|---|
| 1 | Capa | 0:30 | [Integrante 1] | "Vamos mostrar como entregar um app confiável com o time e o orçamento que temos." |
| 2 | O problema | 1:00 | [Integrante 1] | Duas horas de jantar decidem o negócio. Ler **uma** citação do cliente em voz alta. |
| 3 | Restrições | 1:00 | [Integrante 1] | Equipe, orçamento e prazo eliminam opções antes de qualquer gosto pessoal. |
| 4 | Prioridades | 1:30 | [Integrante 2] | Confiabilidade é o nº 1 porque app fora do ar no jantar = restaurante perdido. Mostrar que cada meta tem número. |
| 5 | Analogia da cozinha | 1:00 | [Integrante 2] | Cozinha com praças (monolito modular), rádio separado (tempo real), quadro de comandas (eventos). |
| 6 | Diagrama de Componentes | 1:30 | [Integrante 3] | Seguir **um pedido** pelo diagrama: app → API Core → evento → alerta no restaurante. |
| 7 | Diagrama de Implantação | 1:30 | [Integrante 3] | Tudo duplicado em 2 data centers; mostrar onde roda cada componente do slide anterior. |
| 8 | Decisões traduzidas | 1:00 | [Integrante 4] | Ler 3 linhas da tabela, no máximo. Cada decisão = benefício de negócio. |
| 9 | Custos assumidos | 1:00 | [Integrante 4] | **Dizer o lado ruim com tranquilidade.** É isso que dá credibilidade. |
| 10 | Crise: final de campeonato | 1:30 | [Integrante 4] | O que escala sozinho, onde aperta (banco, gateway) e o plano da véspera. |
| 11 | Queda de um data center | 1:00 | [Integrante 3] | Linha do tempo: em 1 a 2 minutos o sistema se recupera, sem perder pedido pago. |
| 12 | Gatilhos de evolução | 0:30 | [Integrante 2] | "Sabemos quando mudar, e a mudança é por números, não por moda." |
| 13 | Encerramento | 0:30 | [Integrante 1] | Repetir a frase final e abrir para perguntas. |
| | **Total** | **13:00** | | |

---

## Perguntas prováveis e respostas preparadas

**"Por que não microsserviços, se o iFood usa?"**
Porque o iFood tem centenas de engenheiros e escala nacional. Com 6 pessoas, cada serviço extra é mais um pipeline, mais monitoramento e mais uma falha de rede para a mesma equipe cuidar. Os módulos têm fronteiras rígidas justamente para que, quando os números pedirem (mais de 15 mil pedidos/hora ou mais de 15 desenvolvedores), dê para separar sem reescrever.

**"E se a AWS inteira de São Paulo cair?"**
Esse é o risco que aceitamos (decisão D-05). Cobri-lo exigiria uma segunda região ativa, o que praticamente dobra custo e complexidade. Hoje, nesse caso, restauramos o backup em outra região, num processo de horas. Reavaliamos quando a receita justificar.

**"Quanto isso vai custar por mês?"**
Não apresentamos um número porque ele depende dos preços vigentes e dos créditos da AWS. A arquitetura foi desenhada para caber no teto de R$ 15 mil: serviços cobrados por uso, sem servidores ociosos e com limite de escala automática. O valor final deve ser validado na calculadora da AWS antes do lançamento.

**"O que acontece se o gateway de pagamento cair?"**
Novos pagamentos ficam indisponíveis, porque não processamos cartão nós mesmos. Pedidos já pagos seguem normalmente. O plano de evolução prevê um segundo gateway para Pix se houver instabilidade frequente.

**"Por que o alerta ao restaurante não é instantâneo?"**
Ele leva até 3 segundos porque passa por uma fila com garantia de entrega. Trocamos alguns segundos pela certeza de que **nenhum pedido se perde**, que foi exatamente o que o cliente pediu.

**"Vocês não guardam o cartão do cliente? Como funciona a compra com um clique?"**
O gateway guarda o cartão e nos devolve um *token*, uma espécie de apelido do cartão que só tem valor para aquele gateway. Nós guardamos apenas o token.
