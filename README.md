# Olist E-Commerce SQL Analysis

End-to-end SQL business analysis on the public Brazilian E-Commerce dataset (Olist) examining customer retention, delivery SLA impact on reviews, and category freight economics across ~99.4K orders.

**Tools:** SQL (SQLite — CTEs, `LAG()` Window Functions, Joins, Conditional Aggregations), Python (`pandas`, `sqlite3`)

## Key Findings
- **Repeat Purchase Rate:** Only **3.0%** (2,801 / 93,358 unique customers) placed more than one delivered order—indicating a heavy reliance on one-time acquisition.
- **Late Delivery Penalty:** **8.0%** of delivered orders (7,661 / 95,824) arrived late, averaging **2.57 stars** vs. **4.29 stars** for on-time orders (**-1.72 star drop**).
- **Category & Freight Economics:** `health_beauty` led revenue (R$1.23M, 12.7% freight share) while `watches_gifts` had the lowest freight drag (7.8%). Bulky categories like `furniture_decor` (19.1%) and `housewares` (18.8%) suffered the highest shipping cost share.
- **Growth Trajectory:** Scaled from 750 delivered orders (R$127.5K GMV) in Jan 2017 to 4,478 orders (R$751.1K GMV) in Oct 2017.

## Business Recommendations
1. **Retention:** Launch post-delivery repeat-purchase incentives targeting first-time buyers in top categories (`health_beauty`, `bed_bath_table`).
2. **SLA Protection:** Audit late-delivery bottlenecks causing the 1.72-star drop and proactively notify customers before estimated delivery dates slip.
3. **Freight Optimization:** Test regional fulfillment or bundled shipping tiers for high-freight categories (`furniture_decor`, `housewares`).

## Files
- `olist_ecommerce_sql_analysis.ipynb` — Full SQLite pipeline, queries, and executed outputs.
