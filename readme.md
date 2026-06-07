# SQL E-Commerce Sales Analysis

## Project Overview

This project focuses on analyzing e-commerce sales data using MySQL. A relational database was designed to store customer, product, order, and payment information. SQL queries were used to extract meaningful business insights, identify sales trends, and evaluate customer purchasing behavior.

## Technologies Used

* MySQL
* SQL
* Relational Database Management System (RDBMS)

## Database Schema

The project consists of the following tables:

1. **Customers** – Customer information and registration details.
2. **Products** – Product catalog, categories, pricing, and stock.
3. **Orders** – Order details and order status.
4. **Order Items** – Product-level order transactions.
5. **Payments** – Payment information and transaction records.

### Relationships

* One Customer → Many Orders
* One Order → Many Order Items
* One Product → Many Order Items
* One Order → One Payment

## Objectives

* Analyze overall business revenue.
* Identify top customers based on spending.
* Determine best-selling products.
* Calculate product-wise revenue.
* Monitor cancelled and pending orders.
* Generate business insights from transactional data.

## Key SQL Concepts Used

* INNER JOIN
* GROUP BY
* ORDER BY
* Aggregate Functions (SUM, COUNT)
* Foreign Keys
* Primary Keys
* Data Filtering
* Data Aggregation

## Analysis Performed

### 1. Total Revenue Analysis

Calculated total revenue generated from completed payments.

### 2. Revenue by Product

Analyzed revenue contribution of each product.

### 3. Top Customers by Spending

Identified customers with the highest total purchases.

### 4. Best-Selling Products

Determined products with the highest quantity sold.

### 5. Order Status Analysis

Tracked delivered, pending, and cancelled orders.

## Sample Business Insights

* Identified highest revenue-generating products.
* Determined top-spending customers.
* Evaluated product sales performance.
* Monitored cancelled order trends.
* Generated insights to support business decision-making.

## Project Structure

```text
SQL-Ecommerce-Sales-Analysis/
│
├── ecommerce_sales_analysis.sql
├── README.md
│
├── database/
│   ├── customers
│   ├── products
│   ├── orders
│   ├── order_items
│   └── payments
│
└── screenshots/
    └── query_results
```

## Sample Queries

### Total Revenue

```sql
SELECT SUM(amount) AS total_revenue
FROM payments;
```

### Top Customers

```sql
SELECT c.name,
       SUM(p.amount) AS total_spent
FROM customers c
JOIN orders o ON c.customer_id = o.customer_id
JOIN payments p ON o.order_id = p.order_id
GROUP BY c.name
ORDER BY total_spent DESC;
```

### Best-Selling Products

```sql
SELECT p.product_name,
       SUM(oi.quantity) AS total_sold
FROM order_items oi
JOIN products p ON oi.product_id = p.product_id
GROUP BY p.product_name
ORDER BY total_sold DESC;
```

## Learning Outcomes

* Database design and normalization
* SQL query optimization
* Data analysis using SQL
* Business reporting and analytics
* Relational database management

## Author

**Ankit Kumar Singh**

* LinkedIn: https://www.linkedin.com/in/ankit-kumar-singh-6429a52b4
* GitHub: https://github.com/ankitsingh12world
