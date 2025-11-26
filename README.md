-- README.md
-- File: README.md
-- (Copy this block into README.md on GitHub)
-- ------------------------------------------------------------
-- 🇵🇱 Poland Retail Analytics – SQL Portfolio Project
--
-- This project analyzes a simulated retail dataset based on the Polish market
-- (inspired by companies like Żabka, Biedronka, Rossmann, CCC, Allegro and Carrefour).
--
-- Files in this repo:
--  sql_scripts/
--    01_create_tables.sql
--    02_insert_sample_data.sql
--    03_data_cleaning.sql
--    04_basic_kpi_queries.sql
--    05_customer_analysis.sql
--    06_product_analysis.sql
--    07_rfm_segmentation.sql
--    08_store_location_analysis.sql
--
-- Instructions:
-- 1. Run 01_create_tables.sql to create schema and tables.
-- 2. Run 02_insert_sample_data.sql to populate sample rows (for testing).
-- 3. Run 03_data_cleaning.sql to apply cleaning steps and validations.
-- 4. Run analysis scripts (04-08) to generate KPIs and insights.
--
-- ------------------------------------------------------------

/*
File: sql_scripts/01_create_tables.sql
Purpose: create schema and tables for the Poland Retail Analytics project
Notes: written for PostgreSQL / works with minor changes on SQL Server/MySQL
*/

-- Create schema (optional)
CREATE SCHEMA IF NOT EXISTS poland_retail;

-- Table: customers
CREATE TABLE IF NOT EXISTS poland_retail.customers (
  customer_id SERIAL PRIMARY KEY,
  first_name VARCHAR(100) NOT NULL,
  last_name VARCHAR(100) NOT NULL,
  city VARCHAR(100),
  registration_date DATE DEFAULT CURRENT_DATE
);

-- Table: products
CREATE TABLE IF NOT EXISTS poland_retail.products (
  product_id SERIAL PRIMARY KEY,
  product_name VARCHAR(255) NOT NULL,
  category VARCHAR(100) NOT NULL,
  price NUMERIC(10,2) NOT NULL CHECK (price >= 0)
);

-- Table: orders
CREATE TABLE IF NOT EXISTS poland_retail.orders (
  order_id SERIAL PRIMARY KEY,
  customer_id INT NOT NULL,
  order_date DATE NOT NULL,
  store_location VARCHAR(150),
  CONSTRAINT fk_orders_customer FOREIGN KEY (customer_id)
    REFERENCES poland_retail.customers(customer_id)
    ON DELETE CASCADE
);

-- Table: order_items
CREATE TABLE IF NOT EXISTS poland_retail.order_items (
  order_item_id SERIAL PRIMARY KEY,
  order_id INT NOT NULL,
  product_id INT NOT NULL,
  quantity INT NOT NULL CHECK (quantity >= 0),
  CONSTRAINT fk_order_items_order FOREIGN KEY (order_id)
    REFERENCES poland_retail.orders(order_id)
    ON DELETE CASCADE,
  CONSTRAINT fk_order_items_product FOREIGN KEY (product_id)
    REFERENCES poland_retail.products(product_id)
);

-- Optional: Indexes for performance
CREATE INDEX IF NOT EXISTS idx_orders_order_date ON poland_retail.orders(order_date);
CREATE INDEX IF NOT EXISTS idx_customers_city ON poland_retail.customers(city);
CREATE INDEX IF NOT EXISTS idx_order_items_product_id ON poland_retail.order_items(product_id);


/*
File: sql_scripts/02_insert_sample_data.sql
Purpose: insert sample data to test the queries. Adapt or replace with real data.
*/

-- Insert sample customers
INSERT INTO poland_retail.customers (first_name, last_name, city, registration_date) VALUES
('Anna','Kowalska','Warszawa','2022-03-01'),
('Piotr','Nowak','Kraków','2021-11-15'),
('Marta','Wiśniewska','Gdańsk','2023-01-20'),
('Tomasz','Lewandowski',NULL,'2022-07-05'),
('Agnieszka','Wójcik','Wrocław','2020-06-02');

