# ☕ Coffee Sales Analysis with SQL

## Project Overview

This project analyzes transactional coffee sales data using SQL and Python.
The objective is to explore sales performance, identify trends over time, and understand customer behavior based on product sales, transaction volume, and payment methods.

The analysis focuses on transforming raw transactional data into business insights using SQL queries executed in SQLite within a Python environment.

---

## Dataset Description

The dataset contains coffee sales transactions where each row represents a single purchase.

**Columns included in the dataset:**

| Column      | Description                     |
| ----------- | ------------------------------- |
| date        | Date of the transaction         |
| datetime    | Timestamp of the transaction    |
| coffee_name | Name of the coffee product sold |
| money       | Amount of the transaction       |
| cash_type   | Payment method (card or cash)   |

The dataset covers sales activity from **March 2024 to March 2025**.

---

## Tools Used

* Python
* Pandas
* SQLite
* SQL
* Jupyter Notebook

---

## Data Cleaning

Before performing the analysis, several data preparation steps were performed:

* Verified dataset structure and column names
* Converted date columns into datetime format
* Checked for duplicate transactions using SQL
* Ensured the dataset was correctly loaded into the SQLite database

Example duplicate detection query:

```sql
SELECT
    datetime,
    COUNT(*) AS duplicates
FROM coffee_sales
GROUP BY datetime
HAVING COUNT(*) > 1;
```

No significant duplicate issues were found.

---

## Methodology

The analysis was structured in several steps:

1. Load and inspect the dataset using Pandas
2. Convert the dataset into a SQLite database
3. Perform exploratory SQL queries
4. Aggregate sales metrics
5. Analyze patterns in sales, products, and payment behavior
6. Extract business insights

Key metrics calculated include:

* Total Sales
* Number of Transactions
* Average Ticket
* Monthly Growth
* Product Performance
* Payment Method Distribution

---

## SQL Analysis

Several SQL queries were used to explore the dataset.

### Monthly Sales Performance

```sql
SELECT
    strftime('%Y-%m', date) AS month,
    SUM(money) AS total_sales,
    COUNT(*) AS number_sales,
    ROUND(SUM(money) / COUNT(*),2) AS avg_ticket
FROM coffee_sales
GROUP BY strftime('%Y-%m', date)
ORDER BY month;
```

---

### Sales by Product

```sql
SELECT
    coffee_name AS product,
    SUM(money) AS total_sales,
    COUNT(*) AS number_sales
FROM coffee_sales
GROUP BY coffee_name
ORDER BY total_sales DESC;
```

---

### Sales by Hour

```sql
SELECT
    strftime('%H', time) AS hour,
    SUM(money) AS total_sales,
    COUNT(*) AS number_sales
FROM coffee_sales
GROUP BY strftime('%H', time)
ORDER BY hour;
```

---

### Sales by Payment Method

```sql
SELECT
    cash_type AS payment_method,
    SUM(money) AS total_sales,
    COUNT(*) AS number_sales
FROM coffee_sales
GROUP BY cash_type
ORDER BY total_sales DESC;
```

---

## Key Results

* Sales show a **fluctuating trend** throughout the analyzed period.
* **October 2024** recorded the highest sales revenue and transaction count.
* **February 2025** experienced the strongest month-over-month growth.
* Card payments dominate the transactions, accounting for **more than 97% of total sales**.

---

## Insights

### Sales Trend

Sales fluctuate significantly across the months, with peaks followed by notable declines. This pattern suggests possible seasonal demand variations or external factors influencing purchasing behavior.

### Customer Payment Behavior

Customers overwhelmingly prefer **card payments**, which represent the vast majority of transactions and total revenue.

### Product Performance

A small number of coffee products generate the majority of sales revenue, indicating key items that drive overall business performance.

---

## Future Improvements

Potential extensions of this project include:

* Creating visual dashboards using Power BI
* Performing deeper time analysis (day of week trends)
* Identifying top-performing days
* Conducting product profitability analysis
* Applying forecasting models for sales prediction

---

## Project Structure

```
coffee-sales-sql-analysis
│
├── coffee_sales_1.csv
├── coffee_sales_analysis.ipynb
└── README.md
```

---

## Author

Manuel Garcia
Data Analysis Portfolio Project
