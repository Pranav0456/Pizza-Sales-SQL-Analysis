# Pizza-Sales-SQL-Analysis
SQL data analysis of 21,350 pizza orders ($817.8K revenue) using MySQL to identify peak hours, top categories, and revenue drivers.
# 🍕 Pizza Sales Data Analysis Using SQL

## 📌 Project Overview
An end-to-end SQL data analysis project analyzing a year-long pizza retail dataset (**21,350 orders** and **48,620 pizzas sold**) to uncover revenue drivers, customer ordering patterns, and top-performing menu items.

## 🛠️ Tools & SQL Concepts Used
* **Database:** MySQL Workbench
* **SQL Concepts:** Multi-table `JOIN`s, Aggregate Functions (`SUM`, `COUNT`, `AVG`), `GROUP BY`, `ORDER BY`, Common Table Expressions (`CTE`), and Window Functions (`RANK()`, Running Totals).

## 📂 Repository Structure
* `pizza_sales_queries.sql` – Complete SQL queries covering Basic, Intermediate, and Advanced business questions.
* `orders.csv`, `order_details.csv`, `pizzas.csv`, `pizza_types.csv` – Raw relational dataset.
* `Pizza_Sales_Analysis_Presentation.pptx` – Project presentation with query outputs and insights.

## 📊 Key Insights
* **Total Revenue:** $817,860.05 across 21,350 orders.
* **Most Popular Size:** Large (`L`) accounts for the highest order volume.
* **Top Revenue Category:** Classic category leads in total sales, while Chicken varieties generate the highest revenue.
* **Peak Ordering Hours:** 12:00 PM – 1:00 PM (Lunch) and 5:00 PM – 7:00 PM (Dinner).
