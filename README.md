# Olist E-Commerce SQL Business Analysis

End-to-end SQL business analysis of the Brazilian Olist E-Commerce dataset (~99.4K orders across 6 relational tables) focused on revenue growth, customer retention, delivery SLA impact on reviews, and category freight economics.

**Tools & Stack:** SQL (SQLite), CTEs, Window Functions (`LAG()`), Python (`pandas`, `sqlite3`)

---

## Business Problem
Analyze order, customer, product, and review data to uncover key growth drivers, retention bottlenecks, logistics pain points, and margin-eroding freight costs.

---

## Key Findings

### 1. Monthly GMV Growth (`LAG()` Window Function)
- Tracked monthly Gross Merchandise Value (GMV) scaling from **R$127.5K in Jan 2017** to **R$751.1K in Oct 2017**.

### 2. Customer Retention
- **Repeat Purchase Rate:** **3.0%** (**2,801 / 93,358** unique customers placed more than one order), highlighting a major opportunity for post-purchase retention campaigns.

### 3. Delivery SLA Impact on Customer Reviews (`DATE()` Comparison)
- Compared `DATE(order_delivered_customer_date)` vs. `DATE(order_estimated_delivery_date)` across **95,824** delivered orders with reviews to avoid same-day timestamp false positives:
  - **On Time:** **89,443** orders (**93.3%**) | Avg Review Score: **4.29**
  - **Late:** **6,381** orders (**6.7%**) | Avg Review Score: **2.27**
  - **Impact:** Late deliveries suffer a **2.02-star drop** in customer review score.

### 4. Category Freight Economics
- Quantified freight-to-price ratio across the top 10 categories:
  - **Highest Freight Drag:** Furniture & Decor (**19.1%**)
  - **Lowest Freight Drag:** Watches & Gifts (**7.8%**)

---

## Recommendations
- **Retention:** Launch targeted post-purchase nudges and loyalty incentives to lift the 3.0% repeat purchase rate.
- **Logistics:** Prioritize SLA monitoring and carrier reallocation on lanes driving the 6.7% late-delivery rate to protect customer ratings.
- **Freight Margin:** Explore regional fulfillment or bundled shipping thresholds for high-freight categories like Furniture & Decor.

---

## Files Included
- `olist_ecommerce_sql_analysis.ipynb` — Complete executable notebook (SQLite database loading cell at the top, followed by modular CTE and window-function queries)
