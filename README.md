# E-Commerce SQL Data Analysis

## Project Overview

This project uses **MySQL** to explore and analyse an e-commerce database. It covers database setup, table inspection, primary and foreign key relationships, and SQL queries for customer, product, sales, revenue, and returns analysis.

The database is named `e_commerce` and contains seven tables:

- `categories`
- `customers`
- `products`
- `orders`
- `order_items`
- `payments`
- `returns`

## Tools Used

- MySQL
- SQL

## Database Structure

The queries use the following relationships:

- `products.category_id` references `categories.category_id`
- `orders.customer_id` references `customers.customer_id`
- `order_items.order_id` references `orders.order_id`
- `order_items.product_id` references `products.product_id`
- `payments.order_id` references `orders.order_id`
- `returns.order_id` references `orders.order_id`
- `returns.order_item_id` references `order_items.order_item_id`

The `returns.order_item_id` column is also given a unique constraint in the setup script.

## 1. Database Setup and Inspection

Create and select the database:

```sql
CREATE DATABASE e_commerce;
USE e_commerce;
```

View the tables and inspect their columns:

```sql
SHOW TABLES;

DESCRIBE categories;
DESCRIBE customers;
DESCRIBE products;
DESCRIBE orders;
DESCRIBE order_items;
DESCRIBE payments;
DESCRIBE returns;
```

Preview the data:

```sql
SELECT * FROM categories;
SELECT * FROM customers;
SELECT * FROM products;
SELECT * FROM orders;
SELECT * FROM order_items;
SELECT * FROM payments;
SELECT * FROM returns;
```

### Primary Keys and Column Name Cleanup

The source data was imported with a byte-order-mark (BOM) character attached to some ID column names. The following statements first add primary keys using the imported column names, then rename those columns to standard names.

```sql
ALTER TABLE categories ADD PRIMARY KEY (`ï»¿category_id`);
ALTER TABLE customers ADD PRIMARY KEY (`ï»¿customer_id`);
ALTER TABLE products ADD PRIMARY KEY (`ï»¿product_id`);
ALTER TABLE orders ADD PRIMARY KEY (`ï»¿order_id`);
ALTER TABLE order_items ADD PRIMARY KEY (`ï»¿order_item_id`);
ALTER TABLE payments ADD PRIMARY KEY (`ï»¿payment_id`);
ALTER TABLE returns ADD PRIMARY KEY (`ï»¿return_id`);

ALTER TABLE categories CHANGE COLUMN `ï»¿category_id` category_id INT;
ALTER TABLE customers CHANGE COLUMN `ï»¿customer_id` customer_id INT;
ALTER TABLE products CHANGE COLUMN `ï»¿product_id` product_id INT;
ALTER TABLE orders CHANGE COLUMN `ï»¿order_id` order_id INT;
ALTER TABLE order_items CHANGE COLUMN `ï»¿order_item_id` order_item_id INT;
ALTER TABLE payments CHANGE COLUMN `ï»¿payment_id` payment_id INT;
ALTER TABLE returns CHANGE COLUMN `ï»¿return_id` return_id INT;
```

### Foreign Keys

```sql
ALTER TABLE products
ADD FOREIGN KEY (category_id) REFERENCES categories(category_id);

ALTER TABLE orders
ADD FOREIGN KEY (customer_id) REFERENCES customers(customer_id);

ALTER TABLE order_items
ADD FOREIGN KEY (order_id) REFERENCES orders(order_id),
ADD FOREIGN KEY (product_id) REFERENCES products(product_id);

ALTER TABLE payments
ADD FOREIGN KEY (order_id) REFERENCES orders(order_id);

ALTER TABLE returns
ADD FOREIGN KEY (order_id) REFERENCES orders(order_id);

ALTER TABLE returns
ADD FOREIGN KEY (order_item_id) REFERENCES order_items(order_item_id);

ALTER TABLE returns
ADD CONSTRAINT uq_returns_order_item UNIQUE (order_item_id);
```

To inspect primary and foreign key constraints:

```sql
SELECT
    TABLE_NAME,
    COLUMN_NAME,
    CONSTRAINT_NAME,
    REFERENCED_TABLE_NAME,
    REFERENCED_COLUMN_NAME
FROM information_schema.KEY_COLUMN_USAGE
WHERE TABLE_SCHEMA = 'e_commerce'
ORDER BY TABLE_NAME, CONSTRAINT_NAME;
```

Rows with `CONSTRAINT_NAME = 'PRIMARY'` identify primary keys. Rows with a populated `REFERENCED_TABLE_NAME` identify foreign keys.

