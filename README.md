# Supermarket-Decision-Support-System
interactive Decision Support System on Oracle Analytics Cloud across 8 integrated tables (Supplier, Employee, Customer, Product, Inventory, Promotion, Sales, SaleDetails) to support strategic and operational decisions.
# Supermarket Decision Support System (SDSS)

A retail Decision Support System developed for **INFS4441 (Decision Support Systems)** at Sultan Qaboos University to help supermarket decision-makers shift from reactive stockout handling and gut-feel decisions to data-driven analysis across sales, inventory, pricing, promotions, and regional performance.

## Overview
- **Problem Addressed:** Supermarkets generate high-volume transaction and stock data that often goes underutilized ("data rich, information poor"), leading to stockouts, overstocking, missed promotions, and suboptimal pricing.
- **Role:** Group Leader (4-member team), leading group coordination and focusing on strategic/executive performance, category sales evaluation, efficiency gap monitoring, and high-level customer behavior insights.
- **Platform & Tools:** Oracle Analytics Cloud (OAC) / Oracle Cloud Infrastructure, relational data modeling (ERD / Oracle join diagram), and Excel datasets.

## Data Model & Entities
The system integrates **8 related tables** covering supermarket operations:
- **Core & Transactional:** `Product`, `Sales`, `SaleDetails`, `Inventory`, `Promotion`
- **Stakeholders & Operations:** `Supplier`, `Customer`, `Employee`

## Dashboards & Workbooks Built
1. **CEO Workbook (Strategic Level):** Tracks category sales breakdown, daily sales trends, customer revenue contribution, low-stock warnings, sales volume by category, supplier revenue, average customer spend, discount impact, and regional revenue across Oman.
2. **Sales & Marketing Manager Workbook:** Focuses on product and category sales performance, customer purchasing and revenue patterns, pricing distribution, and revenue/quantity trends over time.
3. **Inventory Manager Workbook:** Covers inventory monitoring (total stock, product count, lowest stock), low-stock alerts and reorder tracking, inventory velocity (fast-moving vs. slow-moving items) and safety stock analysis, and category-filtered reorder/procurement planning with supplier details.
4. **Store Manager Workbook:** Supports day-to-day store operations with category revenue share, a product placement priority matrix (units sold vs. revenue), top products by units sold/revenue/transaction count, daily revenue trends, stock status (`SUFFICIENT` vs. `CRITICAL`), and recommended order quantities.

## Repository Contents
- `Dss project.pdf` — Full project deliverable covering problem diagnosis, DSS objectives, system/interface analysis, data model, dashboards, benefits, recommendations, and team task allocation.
- *(Add your cropped dashboard/diagram screenshots here if uploaded.)*

## Key Recommendations Highlighted
- Automate real-time stock updates and alerts for critical stock levels and unusual sales activity.
- Incorporate seasonal demand patterns and customer loyalty programs into forecasting and targeted promotions.
- Expand interactive drill-downs, predictive capabilities, and data security controls.
```[cite: 1, 2, 3, 4, 5, 6, 7, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21]

---
