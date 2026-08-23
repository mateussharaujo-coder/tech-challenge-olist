# Trilha 3 — Comportamento e Pagamentos

## Base de análise
99.441 pedidos únicos, **96.096 clientes únicos** (`customer_unique_id`). RFM
calculado com data de referência = último dia de pedido no dataset + 1 dia.

## Métricas-chave
> ⚠️ **Pendente de recálculo** (correção de 2026-08-23): os valores abaixo foram gerados
> com pedidos `canceled`/`unavailable` ainda incluídos no cálculo de RFM (recompra,
> ticket médio) e distribuição de pagamento — ver "Decisões de dados aplicadas".
> Atualizar após rodar `04_comportamento_pagamentos.ipynb` corrigido.

- **Meio de pagamento dominante**: cartão de crédito, 76,6% dos pedidos (boleto
  19,9%, voucher 2,0%, débito 1,5%).
- **Parcelamento**: distribuição bimodal — pico em 1x (pagamento à vista, ~48% dos
  pedidos) e segundo pico em 10x (~5,4% dos pedidos, provável teto de parcelamento
  oferecido).
- **% de clientes que compraram mais de uma vez: 3,12%** (2.997 de 96.096).
- **Ticket médio por cliente (monetário RFM)**: R$ 166,59 (mediana R$ 108,00).
- **Retenção por coorte**: 0-1% em todos os meses subsequentes à primeira compra,
  para todas as coortes do período (set/2016 a out/2018).

## Achados

1. **Recompra é praticamente inexistente — este é o achado mais crítico do
   relatório até agora.** 96,9% dos clientes fizeram um único pedido e nunca
   voltaram. A retenção por coorte confirma visualmente: não há sinal de recompra
   relevante em nenhum mês seguinte à primeira compra, em nenhuma coorte analisada.
   Isso significa que todo o crescimento visto na Trilha 1 (mais pedidos/mês) vem
   de **aquisição de clientes novos**, não de uma base fidelizada — um modelo de
   crescimento caro e potencialmente insustentável sem investimento constante em
   aquisição.

2. **Cartão de crédito domina o checkout.** 76,6% de participação sugere que
   qualquer atrito na experiência de pagamento por cartão tem impacto
   desproporcional na conversão; oportunidades de otimização de checkout devem
   priorizar esse meio.

3. **Padrão bimodal de parcelamento** (à vista vs. 10x) sugere dois perfis de
   cliente distintos — possivelmente sensibilidade a preço/fluxo de caixa
   diferente. Pode informar segmentação de oferta (descontos à vista vs. parcelamento
   estendido).

4. **O cliente de maior valor (R$ 13.664,08) fez uma única compra**, não é um
   cliente recorrente de alto valor — reforça que não há uma base de clientes
   "âncora" fidelizados sustentando a receita.

## Decisões de dados aplicadas

- **Correção (2026-08-23):** o cálculo de `pedidos` passou a excluir explicitamente
  pedidos com `order_status` em `canceled`/`unavailable`, mesmo critério aplicado na
  Trilha 1 (Receita). Antes, esses pedidos entravam no RFM (recompra, ticket médio) e
  na distribuição de meios de pagamento, o que infla artificialmente esses números
  (pedidos cancelados/indisponíveis não representam receita nem comportamento de
  pagamento efetivado).
- 3 pedidos com `payment_type_principal = "not_defined"` — mantidos, sem impacto
  relevante (0,003% da base).
- 2 pedidos com `payment_installments_max = 0` — inconsistência pontual de registro,
  mantidos no dataset sem tratamento especial (impacto irrelevante).
- 3 clientes com `monetario = 0` no RFM — provavelmente pedidos sem registro de
  pagamento associado (mesmo tipo de gap observado no ETL entre `orders` e outras
  tabelas). Mantidos, sem impacto relevante.
- RFM e retenção calculados por `customer_unique_id`, não `customer_id` (que é
  gerado por pedido, não por pessoa) — decisão essencial para não subestimar
  recompra.

## Próximos passos
- Este achado (baixíssima recompra) deve ser o ponto central da Trilha 5
  (Oportunidades e Recomendação) — a recomendação de maior impacto para
  investidores provavelmente é sobre estratégia de retenção, não apenas aquisição.
- Cruzar com a Trilha 4 (Satisfação): testar se clientes com nota baixa (atrasos,
  etc.) têm ainda menos chance de recompra do que a média já baixa.
