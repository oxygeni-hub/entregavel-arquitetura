# Descrição do Sistema — RangoJá (app de delivery)

> **Premissa do grupo.** O enunciado prevê que cada grupo receba do professor a descrição textual de um sistema. Esta descrição foi **elaborada pelo grupo** como cenário de trabalho, no formato que um cliente entregaria. Todos os números (volumes, equipe, orçamento, prazos) são **premissas fictícias**, usadas para tornar os requisitos mensuráveis. *RangoJá* é um nome fictício.

---

## O negócio

O **RangoJá** é uma startup maranhense que quer lançar um marketplace de delivery de comida conectando **clientes**, **restaurantes** e **entregadores**. O lançamento será em **São Luís (MA)**. Se a operação der certo, o plano é expandir para **Teresina e Fortaleza em até 12 meses**.

O diferencial comercial é a **taxa de comissão menor** que a dos grandes concorrentes, voltada a restaurantes de bairro. Por isso a empresa precisa operar com **custo de infraestrutura enxuto**.

## Como o sistema é usado

**Cliente (app Android/iOS)**
- Cadastra-se com número de celular (código de verificação por SMS).
- Busca restaurantes próximos, vê cardápios com fotos e monta o carrinho.
- Paga com cartão de crédito/débito ou Pix.
- Acompanha o pedido em tempo real, incluindo a posição do entregador no mapa.
- Avalia o restaurante e o entregador após a entrega.

**Restaurante (painel web, usado em tablet ou computador no balcão)**
- Recebe novos pedidos com **alerta sonoro imediato**, aceita ou recusa e informa quando o pedido está pronto.
- Mantém cardápio, preços, fotos e horário de funcionamento.
- Consulta vendas e o extrato de repasses.

**Entregador (app Android)**
- Fica "disponível" e recebe ofertas de corrida próximas.
- Aceita a corrida, retira o pedido, navega até o cliente e confirma a entrega.
- Durante a entrega, o app envia a localização **a cada 5 segundos**.

**Operação financeira**
- O RangoJá cobra o cliente, retém a comissão e faz **repasse semanal** a restaurantes e entregadores.

## Volumes esperados (premissas)

| Indicador | Lançamento | Meta em 12 meses (3 cidades) |
|---|---|---|
| Clientes cadastrados | 40 mil | 120 mil |
| Restaurantes ativos | 300 | 800 |
| Entregadores ativos | 250 | 600 |
| Pedidos por dia (média) | 2 mil | 6 mil |
| Pico do jantar (19h–21h) | 500 pedidos/hora | 1.500 pedidos/hora |
| Pico excepcional (final de campeonato, chuva forte) | até 3× o pico normal | até 4.500 pedidos/hora |

Horário de operação: **todos os dias, das 10h às 2h**.

## O que o cliente (stakeholder) disse

- *"Se o app cair numa sexta à noite, o restaurante volta para o concorrente no dia seguinte."*
- *"O restaurante não pode perder pedido. O alerta tem que tocar na hora."*
- *"Não queremos guardar cartão de ninguém. Já basta a LGPD."*
- *"A busca tem que ser instantânea. Cliente com fome não espera."*
- *"Temos que lançar em 6 meses e começar a expandir logo depois."*

## Restrições informadas

- **Equipe:** 6 desenvolvedores, 1 designer e 1 product owner. Só um dos desenvolvedores tem experiência com infraestrutura/DevOps. Não há equipe de SRE nem de plantão 24h.
- **Orçamento de infraestrutura:** teto de **R$ 15 mil por mês** no primeiro ano.
- **Prazo:** MVP em produção em **6 meses**.
- **Nuvem:** a empresa recebeu créditos promocionais da **AWS** e quer usá-los.
- **Conformidade:** LGPD (dados pessoais e de localização). Pagamentos com cartão exigem aderência ao PCI-DSS, a menos que os dados de cartão nunca passem pelos servidores do RangoJá.
- **Integrações obrigatórias:** gateway de pagamento (cartão e Pix), plataforma de mapas (endereços, rotas e tempo estimado), push notification (Android/iOS) e SMS.
