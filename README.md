# E-Commerce Sales Analysis 

An end-to-end data analytics project transforming raw e-commerce transaction data into business insights using **Python (Jupyter Notebook)**, **SQL Server**, and **Power BI**.

![E-Commerce Sales Analysis Dashboard](image_a86610.png)

---

## 📌 Project Overview

This project follows a complete analytics pipeline:
1. **Data Cleaning & Feature Engineering (Python / Jupyter Notebook):** Cleaned raw Excel data (`524` rows), handled missing values, standardized text and numeric fields, derived `Sales`, `Net_amount`, `Profit`, `Month`, `Year`, and `weekday`, and loaded the cleaned dataset into SQL Server.
2. **Exploratory Analysis (SQL Server):** Queried key business metrics including total orders, total sales, top products, monthly trends, profitable products, payment mode distribution, and cancelled orders.
3. **Interactive Visualization (Power BI):** Built an interactive dashboard featuring KPI cards, sales trends by month and weekday, category and product performance, city-level sales treemap, payment mode share, and interactive slicers (Month, City, Payment Mode).

---

## 📊 Key Dashboard Metrics

| Metric | Value | Notes |
| :--- | :--- | :--- |
| **Total Orders** | `327` | Valid dated orders (filtered from `380` cleaned rows) |
| **Total Sales** | `3.27M` | Sum of `Net_amount` after discounts |
| **Total Profit** | `653.48K` | Based on an assumed `20%` profit margin |
| **Average Order Value (AOV)** | `9.99K` | `Total Sales / Total Orders` |

> **Reconciliation Note:** The raw dataset contains **524** rows. After deduplication, email validation, and removing invalid quantities (`Qty <= 0`), **380** rows were loaded into SQL Server. The Power BI dashboard filters out records with missing `Order_Date` values (preventing blank buckets in time-series charts), resulting in **327** valid dated orders.

---

## 🛠️ Tech Stack

* **Python (Pandas, NumPy, SQLAlchemy, pyodbc):** Data cleaning, transformation, and database loading
* **Microsoft SQL Server:** Relational storage and SQL querying
* **Power BI:** Data modeling, DAX measures, and interactive dashboarding

---

## 📂 Repository Structure

```text
├── E-commerce.ipynb                # Data cleaning & SQL Server ETL pipeline
├── E-commerce_data_analysis.sql    # SQL queries for business KPIs
├── image_a86610.png                # Dashboard screenshot
└── README.md                       # Project documentation
```

---

## 🧹 Data Cleaning & Feature Engineering (`E-commerce.ipynb`)

Key preprocessing steps performed in pandas:
* Removed duplicate records and standardized placeholder nulls (`'NULL'`, `'N/A'`, `' '`).
* Trimmed whitespace and converted `Customer_Name`, `City`, `Category`, and `State` to Proper Case.
* Filtered out invalid email records lacking `'@'`.
* Parsed `Order_Date` and `Delivery_Date` to datetime format.
* Coerced `Qty`, `Unit_Price`, and `Discount` to numeric types and removed rows where `Qty <= 0`.
* Imputed missing `Discount` with `0`, missing `Phone` with `'Unknown'`, and missing `Unit_Price` using the **median price per Product**.
* Engineered derived columns:
  * `Sales = Qty * Unit_Price`
  * `Net_amount = Sales * (1 - Discount / 100)`
  * `Profit = 0.20 * Net_amount` *(assumed 20% margin)*
  * `Month`, `Year`, and `weekday` extracted from `Order_Date`.
* Exported cleaned data to `clean_E-commerce_file.csv` and loaded it into SQL Server database `E-commerce_data_analysis` (table: `[E-commerce]`).

---

## 🔍 SQL Analysis Highlights (`E-commerce_data_analysis.sql`)

* **Total Orders & Total Sales:** Overall order volume and net revenue aggregation.
* **Top Products & Highest Profit Products:** Ranked products by `SUM(Net_amount)` and `SUM(Profit)`.
* **Monthly Sales:** Grouped revenue by `Month` to identify peak periods.
* **Payment Mode Distribution:** Counted order volume across `NetBanking`, `COD`, `Wallet`, `UPI`, and `Card`.
* **Cancelled Orders:** Filtered `Order_Status = 'cancelled'` to measure order cancellations.

---

## 📈 Key Visual Insights

* **Peak Months:** **May** and **February** generated the highest sales volumes, while **March** saw a noticeable dip.
* **Top Category:** **Electronics** led all categories, followed by **Fashion**, **Furniture**, and **Home**.
* **Top Products:** **Mouse** (`667.09K`), **Laptop** (`619.72K`), and **Chair** (`605.55K`) drove the largest share of net revenue.
* **Top Cities:** **Pune** (`747.22K`) and **Bengaluru** (`717.71K`) were the highest-performing cities.
* **Payment Modes:** Sales were well distributed across **NetBanking** (`22%`), **COD** (`21%`), **Wallet** (`20%`), **UPI** (`19%`), and **Card** (`17%`).

---

## ⚠️ Known Data Quality Notes & Future Improvements

* **Date Parsing:** Raw dates follow `DD-MM-YYYY`; adding `dayfirst=True` in `pd.to_datetime()` will prevent swapped month/day parsing and reduce inverted dates (`Delivery_Date < Order_Date`).
* **Missing Keys:** `6` rows in the cleaned table had missing `Order_ID` values and `47` had missing `Order_Date` values—filtering these upstream in SQL via a `VIEW` will keep SQL and Power BI KPIs 100% aligned.
* **Next Steps:** Add a dedicated `Month_Number` column for chronological sorting, label the `20%` profit assumption directly on the dashboard tooltip, and include a SQL query using CTEs/window functions for running totals.
