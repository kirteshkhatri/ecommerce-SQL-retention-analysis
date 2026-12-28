# ecommerce-SQL-retention-analysis
E-commerce SQL project analyzing monthly revenue, repeat purchases, discounts, and customer retention for PulseMart.
# PulseMart — Simple E-Commerce SQL Project

## What is this project about?
**PulseMart** is a sample online store that sells coffee makers, coffee beans, and tumblers.  
In this project, I used **SQL** to answer simple business questions:
- How much money did the store make each month?
- Which ads or channels bring back repeat customers?
- How many days does it take for a customer to buy a second time?
- Which product types sell the most, and how much discount is being given?
- Do customers who join in a certain month come back in later months?

## Tables Used
- `customers` — Who the customer is, when they signed up, how they found the store, and their country.
- `products` — Product name, type (category), and price.
- `orders` — Every order placed, who placed it, the date, and whether it was completed, refunded, or cancelled.
- `order_items` — The exact items, quantity, and discount inside each order.

## Files in Order
1. `sql/01_schema_and_seed.sql` — Creates the 4 tables and adds sample data.
2. `sql/02_data_quality_checks.sql` — Checks for mistakes in the data before analyzing it.
3. `sql/03_analytical_queries.sql` — Runs the 5 main business queries.
4. `outputs/sample_insights.md` — Simple summary of what the data tells us.