-- Insert sample products
INSERT INTO poland_retail.products (product_name, category, price) VALUES
('Chleb tradycyjny','Grocery',4.50),
('Mleko 1L','Grocery',3.20),
('Kawa mielona 250g','Grocery',18.99),
('Buty sportowe','Footwear',249.00),
('Kurtka zimowa','Apparel',399.00),
('Sok pomarańczowy 1L','Grocery',6.50),
('Szczoteczka do zębów','Home',9.99);

-- Insert sample orders
INSERT INTO poland_retail.orders (customer_id, order_date, store_location) VALUES
(1,'2024-01-02','Warszawa - Centrum'),
(1,'2024-02-05','Warszawa - Wilanów'),
(2,'2024-03-10','Kraków - Stare Miasto'),
(3,'2024-03-10','Gdańsk - Wrzeszcz'),
(4,'2024-04-01',NULL),
(5,'2024-04-15','Wrocław - Rynek');

-- Insert sample order_items
INSERT INTO poland_retail.order_items (order_id, product_id, quantity) VALUES
(1,1,2), -- Anna bought 2 bread
(1,2,1),
(2,3,1),
(2,6,2),
(3,4,1),
(4,1,1),
(4,7,2),
(5,2,1),
(6,5,1),
(6,4,1);


/*
File: sql_scripts/03_data_cleaning.sql
Purpose: Example data cleaning steps and validations
*/

-- 1) Fix missing city values: set as 'Unknown'
UPDATE poland_retail.customers
SET city = 'Unknown'
WHERE city IS NULL OR TRIM(city) = '';

-- 2) Ensure price has correct numeric type (already defined) - example check
-- In case price exists as text in another source, you would convert it like:
-- ALTER TABLE poland_retail.products ALTER COLUMN price TYPE numeric(10,2) USING price::numeric;

-- 3) Remove negative quantities (if any): set them to absolute value or delete rows
UPDATE poland_retail.order_items
SET quantity = ABS(quantity)
WHERE quantity < 0;

-- 4) Remove duplicate customers (example: duplicates by first_name,last_name,registration_date)
-- Keep the earliest customer_id and delete others (demo logic)
WITH duplicates AS (
  SELECT customer_id,
         ROW_NUMBER() OVER (PARTITION BY first_name, last_name, registration_date ORDER BY customer_id) AS rn
  FROM poland_retail.customers
)
DELETE FROM poland_retail.customers c
USING duplicates d
WHERE c.customer_id = d.customer_id AND d.rn > 1;

-- 5) Validate foreign keys: orphaned order_items
DELETE FROM poland_retail.order_items oi
WHERE NOT EXISTS (SELECT 1 FROM poland_retail.orders o WHERE o.order_id = oi.order_id);

-- 6) Quick sanity checks
-- a) Orders with total 0
SELECT o.order_id
FROM poland_retail.orders o
LEFT JOIN poland_retail.order_items oi ON o.order_id = oi.order_id
GROUP BY o.order_id
HAVING SUM(COALESCE(oi.quantity,0)) = 0;

-- b) Products with price = 0
SELECT * FROM poland_retail.products WHERE price = 0;


/*
File: sql_scripts/04_basic_kpi_queries.sql
Purpose: simple KPIs and business metrics
*/

-- Total revenue
SELECT SUM(oi.quantity * p.price) AS total_revenue
FROM poland_retail.order_items oi
JOIN poland_retail.products p ON p.product_id = oi.product_id;

-- Total orders
SELECT COUNT(*) AS total_orders FROM poland_retail.orders;

-- Orders per city
SELECT c.city, COUNT(o.order_id) AS total_orders
FROM poland_retail.customers c
JOIN poland_retail.orders o ON c.customer_id = o.customer_id
GROUP BY c.city
ORDER BY total_orders DESC;

