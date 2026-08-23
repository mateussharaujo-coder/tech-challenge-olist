# Trilha 4 — Satisfação do Cliente

## Base de análise
98.673 pedidos com review associada (de 99.441 pedidos totais no período completo).

## Métricas-chave

- **Distribuição de notas**: 57,8% nota 5, 19,3% nota 4, 8,2% nota 3, 3,2% nota 2,
  11,5% nota 1 — distribuição polarizada em formato "J", típica de review.
  **14,7% de detratores** (notas 1-2).
- **Driver dominante: tempo total de entrega.** Correlação `lt_total` × `review_score`
  = **-0,33** — a mais forte encontrada em todo o projeto, mais forte até que o
  atraso binário (Trilha 2, -0,27). Quanto mais a entrega demora, pior a nota, de
  forma gradual (não é só "atrasou ou não").
- **Preço não é driver relevante**: nota praticamente idêntica entre faixas de
  preço (4,08–4,11).
- **Categoria tem efeito pequeno**: de 3,98 (cama_mesa_banho, pior) a 4,19
  (brinquedos, melhor) entre as 10 categorias com mais volume.
- **Risco de churn**: 13.595 pedidos (**13,78% do total**) são de clientes na
  primeira compra com nota baixa (≤2) — provável perda definitiva desses clientes.
  ⚠️ *Pendente de recálculo (correção de 2026-08-23)* — ver "Decisões de dados aplicadas".

## Achados

1. **Velocidade de entrega é o driver de satisfação mais forte do negócio**,
   superando preço e categoria com folga. Isso reforça e aprofunda o achado da
   Trilha 2: não basta cumprir o prazo prometido — reduzir o tempo absoluto de
   entrega melhora a nota de forma contínua.

2. **Reviews negativas confirmam qualitativamente o padrão quantitativo.** As
   palavras mais frequentes em comentários de nota baixa são todas relacionadas a
   entrega ("recebi", "entrega", "entregue", "chegou", "prazo") — o cliente
   reclama espontaneamente de logística, não de preço ou qualidade do produto.

3. **Achado de seller/parceiro específico com taxa de reclamação elevada.**
   Menções a um parceiro identificado nos comentários como "lannister" aparecem em
   1.204 reviews, das quais 41,8% são notas 1-2 — quase 3x a taxa de insatisfação
   geral da base (14,7%). Os textos citam produto divergente do anunciado,
   embalagem inadequada, item vendido sem estoque real e falta de comunicação.
   Recomendação: auditar sellers de alto volume com taxa de insatisfação acima da
   média, não tratar reclamação apenas como problema difuso de logística geral.

4. **Risco de churn concentrado e quantificável.** 13,78% dos pedidos são de
   clientes que teriam uma primeira impressão ruim o suficiente (nota ≤2) para
   provavelmente nunca recomprar — e como a taxa geral de recompra já é de só
   3,12% (Trilha 3), esses ~13.600 pedidos representam receita futura
   perdida de forma quase certa.

## Decisões de dados aplicadas

- **Correção (2026-08-23):** esta trilha mantém deliberadamente pedidos
  `canceled`/`unavailable` na análise de reviews — uma review de um pedido cancelado
  ainda é sinal real de (in)satisfação, diferente da Trilha 1 (Receita), onde esses
  pedidos são excluídos por não representarem receita. A única mudança aplicada foi na
  definição de `frequencia` usada no cálculo de risco de churn, agora calculada só
  sobre pedidos válidos (exclui `canceled`/`unavailable`), para usar a mesma definição
  de "recompra" da Trilha 3 — por isso o número de 13.595 pedidos em risco está
  pendente de recálculo.
- Text mining limitado a contagem de frequência de palavras (sem stopwords comuns),
  aplicado apenas a reviews com nota ≤2 e comentário preenchido — abordagem
  simplificada, suficiente para identificar temas recorrentes sem exigir NLP
  avançado, dentro do escopo do projeto.
- "Lannister" tratado como possível nome de parceiro/seller real dentro do
  marketplace, não como erro de dado — confirmado por conteúdo semântico coerente
  nos comentários (menções a "site", "compra", "loja parceira").

## Próximos passos
- Consolidar achados das 4 trilhas na Trilha 5 (Oportunidades e Recomendação),
  priorizando: (1) redução de tempo de entrega, (2) auditoria de sellers com alta
  taxa de reclamação, (3) estratégia de retenção/recompra.
