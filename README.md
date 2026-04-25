# 🛒 E-commerce Sales Analysis using SQL and Python

---

## 📌 Project Overview

This is an end-to-end **E-commerce Sales Analysis** project that uses **SQL and Python** to solve real-world business problems from a relational dataset.

The project focuses on:

* Customer behavior analysis
* Sales and revenue insights
* Seller performance evaluation
* Product category performance
* Customer retention and trends

---

## 🎯 Objective

The goal of this project is to answer key business questions such as:

* Where are the customers located?
* How do orders vary over time?
* Which product categories generate the most revenue?
* Which sellers contribute the most sales?
* What is the customer retention rate?
* Who are the top spending customers?

---

## 🛠️ Tools & Technologies Used

* SQL (MySQL)
* Python
* Pandas, NumPy
* Jupyter Notebook
* CSV Dataset

---

## 📂 Dataset Description

The project uses the following datasets:

* `customers.csv`
* `geolocation.csv`
* `order_items.csv`
* `orders.csv`
* `payments.csv`
* `products.csv`
* `sellers.csv`

---

## 🔄 Project Workflow

1. Imported CSV data into SQL database using Python
2. Created relational schema and established table relationships
3. Wrote optimized SQL queries to solve business problems
4. Executed queries using Python and fetched results
5. Performed analysis and extracted insights

---

## 📊 Business Problems Solved

This project solves 15 real-world business problems:

### 🧍 Customer & Location Analysis

* Identified unique customer cities
* Analyzed customer distribution by state

### 🛒 Order & Payment Analysis

* Orders placed in 2017
* Installment-based payment percentage
* Monthly order trends for 2018

### 💰 Sales & Revenue Analysis

* Total sales per category
* Revenue contribution (%) by category
* Seller ranking based on revenue
* Cumulative monthly sales
* Year-over-year growth rate

### 🧠 Customer Behavior Analysis

* Avg products per order by city
* Moving average of customer spending
* Customer retention within 6 months
* Top 3 high-value customers per year

### 📦 Product Performance Analysis

* Correlation between product price & purchase frequency

📄 Detailed queries available in: `Business_Problems.md`

---

## 🧠 SQL Concepts Used

* SELECT, WHERE, DISTINCT
* GROUP BY, ORDER BY
* JOIN (Inner, Left)
* Aggregate Functions
* Date Functions
* Window Functions
* CTEs
* Subqueries
* Correlation Analysis

---

## 📁 Project Structure

```
Python-SQL-Ecommerce-Analysis/
│
├── README.md
├── Business_Problems.md
├── requirements.txt
│
├── notebooks/
│   ├── csv_to_sql.ipynb
│   └── ecommerce_analysis.ipynb
│
├── dataset/
│   ├── customers.csv
│   ├── geolocation.csv
│   ├── order_items.csv
│   ├── orders.csv
│   ├── payments.csv
│   ├── products.csv
│   └── sellers.csv
│
└── images/
```

---
## 📊 Sample Outputs

### 📈 Sales Trend
![Sales Trend](images/Correlation.png)

### 🧾 Top Customers
![Top Customers](images/top3highestSpendingCustomers.png)

### 🏆 Top Sellers
![Top Sellers](images/TopRevenue.png)---

## 🔍 Key Insights

* A small percentage of sellers contribute to a large portion of total revenue
* Certain product categories dominate overall sales performance
* Customer orders show strong seasonal trends
* Repeat customers significantly impact long-term revenue
* High-value customers can be identified for targeted marketing

---

## 🚀 Business Impact

* Helps identify high-performing product categories
* Enables better decision-making for seller performance
* Provides insights into customer retention and loyalty
* Supports data-driven business strategy

---

## ▶️ How to Run the Project

1. Clone the repository
2. Install dependencies:

```
pip install -r requirements.txt
```

3. Open Jupyter Notebook
4. Run:

   * `csv_to_sql.ipynb`
   * `ecommerce_analysis.ipynb`

---

## ⭐ Support

If you like this project, give it a **star ⭐ on GitHub!**

---

## 👨‍💻 Author

**Amit Patel**

* 📧 Email: [suraj21amit@gmail.com](mailto:suraj21amit@gmail.com)
* 🔗 LinkedIn:  [www.linkedin.com/in/amit-patel-084a972b4](http://www.linkedin.com/in/amit-patel-084a972b4)  

---
