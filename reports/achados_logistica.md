# Trilha 2 — Logística e SLA

## Base de análise
Pedidos entregues (`entrega_completa == True`): **96.476** de 98.353 no período maduro
(demais estão em andamento, cancelados ou indisponíveis — não entram na análise de
lead time/SLA por definição).

Para as métricas de lead time por etapa e o desempenho por região, foram excluídos
1.373 pedidos com tempo negativo entre etapas (inconsistência de registro — ver
"Decisões de dados" abaixo), restando **95.088 pedidos válidos**.

## Métricas-chave

- **% de pedidos atrasados** (entrega após `order_estimated_delivery_date`): **6,77%**
- **Lead time total médio** (compra → entrega): **12,15 dias** (mediana 10 dias)
- **Nota média — pedidos no prazo**: **4,29**
- **Nota média — pedidos atrasados**: **2,27**
- **Correlação atraso × nota da review**: **-0,27** (negativa moderada)

## Desempenho logístico por estado (top e bottom 3)

| Estado | Lead time médio (dias) | % atraso | Nota média |
|---|---|---|---|
| SP (melhor) | 8,34 | 4,5% | 4,24 |
| PR | 11,60 | 4,1% | 4,24 |
| MG | 11,61 | 4,6% | 4,19 |
| ... | | | |
| AL | 23,88 | 21,1% | 3,87 |
| AP | 26,73 | 3,0% | 4,24 |
| RR (pior) | 29,45 | 12,5% | 3,88 |

## Achados

1. **Atraso é o driver de satisfação mais forte identificado até agora.** Apenas
   6,77% dos pedidos atrasam, mas a queda de nota é enorme (4,29 → 2,27, quase 2
   pontos em escala de 5). Como é um problema concentrado (poucos pedidos), resolver
   atrasos pontuais tem potencial de ganho de satisfação desproporcional ao esforço.

2. **Desempenho logístico explica parte da concentração de receita em SP** (achado
   da Trilha 1). SP tem o melhor lead time médio (8,3 dias); o pior estado (RR) leva
   quase 3,5x mais tempo (29,5 dias). Hipótese de negócio: investir em logística nos
   estados remotos pode desbloquear crescimento de receita ali, não apenas melhorar
   satisfação — não é só população/mercado que concentra receita em SP, é também
   experiência de entrega superior.

3. **% de atraso não segue perfeitamente o lead time.** AL tem lead time relativamente
   moderado (23,9 dias) mas o maior % de atraso da lista (21%), pior que RR (12,5%
   de atraso apesar do lead time mais alto). Isso sugere que a expectativa de prazo
   dada ao cliente (`order_estimated_delivery_date`) pode estar mal calibrada por
   estado — vale investigar se o SLA prometido é realista para cada região, não só
   o tempo de entrega em si.

4. **Etapa de aprovação é a mais variável.** `lt_aprovacao` tem desvio padrão alto
   (~19h) e máximo de 741h (~30 dias) — sugere gargalo operacional pontual
   (possivelmente relacionado a análise de pagamento/fraude) que vale investigação
   mais profunda fora do escopo deste relatório.

## Decisões de dados aplicadas

- 1.350 pedidos (~1,4%) com `lt_postagem` negativo e 23 com `lt_entrega` negativo —
  fisicamente impossível (datas fora de ordem), tratado como inconsistência de
  registro na fonte. Excluídos das métricas de lead time por etapa e do desempenho
  por região; mantidos no restante da análise (% atraso geral, atraso × nota), que
  usam colunas não afetadas por essa inconsistência.
- Métricas de lead time e atraso calculadas apenas sobre pedidos com
  `entrega_completa == True`, já que pedidos sem entrega não têm como ser medidos.
- **Verificação (2026-08-23):** ao corrigir a Trilha 1 (Receita) para excluir
  pedidos `canceled`/`unavailable`, esta trilha foi conferida e **não precisou de
  ajuste** — `entrega_completa == True` já exige `order_delivered_customer_date`
  preenchido, o que por construção exclui pedidos `canceled`/`unavailable` (ver base
  de análise acima). Nenhum número desta trilha muda.

## Próximos passos
- Cruzar achado de atraso × nota com a Trilha 4 (Satisfação do Cliente) para
  aprofundar drivers de churn.
- Investigar SLA prometido vs realizado por estado (achado 3) com mais profundidade,
  se houver tempo no escopo do projeto.
