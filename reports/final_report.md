# Online Retail Customer Analysis – Final Report

**Author:** Khoro Avhavhoni Tshivhula  
**Date:** 2026-06-16  
**Dataset:** Online Retail II (UCI)

---

## Executive Summary

This analysis of 4,338 customers and 397,884 transactions revealed critical insights about customer behavior, product performance, and retention patterns.

| Metric | Value |
| :--- | :---: |
| Total Revenue | £8,911,408 |
| Total Customers | 4,338 |
| Average Order Value | ~£350 |
| Revenue per Customer | £2,054 |
| VIP Customers | 22.2% |
| Month 1 Retention | 20.6% |

---

## Success Criteria Achieved

| Criterion | Status | Evidence |
| :--- | :---: | :--- |
| Identify actionable customer segments with concrete behavioural profiles | ✅ | Stage 6 – 5 segments: VIP, Loyal, At-Risk, Regular, New |
| Surface seasonal revenue patterns with month-level granularity | ✅ | Bonus Stage – Monthly trends, peak in Nov/Dec |
| Provide prioritised, data-backed recommendations for the marketing team | ✅ | Priority Action Matrix below |

---

## Priority Action Matrix

| Priority | Action | Stage Evidence | Owner |
| :--- | :--- | :--- | :--- |
| Immediate | Contact top 10 high-risk VIPs personally | Stage 6 – VIP segment | CRM / Account Mgmt |
| Immediate | Launch VIP loyalty programme | Stage 6 – VIP segment | Marketing |
| This month | Pre-position Sep inventory & campaigns | Bonus – Monthly trends | Ops + Marketing |
| This quarter | Build 30-day onboarding email series | Stage 7 – 20.6% retention | CRM |
| This quarter | Upsell "Loyal" segment to VIP tier | Stage 6 – Loyal segment | Marketing |
| This quarter | Replicate best-performing acquisition cohort | Stage 7 – Heatmap | Acquisition |
| Next quarter | Bundle/minimum-spend promotions in Nov | Bonus – AOV skew | E-commerce |
| Next quarter | International test (NL, DE) | Stage 4 – Geographic | Marketing |

---

## Key Insights

| Insight | Finding |
| :--- | :--- |
| **Geographic Concentration** | UK = 82% of revenue. Top 10 countries = 96.9%. |
| **Product Portfolio** | Long-tail – no single hero SKU. Top 10 products = ~15% of revenue. |
| **Customer Segmentation** | 22.2% VIPs, 44.5% Regular. VIPs spend £6,039 avg. |
| **Customer Churn** | 80% of new customers never return after first purchase. |
| **Seasonality** | Month 11 shows 31% retention (holiday effect). |

---

## What We Learned

| Question | Answer |
| :--- | :--- |
| Who are our high-value customers? | VIPs (22.2%) with £6,039 avg spend, 11.1 orders, 12.9 day recency. |
| What products drive revenue? | PAPER CRAFT, LITTLE BIRDIE #1 (£168,470) – long-tail portfolio. |
| How do patterns vary by country? | UK 82% – Netherlands, Ireland, Germany, France top EU markets. |
| How do patterns vary over time? | 80% churn after first purchase. 31% retention at Month 11. |
| How to segment for marketing? | 5 segments – VIP, Loyal, At-Risk, Regular, New. |

---

## Charts Generated

All 11 charts are saved in the `charts/` folder.

| # | Chart | Description |
| :---: | :--- | :--- |
| 1 | 1_revenue_by_country.png | Top 10 Countries by Revenue |
| 2 | 2_top_products_revenue.png | Top 10 Products by Revenue |
| 3 | 3_top_products_quantity.png | Top 10 Products by Quantity |
| 4 | 4_pareto_curve.png | Pareto Curve (Product Concentration) |
| 5 | 5_customer_value_distribution.png | Customer Value Distribution |
| 6 | 6_segment_distribution.png | Customer Segments by Count |
| 7 | 7_segment_metrics.png | Segment Monetary & Recency |
| 8 | 8_retention_heatmap.png | Cohort Retention Heatmap |
| 9 | 9_aov_distribution.png | Average Order Value Distribution |
| 10 | 10_top10_concentration.png | Top 10 Customers Revenue Share |
| 11 | 11_monthly_trends.png | Monthly Revenue, Orders & AOV |