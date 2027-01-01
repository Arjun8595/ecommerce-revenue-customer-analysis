# E-commerce Revenue Dashboard (Power BI)

An interactive Power BI report analysing e-commerce sales, delivery, reviews, payments and sellers. Data is read from a PostgreSQL database (`olist_db`, table `public.bi_fact_sales`).

## Screenshots

### Executive overview

![Executive overview](<Ecommerce%20Revenue%20Dashboard/Screenshots/Overview%20(Executive%20dashboard).png>)

### Sales dashboard

![Sales dashboard](<Ecommerce%20Revenue%20Dashboard/Screenshots/Sales%20Dashboard.png>)

### Sales trend

![Sales trend](<Ecommerce%20Revenue%20Dashboard/Screenshots/Sales%20Trend%20Dashboard.png>)

### Category performance

![Category performance](<Ecommerce%20Revenue%20Dashboard/Screenshots/Category%20Production%20Dashboard.png>)

### Customer geography

![Customer geography](<Ecommerce%20Revenue%20Dashboard/Screenshots/Customer%20Geo%20Dashboard.png>)

### Delivery and logistics

![Delivery and logistics](<Ecommerce%20Revenue%20Dashboard/Screenshots/Delivery%20&%20Logistic%20Dashboard.png>)

### Reviews

![Reviews](<Ecommerce%20Revenue%20Dashboard/Screenshots/Reviews%20Dashboard.png>)

### Payments

![Payments](<Ecommerce%20Revenue%20Dashboard/Screenshots/Payments%20Dashboard.png>)

### Drill-through

![Drill-through](<Ecommerce%20Revenue%20Dashboard/Screenshots/DrillThrough%20Dashboard.png>)

## Report pages

| Page | What it shows |
|---|---|
| Overview | Revenue, orders, customers, AOV, YoY %, on-time %, average rating, revenue trend, top categories |
| Sales Trend | Rolling 30-day revenue, YTD, comparison with last year, category by year |
| Category Performance | AOV vs orders, revenue share, top categories by revenue and rating |
| Customer Geo | Top states and cities by revenue, state by category |
| Delivery & Logistics | Late orders, late % by state, delivery days by category |
| Reviews | Rating distribution, positive and negative %, rating for late vs on-time orders |
| Payments | Payment type share, installments, payment value trend |
| Sellers | Seller count, revenue per seller, top sellers |
| Drill-through | Category-level detail view |

## Data model

- `bi_fact_sales`: one fact table with order, item, customer, seller, delivery, review and payment fields
- `DimDate`: DAX calendar table, related on `purchase_date`

## Key measures (DAX)

- **Revenue** = sum of item price (excludes freight); **GMV** = Revenue + Freight
- **AOV** = Revenue / distinct orders
- **Revenue YTD, Revenue LY, YoY %, Rolling 30D Revenue**
- **On-time %, Late %, Avg Delivery Days**
- **Positive Reviews %** (score 4 or 5), **Negative Reviews %** (score 1 or 2)

## Tools

Power BI Desktop, DAX, Power Query, PostgreSQL

## How to run

1. Load the data into PostgreSQL as database `olist_db` and create the `public.bi_fact_sales` table or view.
2. Open `Ecommerce Revenue Dashboard/Ecommerce revenue.pbix` in Power BI Desktop.
3. The connection points to `localhost:5433`. Change it under **Transform data → Data source settings** if yours differs.
4. Click **Refresh**. The `.pbix` in this repository does not include the fact table rows.

## Author

Arjun: [GitHub](https://github.com/Arjun8595) · [LinkedIn](https://linkedin.com/in/arjun9755)
