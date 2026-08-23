# Trilha 1 — Crescimento e Receita

## Período de análise
Dados confiáveis: **2016-09-04 a 2018-09-03**. Para análise de tendência, considerado
o período maduro **jan/2017 a ago/2018** — exclui o ramp-up inicial (set-dez/2016,
volume quase zero, operação recém-iniciada) e set/2018 (mês incompleto, dados só até
o dia 3).

## Métricas-chave (período maduro)
> ⚠️ **Pendente de recálculo.** Os valores abaixo foram gerados *antes* da correção
> descrita em "Decisões de dados aplicadas" (pedidos `canceled`/`unavailable` com
> item associado ainda entravam na receita). Após rodar o notebook corrigido, atualizar
> estes números.

- **Pedidos**: 98.353
- **Receita total**: R$ 15.786.203,57
- **Ticket médio**: estável na faixa de R$ 140–180/pedido ao longo de todo o período
  (não cresce nem cai de forma relevante).

## Achados

1. **Crescimento seguido de maturação.** O negócio saiu de quase zero pedidos/mês
   (set/2016) para um patamar estável de ~6.500–7.500 pedidos/mês a partir do fim de
   2017. Não é hipercrescimento contínuo — é crescimento forte seguido de platô.

2. **Crescimento puxado por volume, não por ticket médio.** Como o ticket médio
   pouco variou, o aumento de receita vem principalmente de mais pedidos/mais
   clientes, não de vender mais caro por pedido. Sinal de motor de aquisição, não de
   monetização por cliente.

3. **Risco de concentração geográfica.** SP responde por receita quase o dobro do
   segundo estado colocado (RJ). Dependência regional relevante para avaliação de
   risco por parte de investidores.

4. **Receita diversificada por categoria e produto.** Nenhuma categoria domina
   isoladamente (top 15 categorias distribuídas de forma relativamente equilibrada);
   nenhum produto ou seller individual concentra receita desproporcional — modelo de
   marketplace com cauda longa, sem dependência de "produto estrela".

## Decisões de dados aplicadas
- Excluídos da análise de receita os 775 pedidos sem item associado em
  `order_items` (majoritariamente `unavailable`/`canceled`) — sem `price`, não
  representam receita.
- **Correção (2026-08-23):** o filtro anterior só removia pedidos sem `price`, o
  que deixava passar pedidos `canceled`/`unavailable` que *tinham* item associado
  (existem 619 `canceled` e 609 `unavailable` no total, mas só 775 pedidos sem
  item no total — logo várias centenas desses pedidos cancelados/indisponíveis
  ainda somavam receita indevidamente). `02_receita.ipynb` agora filtra
  explicitamente `~order_status.isin(["canceled", "unavailable"])` além do
  `price.notnull()`.
- Ticket médio e contagem de pedidos calculados no nível de **pedido**
  (`order_id` único), não no nível de item, para evitar inflar os números por
  pedidos com múltiplos itens.

## Próximos passos
- Confrontar esses achados com a Trilha 2 (Logística e SLA) — testar se a
  concentração em SP também aparece nos tempos de entrega.
