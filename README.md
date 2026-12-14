# E-Commerce Database Design & Sales Analysis Using MySQL

## 1. Project Overview
This project involves designing a relational database for an online shopping platform and performing business analysis using MySQL queries.

The objective is to store customer, product, order, and payment information efficiently and extract useful business insights.

## 2. Business Problem
An e-commerce company handles customer information, product listings, orders, and payments. The business needs an organized database and analytical reports to monitor sales performance.

## 3. Project Objectives
- Design a relational database.
- Create normalized tables.
- Establish primary and foreign keys.
- Store customer and order information.
- Analyze product performance.
- Calculate monthly revenue.
- Identify high-value customers.
- Generate analytical reports.

## 4. Database Structure

### Customers
customer_id, customer_name, email, city, state.

### Products
product_id, product_name, category_id, price.

### Categories
category_id, category_name.

### Orders
order_id, customer_id, order_date, order_status.

### Order_Details
order_detail_id, order_id, product_id, quantity, unit_price.

### Payments
payment_id, order_id, payment_method, payment_amount, payment_date.

## 5. Tools and Technologies
- MySQL
- MySQL Workbench
- SQL
- Relational Database Design

## 6. Database Development
- Create the database.
- Create tables.
- Define primary keys.
- Define foreign keys.
- Insert sample records.
- Apply appropriate constraints.
- Create useful indexes.

## 7. SQL Analysis Tasks
1. Calculate total revenue.
2. Find the top 10 customers by spending.
3. Identify the best-selling products.
4. Calculate monthly sales.
5. Find customers who never placed an order.
6. Identify the second-highest-selling product.
7. Find customers with more than five orders.
8. Calculate category-wise revenue.
9. Analyze payment methods.
10. Create monthly sales views.

## 8. Advanced SQL Concepts
- INNER JOIN
- LEFT JOIN
- RIGHT JOIN
- GROUP BY
- HAVING
- CASE WHEN
- Subqueries
- Common Table Expressions
- Window Functions
- Views
- Stored Procedures

## 9. Expected Deliverables
- SQL database creation script
- Table creation scripts
- Sample data scripts
- Analytical SQL queries
- Views and stored procedures
- ER Diagram
- Business insights

## 10. Business Benefits
Helps businesses organize transaction data, understand customer behavior, identify profitable products, and generate accurate sales reports.

## 11. Conclusion
This project demonstrates how MySQL can be used for relational database management and real-world business analysis.
