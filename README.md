# Tech Challenge — Fase 1 | Case E-commerce Olist

Relatório executivo para investidores e acionistas do setor de e-commerce, baseado no
Brazilian E-Commerce Public Dataset by Olist (~100 mil pedidos, 2016–2018).

## Objetivo

Transformar dados transacionais em uma narrativa clara sobre desempenho comercial, eficiência logística e/ou satisfação do cliente, culminando em recomendações acionáveis e previsões fundamentadas.

## Trilhas analíticas escolhidas

1. Crescimento e Receita (02_receita.ipynb) 
2. Logística e SLA (03_logistica_sla.ipynb) 
3. Comportamento e Pagamentos (04_comportamento_pagamentos.ipynb) 
4. Satisfação do Cliente (05_satisfacao_cliente.ipynb) 
5. Oportunidades e Recomendação (06_oportunidades.ipynb) 

## Estrutura do repositório

```
tech-challenge-olist/
├── data/
│   ├── raw/            # dados originais do Kaggle (não versionados)
│   └── processed/      # dados limpos/tratados (não versionados)
├── notebooks/          # exploração e análise (Jupyter)
├── reports/            # relatório executivo final
├── .gitignore
└── README.md
```

## Como reproduzir

1. Baixe o dataset em: https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce
2. Coloque os CSVs em `data/raw/`.
3. Crie o ambiente virtual e instale as dependências:
   ```bash
   python -m venv .venv
   source .venv/bin/activate  # Windows: .venv\Scripts\activate
   pip install -r requirements.txt
   ```
4. Rode os notebooks em `notebooks/` na ordem numerada

## Dicionário de dados (visão executiva)

| Tabela | Principais campos |
|---|---|
| customers | customer_id, customer_unique_id, zip_code_prefix, cidade, estado |
| orders | order_id, customer_id, status, timestamps de compra/aprovação/entrega |
| order_items | order_id, item_id, product_id, seller_id, shipping_limit_date, price, freight_value |
| payments | order_id, payment_type, installments, payment_value |
| order_reviews | order_id, review_score, timestamps, review_comment_title/text |
| products | product_id, category_name, pesos/medidas, descrição |
| sellers | seller_id, zip_code_prefix, cidade, estado |
| geolocation | zip_code_prefix, latitude, longitude, cidade, estado |
| category_translation | tradução de nomes de categorias para inglês |

## Decisões de limpeza de dados

775 pedidos sem item associado em order_items (603 unavailable, 164 canceled, 5 created, 2 invoiced, 1 shipped) — mantidos no df via left join com colunas de item nulas; excluídos de análises de receita/produto, considerados em análises de cancelamento/funil.

## Time

<!-- Nomes dos integrantes do grupo -->

## Entregáveis

- Repositório GitHub (este repo)
- Apresentação executiva (link)
- Vídeo executivo (até 5 min, link)