-- Average basket value (average order total)
SELECT AVG(order_total) AS avg_basket_value FROM (
  SELECT o.order_id, SUM(oi.quantity * p.price) AS order_total
  FROM poland_retail.orders o
  JOIN poland_retail.order_items oi ON oi.order_id = o.order_id
  JOIN poland_retail.products p ON p.product_id = oi.product_id
  GROUP BY o.order_id
) t;

-- Daily revenue trend (last 30 days sample)
SELECT o.order_date, SUM(oi.quantity * p.price) AS daily_revenue
FROM poland_retail.orders o
JOIN poland_retail.order_items oi ON oi.order_id = o.order_id
JOIN poland_retail.products p ON p.product_id = oi.product_id
GROUP BY o.order_date
ORDER BY o.order_date DESC
LIMIT 30;


/*
File: sql_scripts/05_customer_analysis.sql
Purpose: customer behaviour queries
*/

-- Top 10 customers by total spent
SELECT c.customer_id, c.first_name, c.last_name, SUM(oi.quantity * p.price) AS total_spent
FROM poland_retail.customers c
JOIN poland_retail.orders o ON c.customer_id = o.customer_id
JOIN poland_retail.order_items oi ON oi.order_id = o.order_id
JOIN poland_retail.products p ON p.product_id = oi.product_id
GROUP BY c.customer_id, c.first_name, c.last_name
ORDER BY total_spent DESC
LIMIT 10;

-- Visit frequency (distinct order dates per customer)
SELECT customer_id, COUNT(DISTINCT order_date) AS visit_days
FROM poland_retail.orders
GROUP BY customer_id
ORDER BY visit_days DESC;

-- Repeat purchase rate: percent of customers with >1 orders
WITH cust_orders AS (
  SELECT customer_id, COUNT(order_id) AS orders_count
  FROM poland_retail.orders
  GROUP BY customer_id
)
SELECT
  SUM(CASE WHEN orders_count > 1 THEN 1 ELSE 0 END)::float / COUNT(*) * 100 AS repeat_purchase_rate
FROM cust_orders;

-- Cohort: customers who registered in 2022 and their total spend
SELECT c.customer_id, c.registration_date, SUM(oi.quantity * p.price) AS total_spent
FROM poland_retail.customers c
JOIN poland_retail.orders o ON c.customer_id = o.customer_id
JOIN poland_retail.order_items oi ON oi.order_id = o.order_id
JOIN poland_retail.products p ON p.product_id = oi.product_id
WHERE c.registration_date >= '2022-01-01' AND c.registration_date < '2023-01-01'
GROUP BY c.customer_id, c.registration_date
ORDER BY total_spent DESC;


/*
File: sql_scripts/06_product_analysis.sql
Purpose: product & category performance
*/

-- Top-selling products by quantity
SELECT p.product_id, p.product_name, SUM(oi.quantity) AS total_quantity
FROM poland_retail.order_items oi
JOIN poland_retail.products p ON p.product_id = oi.product_id
GROUP BY p.product_id, p.product_name
ORDER BY total_quantity DESC
LIMIT 20;

-- Revenue by category
SELECT p.category, SUM(oi.quantity * p.price) AS revenue
FROM poland_retail.order_items oi
JOIN poland_retail.products p ON p.product_id = oi.product_id
GROUP BY p.category
ORDER BY revenue DESC;

-- Product-level seasonality example (monthly sales)
SELECT p.product_name, DATE_TRUNC('month', o.order_date) AS month, SUM(oi.quantity) AS qty
FROM poland_retail.order_items oi
JOIN poland_retail.products p ON p.product_id = oi.product_id
JOIN poland_retail.orders o ON o.order_id = oi.order_id
GROUP BY p.product_name, DATE_TRUNC('month', o.order_date)
ORDER BY p.product_name, month;


/*
File: sql_scripts/07_rfm_segmentation.sql
Purpose: compute Recency, Frequency, Monetary (RFM) for customer segmentation
*/

