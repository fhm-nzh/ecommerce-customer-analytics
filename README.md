# E-Commerce Customer Analytics
### Brazilian E-Commerce (Olist) — Exploratory Data Analysis

![Python](https://img.shields.io/badge/Python-3.10-blue) ![Pandas](https://img.shields.io/badge/Pandas-2.0-lightblue) ![Matplotlib](https://img.shields.io/badge/Matplotlib-3.7-orange) ![Seaborn](https://img.shields.io/badge/Seaborn-0.12-green)

---

## Overview

End-to-end exploratory data analysis on 99K+ real Brazilian e-commerce transactions from Olist (2016–2018). The goal was to uncover revenue trends, customer behaviour patterns, delivery performance, and regional distribution to support data-driven business decisions.

---

## Dataset

**Source:** [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) — Kaggle

| File | Rows | Description |
|------|------|-------------|
| olist_orders_dataset.csv | 99,441 | Order status and timestamps |
| olist_order_items_dataset.csv | 112,650 | Items, prices, freight |
| olist_customers_dataset.csv | 99,441 | Customer location info |
| olist_products_dataset.csv | 32,951 | Product categories and dimensions |

---

## Analyses

### 1. Monthly Revenue & Order Trends
- Revenue grew **9x from Jan to Nov 2017**, peaking at R$987K during Black Friday
- Platform stabilized at ~6,500 orders/month through 2018
- Clear seasonality with November consistently outperforming surrounding months

![Monthly Revenue](charts/monthly_revenue.png)

---

### 2. Top Product Categories by Revenue
- **Beauty & Health** leads with R$1.23M — outperforming electronics
- Top 3 categories (Beauty, Watches, Home & Bath) each crossed the R$1M mark
- Long tail of 70+ categories with significantly lower contribution

![Top Categories](charts/top_categories.png)

---

### 3. Delivery Performance
- **92.6% on-time delivery rate** across 96K delivered orders
- Average delivery time: **12 days** — reflecting Brazil's large geographic footprint
- When late, average delay was **10 days**, suggesting systemic logistics issues rather than minor slippage

![Delivery Performance](charts/delivery_performance.png)

---

### 4. RFM Customer Segmentation
Segmented 93,358 unique customers using Recency, Frequency, and Monetary scoring:

| Segment | Customers | % | Avg Spend |
|---------|-----------|---|-----------|
| Champions | 15,064 | 16.1% | R$259 |
| Loyal Customers | 31,306 | 33.5% | R$167 |
| Potential Loyalists | 32,051 | 34.3% | R$105 |
| At Risk | 13,436 | 14.4% | R$51 |
| Lost | 1,501 | 1.6% | R$29 |

- Champions spend **9x more** than Lost customers
- 67% of customers fall in the Loyal or Potential Loyalist segments — strong retention opportunity
- Average order frequency of 1.03 indicates a one-time buyer problem worth addressing

![Customer Segments](charts/customer_segments.png)

---

### 5. Geographic Analysis
- **São Paulo (SP) alone drives 38% of total revenue** (R$5.1M)
- Revenue scales linearly with customer base size across all states — no region significantly over/underperforms
- Top 3 states (SP, RJ, MG) account for 65% of total platform revenue

![Geographic Analysis](charts/geographic_analysis.png)

---

### 6. Order Patterns by Time
- **Peak shopping hours: 10am–4pm** — customers predominantly shop during work hours
- Activity drops sharply after midnight, bottoming at 4–5am
- **Weekdays consistently outperform weekends**, with Saturday being the weakest day (~33% fewer orders than Monday)

![Order Patterns](charts/order_patterns.png)

---

## Key Takeaways

1. **Retention is the biggest gap** — average purchase frequency of 1.03 means almost every customer buys once and doesn't return
2. **Black Friday is critical** — November 2017 showed a 35% spike vs surrounding months, worth dedicated planning
3. **SP/RJ/MG concentration** creates geographic risk — growth opportunity in underrepresented southern and northeastern states
4. **Logistics reliability** is strong (92.6% on-time) but severe delays when they occur (avg 10 days late) need investigation

---

## Tools & Libraries

- **Python** — pandas, matplotlib, seaborn, scikit-learn
- **Environment** — Google Colab
- **Techniques** — EDA, RFM Analysis, K-means Clustering, Time Series Analysis

---

## Repository Structure

```
ecommerce-customer-analytics/
│
├── ecommerce_analysis.ipynb       # Main notebook
├── README.md
│
└── charts/
    ├── monthly_revenue.png
    ├── top_categories.png
    ├── delivery_performance.png
    ├── customer_segments.png
    ├── geographic_analysis.png
    └── order_patterns.png
```

---

## Author

**fhm-nzh** — [GitHub Profile](https://github.com/fhm-nzh)
