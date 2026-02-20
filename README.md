# Task 6: Sales Trend Analysis Using SQL

## 📌 Objective
To analyze monthly revenue and order volume using SQL aggregation functions.

## 🛠 Tools Used
- MySQL (XAMPP)
- phpMyAdmin

## 📂 Dataset
Table: `online_sales`  
Columns:
- order_id  
- order_date  
- amount  
- product_id  

## 📊 Key Query

```sql
SELECT 
    EXTRACT(YEAR FROM order_date) AS year,
    EXTRACT(MONTH FROM order_date) AS month,
    SUM(amount) AS total_revenue,
    COUNT(DISTINCT order_id) AS total_orders
FROM online_sales
GROUP BY year, month
ORDER BY year, month;

🔍 Concepts Used

EXTRACT() for month & year

SUM() for revenue calculation

COUNT(DISTINCT) for order volume

GROUP BY for aggregation

ORDER BY for sorting

LIMIT for top results

✅ Outcome

Successfully analyzed monthly sales trends and identified revenue patterns using SQL aggregate functions.