## 2. General Database Exploration

Count the records in each table:

```sql
SELECT COUNT(*) AS total_customers FROM customers;
SELECT COUNT(*) AS total_products FROM products;
SELECT COUNT(*) AS total_orders FROM orders;
SELECT COUNT(*) AS total_order_items FROM order_items;
SELECT COUNT(*) AS total_payment_attempts FROM payments;
SELECT COUNT(*) AS total_returns FROM returns;
```

Count distinct customers:

```sql
SELECT COUNT(DISTINCT customer_id) AS distinct_customers
FROM customers;
```

## 3. Customer Analysis

### Customer names and email addresses

```sql
SELECT
    CONCAT(first_name, ' ', last_name) AS full_name,
    email
FROM customers;
```

### Customers who registered in 2024

```sql
SELECT customer_id, first_name, last_name, signup_date
FROM customers
WHERE YEAR(signup_date) = 2024;
```

### Number of customers by country

```sql
SELECT country, COUNT(*) AS total_customers
FROM customers
GROUP BY country;
```

### Top five countries by customer count

```sql
SELECT country, COUNT(*) AS total_customers
FROM customers
GROUP BY country
ORDER BY total_customers DESC
LIMIT 5;
```

### Customers by loyalty tier

```sql
SELECT loyalty_tier, COUNT(*) AS total_customers
FROM customers
GROUP BY loyalty_tier
ORDER BY total_customers DESC;
```

### Customers not enrolled in the loyalty programme

```sql
SELECT customer_id, first_name, last_name, loyalty_tier
FROM customers
WHERE loyalty_tier IS NULL
   OR loyalty_tier = ''
   OR LOWER(loyalty_tier) = 'none';
```

### Customers who opted into marketing

```sql
SELECT customer_id, first_name, last_name, email
FROM customers
WHERE marketing_opt_in = 1;
```

### Duplicate email addresses

```sql
SELECT email, COUNT(*) AS total_accounts
FROM customers
GROUP BY email
HAVING COUNT(*) > 1;
```

### Customers who have never placed an order

```sql
SELECT c.customer_id, c.first_name, c.last_name
FROM customers c
LEFT JOIN orders o
    ON c.customer_id = o.customer_id
WHERE o.order_id IS NULL;
```

### Top 20 customers by number of orders

```sql
SELECT
    c.customer_id,
    c.first_name,
    c.last_name,
    COUNT(o.order_id) AS total_orders
FROM customers c
JOIN orders o
    ON c.customer_id = o.customer_id
GROUP BY c.customer_id, c.first_name, c.last_name
ORDER BY total_orders DESC
LIMIT 20;
```

## 4. Product and Category Analysis

### Products with their category names

```sql
SELECT
    p.product_id,
    p.product_name,
    c.category_name
FROM products p
JOIN categories c
    ON p.category_id = c.category_id;
```

### Number of products in each category

```sql
SELECT
    c.category_name,
    COUNT(p.product_id) AS total_products
FROM categories c
LEFT JOIN products p
    ON c.category_id = p.category_id
GROUP BY c.category_id, c.category_name;
```

### Ten most expensive products

```sql
SELECT product_id, product_name, unit_price
FROM products
ORDER BY unit_price DESC
LIMIT 10;
```

### Average product price by category

```sql
SELECT
    c.category_name,
    ROUND(AVG(p.unit_price), 2) AS avg_price
FROM products p
JOIN categories c
    ON p.category_id = c.category_id
GROUP BY c.category_id, c.category_name;
```

### Discontinued products

```sql
SELECT product_id, product_name, discontinued_at
FROM products
WHERE discontinued_at IS NOT NULL
  AND discontinued_at <> '';
```

### Products still available

```sql
SELECT product_id, product_name
FROM products
WHERE discontinued_at IS NULL
   OR discontinued_at = '';
```

### Profit margin by product

This query assumes the profit margin formula is `(unit_price - unit_cost) / unit_price * 100`.

```sql
SELECT
    product_id,
    product_name,
    ROUND((unit_price - unit_cost) / unit_price * 100, 2) AS profit_margin_pct
FROM products;
```

### Top five categories by number of products

```sql
SELECT
    c.category_name,
    COUNT(p.product_id) AS total_products
FROM categories c
JOIN products p
    ON c.category_id = p.category_id
GROUP BY c.category_id, c.category_name
ORDER BY total_products DESC
LIMIT 5;
```

### Products whose current price differs from the historical selling price

