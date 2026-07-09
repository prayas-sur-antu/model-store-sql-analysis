# Model Store Sales Analysis (SQL)

A SQL project that answers three business questions for a model-car retailer using its sales database: which products to restock, which customers are most and least valuable, and how much an average customer is worth. This started as a Dataquest guided project; I worked through it to practise joins, subqueries, common table expressions, and aggregation on a realistic relational database.

## The database

A SQLite database (`stores.db`) with eight related tables: customers (122), products (110), product lines, orders (326), order details (~3,000 rows), payments, employees, and offices. The queries join across these to turn raw transactional records into business answers.

## What the queries do

**1. Database overview** — a single query using `UNION ALL` to report the size of every table at a glance.

**2. Products to prioritise for restocking** — combines a "low stock" measure (how fast a product sells relative to what's in stock) with a "product performance" measure (revenue generated), then uses CTEs to surface the products that are both selling fast and earning well, so restocking effort goes where it matters.

**3. Customer value** — calculates profit per customer by joining products, order details, and orders, then:
- ranks the top five VIP customers by profit,
- finds the five least engaged customers,
- computes the average customer lifetime value (LTV).

## Some findings

- Average customer lifetime value is about $39,000.
- Customer value is highly concentrated: the top customer (based in Spain) is worth over $326,000 in profit, and the second (USA) over $236,000 — far above the average, showing a small number of customers drive a large share of profit.

## SQL techniques used

Inner joins across multiple tables, correlated subqueries, common table expressions (`WITH`), aggregation (`SUM`, `AVG`, `COUNT`, `GROUP BY`), `UNION ALL`, and ranking with `ORDER BY` and `LIMIT`.

## Notes

- The `low_stock` measure is a simple proxy (units ordered relative to units in stock), not a full inventory model, but it is enough to rank restocking priority.
