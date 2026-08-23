# Trilha 5 — Oportunidades e Recomendação

Esta trilha sintetiza os achados das Trilhas 1-4 em oportunidades quantificadas e
recomendações acionáveis para investidores.

## Métricas-chave
> ⚠️ **Pendente de recálculo** (correção de 2026-08-23): as três métricas abaixo
> dependem de números das Trilhas 1, 3 e 4 recalculados após a correção do filtro
> `canceled`/`unavailable` — ver "Limitações desta estimativa".

- **Frete em estados remotos custa 50-61% do valor do produto** (RR, RO, MA, AC,
  PI, RN, AM, PB, TO, AL) — mesmos estados identificados na Trilha 2 com pior
  desempenho logístico.
- **Sellers com nota baixa têm lead time 2-3x maior** que sellers top (13-27 dias
  vs. 4-15 dias) — a correlação entrega × satisfação se confirma no nível
  individual de seller, não só agregado (métrica não afetada pela correção de
  canceled/unavailable).
- **Impacto financeiro estimado do churn de primeira compra**: ~13.595 clientes
  com alta probabilidade de nunca recomprar (nota ≤2 na primeira compra),
  representando aproximadamente **R$ 2.264.824,93** em receita futura
  potencialmente perdida (13.595 × ticket médio de R$ 166,59 por cliente).

## Oportunidades identificadas

### 1. Otimização de frete em rotas críticas
Nos 10 estados com pior razão frete/preço, o frete corresponde a mais da metade do
valor do produto — uma barreira de conversão relevante, além de contribuir para o
lead time mais alto observado nesses estados (Trilha 2). Renegociar contratos
logísticos ou abrir centros de distribuição regionais nessas praças tem potencial
de destravar receita e reduzir insatisfação simultaneamente.

### 2. Priorização e auditoria de sellers
Sellers com volume relevante (30+ pedidos) e nota consistentemente baixa (2,3-3,2)
têm lead time 2-3x maior que os sellers top. Recomenda-se: (a) usar tempo de
entrega como critério de monitoramento contínuo de sellers, não apenas nota; (b)
investigar sellers específicos com padrão de reclamação recorrente identificado em
texto (ex.: achado do "seller lannister" na Trilha 4, com 41,8% de notas baixas).

### 3. Estratégia de retenção como prioridade de investimento
Com taxa de recompra de apenas 3,12% (Trilha 3) e ~R$ 2,26 milhões em receita
potencialmente perdida só pela parcela de clientes insatisfeitos na primeira
compra (Trilha 4), a maior alavanca de crescimento sustentável não é aquisição
adicional — é reduzir a taxa de churn na primeira experiência. Reduzir o tempo de
entrega (driver nº1 de satisfação, Trilha 4) é a intervenção com maior potencial
de impacto duplo: mais satisfação + mais recompra.

## Recomendações consolidadas para investidores (ordem de prioridade)

1. **Investir em logística nos estados remotos** (redução de lead time e de custo
   de frete) — ataca simultaneamente receita (Trilha 1), satisfação (Trilha 2 e 4)
   e concentração geográfica de risco.
2. **Implementar monitoramento ativo de sellers** por tempo de entrega e nota,
   com plano de ação para os de baixo desempenho e volume relevante.
3. **Priorizar retenção sobre aquisição** — o modelo atual depende quase
   inteiramente de clientes novos (96,9% de compra única); qualquer iniciativa de
   fidelização (pós-venda, cupom de segunda compra, comunicação proativa em
   pedidos atrasados) tem alavancagem alta dado o baixíssimo ponto de partida.
4. **Investigar sellers com reclamação desproporcional** identificados via texto
   de reviews, antes de expandir parcerias com eles.

## Limitações desta estimativa
O impacto financeiro do churn é uma aproximação simples (clientes em risco ×
ticket médio geral), não um modelo preditivo de LTV. Serve como ordem de grandeza
para priorização, não como número definitivo de ROI.

**Correção (2026-08-23):** `pedidos_validos` (razão frete/preço) e o `ticket_medio_cliente`
usado nesta estimativa agora excluem pedidos `canceled`/`unavailable`, mesmo critério
aplicado na Trilha 1 (Receita) e na Trilha 3 (Comportamento e Pagamentos). O número de
13.595 clientes em risco vem da Trilha 4, também pendente de recálculo. Reexecutar
`04_comportamento_pagamentos.ipynb` → `05_satisfacao_cliente.ipynb` →
`06_oportunidades.ipynb` nessa ordem antes de atualizar os números desta trilha.
