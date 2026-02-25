📌 Project Overview

This project simulates an online retail business database and performs sales analysis using PostgreSQL and Power BI.

The objective was to design a relational database, write analytical SQL queries, and build an interactive dashboard to generate business insights.

🛠 Tools & Technologies

PostgreSQL

SQL (Joins, Group By, Aggregations, Constraints)

Power BI

Data Modeling

🗄 Database Schema

The database contains 4 normalized tables:

Customers

Products

Orders

Order_Items

Primary keys and foreign keys were implemented to maintain referential integrity.

Relationships:

Customers → Orders

Orders → Order_Items

Products → Order_Items

📊 Key SQL Analysis Performed

Calculated total revenue

Identified top-selling products

Revenue by product category

Orders per customer

Monthly sales trends

Customer purchase behavior

📈 Dashboard Features

The Power BI dashboard includes:

Total Revenue (KPI Card)

Total Orders (KPI Card)

Revenue by Category (Bar Chart)

Top-Selling Products (Bar Chart)

Sales Trend Over Time (Line Chart)

Interactive Filters (Category / City)

🔍 Business Insights

Electronics category generated highest revenue.

Repeat customers contributed significantly to sales.

Sales trend shows monthly revenue fluctuations.

Certain products drive majority of sales volume.
