# Inventory & SQL Analysis

Análise de controle de estoque, giro de mercadorias, risco de ruptura e capital parado utilizando **SQL (SQLite)** integrado ao **Python (Pandas e Matplotlib)** no Google Colab.

## Estrutura do Projeto
* `data/products.csv`: cadastro de produtos com custo unitário, preço de venda e estoque mínimo.
* `data/inventory_movements.csv`: histórico de entradas e saídas de mercadorias.
* `notebooks/analise_estoque_sql.ipynb`: consultas SQL (`JOIN`, `GROUP BY`, `CASE WHEN`, funções de agregação e análise temporal) e gráficos de diagnóstico.

## Principais Resultados
* **Risco de Ruptura (7 itens críticos):** produtos de alta saída como **Smartwatch Fit Active** (saldo de 2 un. vs. mínimo de 8) e **Carregador Turbo USB-C** (saldo de 12 un. vs. mínimo de 30) caíram abaixo do estoque mínimo e exigem reposição imediata.
* **Capital Parado em Estoque:** itens como **Mochila Executiva** (19 un. paradas / R$ 1.292,00 em custo), **Luminária LED de Mesa** (25 un. / R$ 1.125,00) e **Kit Organizadores Viagem** (42 un. / R$ 798,00) concentram dinheiro imobilizado e baixo giro.
* **Desempenho por Categoria:** **Eletrônicos** lidera o faturamento e o lucro bruto, enquanto **Acessórios** e **Casa e Utilidades** mantêm boas margens percentuais unitárias.

## Recomendações de Negócio
* **Reposição urgente nos itens de alto giro:** priorizar o pedido de compra para **Smartwatch Fit Active**, **Carregador Turbo USB-C** e demais itens abaixo do estoque mínimo, evitando perda de vendas por falta de produto.
* **Revisar margem nos campeões de giro:** aproveitar o alto volume de vendas do **Carregador Turbo USB-C** e do **Smartwatch Fit Active** para negociar melhores preços de compra com fornecedores (ganho por volume) ou testar ajustes pontuais na precificação.
* **Queima de estoque em Casa e Utilidades:** utilizar a folga de margem da **Luminária LED de Mesa** e do **Kit Organizadores Viagem** (que possui grande volume parado) para criar promoções e kits, transformando estoque encalhado em caixa para financiar a reposição dos itens críticos.# inventory-sql-analysis
