# Olist E-Commerce Sales Dashboard | ETL Pipeline & Power BI Analytics

## 📌 Project Overview

This project demonstrates an end-to-end Data Engineering and Business Intelligence workflow using the Olist Brazilian E-Commerce dataset. The project covers data extraction, transformation, dimensional modeling, SQL-based storage, and interactive dashboard development in Power BI.

The objective is to transform raw transactional data into meaningful business insights through an ETL pipeline and an interactive sales analytics dashboard.

---

## 🚀 Tech Stack

* Python
* Pandas
* SQLite
* SQL
* Power BI
* Jupyter Notebook

---

## 📂 Dataset

**Dataset:** Olist Brazilian E-Commerce Public Dataset

The project uses multiple datasets, including:

* Customers
* Orders
* Order Items
* Products
* Product Category Translation
* Sellers
* Payments
* Reviews
* Geolocation

---

## ⚙️ ETL Pipeline

The ETL pipeline includes:

* Loading raw CSV files using Pandas
* Data cleaning and preprocessing
* Handling missing values
* Creating a Star Schema
* Building dimension and fact tables
* Loading transformed data into SQLite
* Exporting analytical tables for Power BI

---

## ⭐ Data Model

The project follows a Star Schema.

### Fact Table

* fact_sales

### Dimension Tables

* dim_customer
* dim_product
* dim_date

---

## 📊 Dashboard Features

The Power BI dashboard includes:

* Total Revenue
* Total Orders
* Total Customers
* Revenue by Product Category
* Revenue by Customer State
* Monthly Revenue Trend
* Interactive slicers for filtering data

---

## 📈 Key Insights

* Identified the highest revenue-generating product categories.
* Compared revenue across customer states.
* Analyzed monthly sales trends.
* Built an interactive dashboard for business decision-making.

---

## 📷 Dashboard Preview

Add a screenshot of the dashboard here.

Example:

![Dashboard](images/dashboard.png)

---

## 📁 Project Structure

```text
├── data/
│   ├── fact_sales.csv
│   ├── dim_customer.csv
│   ├── dim_product.csv
│   └── dim_date.csv
│
├── images/
│   └── dashboard.png
│
├── Ecommerce_ETL_Project.ipynb
├── ecommerce.db
├── Ecommerce_Dashboard.pbix
└── README.md
```

---

## 🎯 Skills Demonstrated

* Data Engineering
* ETL Pipeline Development
* Data Cleaning
* Data Transformation
* Data Modeling
* SQL
* SQLite
* Power BI Dashboard Development
* Business Intelligence
* Data Visualization

---

## 👤 Author

**Agneya PK**

LinkedIn: https://www.linkedin.com/in/agneyapk/
GitHub:  https://github.com/agneyapk
