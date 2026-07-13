# E-Commerce Sales & Customer Analysis

Exploratory data analysis and RFM customer segmentation on multi-category e-commerce transaction data, with a focus on translating findings into business recommendations.

## Overview

This project analyzes 27,000+ transaction records from a multi-category online retailer (Home & Storage, Car Care, Wellness, Kitchen, Personal Care) spanning Jan 2025 – Jun 2026. The goal was to go beyond plotting charts and answer questions a business would actually ask: which customers are most valuable, when should inventory be stocked up, and which categories have quality issues.

**Tools:** Python, Pandas, NumPy, Matplotlib, Seaborn

## What's inside

- **Data cleaning** — handling missing customer IDs, cancelled orders, invalid prices/quantities, and duplicate rows
- **Sales trend analysis** — monthly revenue and seasonality
- **Category & product performance** — revenue breakdown by category and top-selling products
- **Geographic analysis** — revenue by city
- **Cancellation rate analysis** — return/cancellation rate by product category
- **RFM customer segmentation** — Recency, Frequency, Monetary scoring to segment customers into Champions, Loyal Customers, Potential Loyalists, At Risk, and Lost/Dormant
- **Business recommendations** — actionable next steps derived from the analysis

## Key Insights

1. **Seasonality drives a ~50% revenue swing**, peaking in Oct–Nov (festive season) with a secondary rise in January.
2. **Wellness and Car Care lead on revenue**, not just unit volume — suggesting higher price realization and basket size.
3. **Cancellation rates vary meaningfully by category**, pointing to listing quality issues in specific categories.
4. **A small "Champions" segment drives disproportionate revenue** — a strong case for a loyalty program.
5. **"At Risk" and "Lost/Dormant" segments** represent a lower-cost re-engagement opportunity vs. new customer acquisition.

## Charts

### Monthly Revenue Trend
![Monthly Revenue](monthly_revenue.png)

### Revenue by Category
![Category Revenue](category_revenue.png)

### Top 10 Products by Revenue
![Top Products](top_products.png)

### Revenue by City
![City Revenue](city_revenue.png)

### Cancellation Rate by Category
![Cancellation Rate](cancel_rate.png)

### Customer Count by RFM Segment
![RFM Segments](rfm_segments.png)

### Revenue by RFM Segment
![RFM Revenue](rfm_revenue.png)

## How to run

```bash
git clone <your-repo-url>
cd <repo-name>
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook ecommerce_analysis.ipynb
```

## Files

| File | Description |
|---|---|
| `ecommerce_analysis.ipynb` | Full analysis notebook |
| `ecommerce_data.csv` | Transaction-level dataset |
| `*.png` | Exported chart images |

## Next steps

- Build a cohort retention curve to measure how quickly customers churn after their first order
- A/B test win-back campaigns on the "At Risk" segment
- Layer in marketing spend data to calculate category-level ROAS
