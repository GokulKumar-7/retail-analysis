# Online Retail Analysis

A comprehensive exploratory data analysis of an online retail dataset to uncover sales trends, product performance, and customer behaviour — with actionable operational strategy recommendations using Python.

## Problem Statement
Online retail businesses face challenges in managing inventory, understanding customer behaviour, and identifying growth opportunities across regions. This project analyses transaction data from a UK-based online retail store to provide data-driven strategies that improve revenue, customer retention, and operational efficiency.

## Dataset
- **Source:** Kaggle — [Online Retail Dataset](https://www.kaggle.com/datasets/divanshu22/online-retail-dataset/data) (Panda-monium, 2024)
- **Scope:** Transactional data from an online retail store across multiple countries

## Key Analyses

### 1. Sales Trend Analysis
- Sales peaked in **November** (holiday season) with the sharpest rise from August onwards
- **United Kingdom** dominates total sales volume
- **Japan** identified as the highest growth market (most consistent monthly growth rate)
- Top selling products during peak season: gifts, decorations, and household items

### 2. Product Analysis
- **Top 3 best-selling products:** World War 2 Gliders, Jumbo Bag Red Retrospot, Assorted Colour Bird Ornament (53,119 units sold)
- High demand for decorative items, baking accessories, and party products
- Identified 10 lowest revenue-generating products with negative revenue due to returns and excessive discounts
- Recommended bundling, promotional campaigns, and product discontinuation strategies

### 3. RFM Analysis (Recency, Frequency, Monetary)
Customer segmentation using quantile-based scoring into 10 distinct segments:

| Segment | Description | Strategy |
|---|---|---|
| Loyal (33x) | Bought recently, most frequently | VIP services, personal assistant |
| High-Value (xx3) | Big spenders | Exclusive offers, retention focus |
| New (31x) | Recent first-time buyers | Accumulated points, welcome coupons |
| Losing (2xx) | Potential churn risk | Discounts + feedback questionnaires |
| Lost (1xx) | Churned customers | Email/SMS reactivation campaigns |
| Low-Frequency (x1x) | Infrequent buyers | Time-limited coupons |

## Key Findings
- UK leads in total sales volume; Japan has the highest average monthly growth rate
- Stationery and decorative products are top performers in Japan
- 17% of customers are Accidental/Low-Spending — targeted promotions can convert them
- 16.4% are Loyal/High-Value — priority segment for retention investment

## Project Structure
retail-analysis/
├── notebooks/
│   └── Code retail.ipynb
├── reports/
│   ├── Online retail analysis.pdf
│   └── Online retail analysis Further analysis.pdf
└── .gitignore
## Tech Stack
- **Language:** Python
- **Libraries:** pandas, numpy, matplotlib, seaborn
- **Environment:** Jupyter Notebook / Google Colab
- **Techniques:** EDA, RFM Analysis, Sales Trend Analysis, Geographic Analysis

## How to Run
1. Clone the repo
```bash
   git clone https://github.com/GokulKumar-7/retail-analysis.git
   cd retail-analysis
```
2. Install dependencies
```bash
   pip install pandas numpy matplotlib seaborn jupyter
```
3. Download the dataset from Kaggle and place it in the root folder
4. Open `notebooks/Code retail.ipynb` and run all cells

## Conclusion
The analysis reveals that seasonal demand, geographic expansion into Japan, and targeted RFM-based customer strategies are the three biggest levers for revenue growth. Implementing these data-driven operational strategies can significantly improve inventory management, customer engagement, and overall business performance.
