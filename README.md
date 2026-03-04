# 📊 Superstore Sales Analysis Dashboard

An end-to-end data analysis and visualization project. This project processes retail data using **PostgreSQL** for data engineering and **Python (Matplotlib/GridSpec)** to create a business dashboard.

## 🚀 Overview

This repository demonstrates how to transform raw sales data into actionable insights. The workflow involves setting up a relational database, performing complex SQL queries to aggregate metrics, and building a multi-panel dashboard in Python to visualize trends, customer behavior, and geographical performance.

## 🛠 Tech Stack

* **Database:** PostgreSQL (Data Modeling, CTEs, Views)
* **Language:** Python
* **Libraries:** Pandas, Matplotlib, NumPy, Psycopg2
* **Techniques:** GridSpec Layout, Custom Metric Cards, SQL View Integration

---

## 🏗 Data Engineering (SQL)

The data is managed in a PostgreSQL environment. Key steps include:

1. **Schema Design:** Creating a structured `SALES` table with optimized data types.
2. **Data Ingestion:** Using the `COPY` command with specific `datestyle` settings to handle date formatting differences between CSV and SQL.
3. **Optimization through Views:** I created 5 specific **SQL Views** to serve as the backend for the dashboard. This ensures the Python script stays clean and only fetches pre-aggregated data:
* `Monthly_Sales_Trend`: Comparing current year vs. previous year sales.
* `Most_Selled_Category`: Identifying the top-performing product category.
* `TOP_5_Customers`: Ranking customers by total revenue.
* `Sales_By_State`: Geographical distribution of sales.
* `Percentage_Of_Sales_By_Segment`: Breakdown of market share by customer segment.



---

## 📊 Dashboard Features

The final dashboard is built using a **5x5 GridSpec** layout, featuring:

* **Market Share (Pie Chart):** Visualizes the percentage of sales contributed by each segment (Consumer, Corporate, etc.).
* **Customer Loyalty (Bar Chart):** Highlights the Top 5 customers with direct value labeling.
* **Geographical Context (Image/Map):** Integrated US map to provide spatial context for state-level sales.
* **Key Performance Indicator (Metric Card):** A dynamic card showing the most sold category at a glance.
* **Growth Trend (Line Graph):** A comparative line chart showing monthly sales performance for the last two years.

---


## 🖼 Dashboard Preview

<p align="center">
  <img src="./Superstore_Sales/superstore_sales_dashboard.png" width="100%" title="Sales Dashboard Preview">
</p>
