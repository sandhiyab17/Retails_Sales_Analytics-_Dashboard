Retail Sales Analytics Dashboard

OVERVIEW

An end-to-end sales analytics project built on the Olist Brazilian E-Commerce public dataset (100k+ real orders, 2016–2018). This project demonstrates SQL querying, data modeling, and dashboard design to turn raw transactional data into business recommendations.

OBJECTIVES

Analyze sales performance across product categories and geography to identify revenue drivers, gaps, and growth opportunities.

Tools Used
SQL — data querying and analysis
Google Looker Studio — dashboard and visualization
Google Sheets / Python — data preparation
Dataset

Source: Olist Brazilian E-Commerce Public Dataset (Kaggle)

olist_customers_dataset.csv — customer records (city, state)
olist_orders_dataset.csv — order-level transactions and timestamps
olist_order_items_dataset.csv — line-item level order details (price, product)
olist_products_dataset.csv — product catalog
product_category_name_translation.csv — translates category names to English
SQL Techniques Used
Multi-table joins (orders, customers, products, order_items, category translation)
Window functions for ranking and trend analysis
Aggregations with GROUP BY for category and state-level performance

See analysis_queries.sql for the full query set with comments.

Dashboard

The dashboard includes:

Revenue by product category

Revenue by customer state

Key Findings

Revenue is heavily concentrated among a long tail of smaller product categories rather than any single dominant one — when grouped, these smaller categories collectively outsell every individually named category, while the auto category generates the least revenue of any single category. São Paulo (SP) is by a clear margin the highest-revenue state, consistent with it being Brazil's largest metro and economic hub, while Goiás (GO) generates the least.

Recommendations
Since São Paulo drives a disproportionate share of revenue, prioritize logistics, inventory, and marketing investment there, while testing targeted promotions in lower-performing states like Goiás to grow underpenetrated markets.
Since no single product category dominates, investigate which categories make up the long tail and whether any are worth breaking out and investing in individually.
Given auto has the lowest revenue of any named category, evaluate whether this is due to low demand, limited product selection, or pricing, and decide whether to expand or deprioritize it.
Files in This Repository
data/ — raw CSV files
analysis_queries.sql — SQL queries used for analysis
<img width="1527" height="707" alt="image" src="https://github.com/user-attachments/assets/2ce6c94a-0286-4e2f-83b1-632fe41d47ef" />
, <img width="1525" height="702" alt="image" src="https://github.com/user-attachments/assets/66d3e05e-41f4-4d18-ac8e-29f713b2508e" />
Author

Sandhiya Balamurugan