-- Parameters: set reference date (analysis date)
-- In PostgreSQL you can use CURRENT_DATE; for reproducibility, set a specific date
WITH params AS (
  SELECT DATE '2024-12-31' AS analysis_date
),
monetary AS (
  SELECT c.customer_id, SUM(oi.quantity * p.price) AS monetary
  FROM poland_retail.customers c
  JOIN poland_retail.orders o ON c.customer_id = o.customer_id
  JOIN poland_retail.order_items oi ON oi.order_id = o.order_id
  JOIN poland_retail.products p ON p.product_id = oi.product_id
  GROUP BY c.customer_id
),
frequency AS (
  SELECT customer_id, COUNT(order_id) AS frequency
  FROM poland_retail.orders
  GROUP BY customer_id
),
recency AS (
  SELECT customer_id, (SELECT analysis_date FROM params) - MAX(order_date) AS recency_days
  FROM poland_retail.orders
  GROUP BY customer_id
)
SELECT
  c.customer_id,
  COALESCE(r.recency_days, NULL) AS recency_days,
  COALESCE(f.frequency,0) AS frequency,
  COALESCE(m.monetary,0) AS monetary
FROM poland_retail.customers c
LEFT JOIN recency r ON c.customer_id = r.customer_id
LEFT JOIN frequency f ON c.customer_id = f.customer_id
LEFT JOIN monetary m ON c.customer_id = m.customer_id
ORDER BY monetary DESC;

-- Example: Create RFM score deciles (1-5 each) and combine into overall RFM
WITH rfm_base AS (
  -- reuse previous logic
  SELECT
    c.customer_id,
    (SELECT analysis_date FROM params) - MAX(o.order_date) AS recency_days,
    COUNT(o.order_id) AS frequency,
    SUM(oi.quantity * p.price) AS monetary
  FROM poland_retail.customers c
  LEFT JOIN poland_retail.orders o ON c.customer_id = o.customer_id
  LEFT JOIN poland_retail.order_items oi ON o.order_id = oi.order_id
  LEFT JOIN poland_retail.products p ON p.product_id = oi.product_id
  GROUP BY c.customer_id
)
SELECT
  customer_id,
  NTILE(5) OVER (ORDER BY recency_days ASC) AS r_score, -- lower recency_days = better (1 best)
  NTILE(5) OVER (ORDER BY frequency DESC) AS f_score,
  NTILE(5) OVER (ORDER BY monetary DESC) AS m_score,
  (NTILE(5) OVER (ORDER BY recency_days ASC) + NTILE(5) OVER (ORDER BY frequency DESC) + NTILE(5) OVER (ORDER BY monetary DESC)) AS rfm_score
FROM rfm_base
ORDER BY rfm_score DESC;


/*
File: sql_scripts/08_store_location_analysis.sql
Purpose: store / city level performance
*/

-- Revenue by store location (store_location in orders)
SELECT o.store_location, SUM(oi.quantity * p.price) AS revenue
FROM poland_retail.orders o
JOIN poland_retail.order_items oi ON oi.order_id = o.order_id
JOIN poland_retail.products p ON p.product_id = oi.product_id
GROUP BY o.store_location
ORDER BY revenue DESC;

-- Customers per city
SELECT c.city, COUNT(DISTINCT c.customer_id) AS customers_count
FROM poland_retail.customers c
GROUP BY c.city
ORDER BY customers_count DESC;

-- Top products per city (example for Warsaw)
SELECT c.city, p.product_name, SUM(oi.quantity) AS qty
FROM poland_retail.customers c
JOIN poland_retail.orders o ON c.customer_id = o.customer_id
JOIN poland_retail.order_items oi ON oi.order_id = o.order_id
JOIN poland_retail.products p ON p.product_id = oi.product_id
WHERE c.city = 'Warszawa'
GROUP BY c.city, p.product_name
ORDER BY qty DESC
LIMIT 10;

-- End of SQL files