```sql
SELECT DISTINCT
    p.product_id,
    p.product_name,
    p.unit_price AS current_price,
    oi.unit_price AS price_sold_at
FROM products p
JOIN order_items oi
    ON p.product_id = oi.product_id
WHERE p.unit_price <> oi.unit_price;
```

### Parent categories and subcategories

```sql
SELECT
    parent.category_name AS parent_category,
    child.category_name AS subcategory
FROM categories child
JOIN categories parent
    ON child.parent_category_id = parent.category_id
ORDER BY parent.category_name;
```

## 5. Sales and Revenue Analysis

The sales calculations below use `order_items.unit_price` as the selling price recorded for each order item.

### Total quantity sold

```sql
SELECT SUM(quantity) AS total_quantity_sold
FROM order_items;
```

### Gross revenue

```sql
SELECT SUM(quantity * unit_price) AS gross_revenue
FROM order_items;
```

### Revenue by product

```sql
SELECT
    p.product_id,
    p.product_name,
    SUM(oi.quantity * oi.unit_price) AS revenue
FROM order_items oi
JOIN products p
    ON oi.product_id = p.product_id
GROUP BY p.product_id, p.product_name
ORDER BY revenue DESC;
```

### Revenue by category

```sql
SELECT
    c.category_name,
    SUM(oi.quantity * oi.unit_price) AS revenue
FROM order_items oi
JOIN products p
    ON oi.product_id = p.product_id
JOIN categories c
    ON p.category_id = c.category_id
GROUP BY c.category_id, c.category_name
ORDER BY revenue DESC;
```

### Top ten products by revenue

```sql
SELECT
    p.product_id,
    p.product_name,
    SUM(oi.quantity * oi.unit_price) AS revenue
FROM order_items oi
JOIN products p
    ON oi.product_id = p.product_id
GROUP BY p.product_id, p.product_name
ORDER BY revenue DESC
LIMIT 10;
```

### Monthly revenue

```sql
SELECT
    LEFT(o.ordered_at, 7) AS month,
    SUM(oi.quantity * oi.unit_price) AS revenue
FROM orders o
JOIN order_items oi
    ON o.order_id = oi.order_id
GROUP BY LEFT(o.ordered_at, 7)
ORDER BY month;
```

### Month with the highest revenue

```sql
SELECT
    LEFT(o.ordered_at, 7) AS month,
    SUM(oi.quantity * oi.unit_price) AS revenue
FROM orders o
JOIN order_items oi
    ON o.order_id = oi.order_id
GROUP BY LEFT(o.ordered_at, 7)
ORDER BY revenue DESC
LIMIT 1;
```

### Average order value

```sql
SELECT ROUND(AVG(order_total), 2) AS avg_order_value
FROM (
    SELECT
        order_id,
        SUM(quantity * unit_price) AS order_total
    FROM order_items
    GROUP BY order_id
) AS order_totals;
```

### Total discounts given

```sql
SELECT SUM(discount_amount) AS total_discount
FROM order_items;
```

### Top ten customers by revenue

```sql
SELECT
    c.customer_id,
    c.first_name,
    c.last_name,
    SUM(oi.quantity * oi.unit_price) AS total_revenue
FROM customers c
JOIN orders o
    ON c.customer_id = o.customer_id
JOIN order_items oi
    ON o.order_id = oi.order_id
GROUP BY c.customer_id, c.first_name, c.last_name
ORDER BY total_revenue DESC
LIMIT 10;
```

## 6. Notes and Assumptions

- Run the database setup and key-creation statements only when the corresponding database objects or constraints do not already exist. Re-running `CREATE DATABASE`, `ADD PRIMARY KEY`, or `ADD FOREIGN KEY` statements may produce errors if they already exist.
- The imported ID columns may contain a BOM character. The column-renaming statements assume the imported names are exactly as shown.
- The marketing query assumes the customer table contains a column named `marketing_opt_in`. Confirm the actual column name with `DESCRIBE customers`.
- The profit-margin query assumes the `products` table contains `unit_price` and `unit_cost`, and that `unit_price` is non-zero.
- Revenue is calculated from `order_items.quantity * order_items.unit_price`; it does not automatically account for returns, payment status, or any other adjustments.
- The monthly revenue query assumes `orders.ordered_at` contains a date or datetime value that can be grouped by year and month.

## Project Focus

This project demonstrates practical use of SQL for:

- Database creation and table inspection
- Primary key and foreign key setup
- Data cleaning considerations
- Filtering, sorting, grouping, and aggregation
- Joins across related tables
- Customer segmentation and behaviour analysis
- Product and category performance analysis
- Sales trends and revenue calculations
