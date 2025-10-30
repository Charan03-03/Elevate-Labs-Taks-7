# 📊 Task 7: Basic Sales Summary using Python & SQLite

## 🎯 Objective
The primary goal of this project was to demonstrate the integration of **SQL querying within a Python environment** to perform basic **sales trend analysis** and generate a simple business report. This task showcases proficiency in data connection, aggregation, and visualization using Python's core data stack.

## 🛠️ Tools & Technologies
* **Language:** Python
* **Database:** SQLite (using the built-in `sqlite3` library)
* **Data Manipulation:** Pandas
* **Visualization:** Matplotlib
* **Environment:** VS Code (or Jupyter Notebook)

***

## 📁 Project Components
The final submission includes the following key files:

| File Name | Description |
| :--- | :--- |
| `task_7_sales_summary.py` | The main Python script containing the database setup, SQL query execution, and reporting logic. |
| `sales_data.db` | The small SQLite database file created by the script, containing the mock `sales` table. |
| `sales_summary_chart.png` | The generated bar chart visualizing the total revenue by product (the visual deliverable). |
| `README.md` | This file, summarizing the project. |

***

## 🚀 Execution and Analysis

### 1. Database Setup
The script first creates the `sales_data.db` file and populates a mock `sales` table with transactional data.

### 2. Core SQL Analysis
The following SQL query was executed directly within Python using `pandas.read_sql_query()` to calculate the summary metrics:

```sql
SELECT
    product,
    SUM(quantity) AS total_qty_sold,
    SUM(quantity * price) AS total_revenue
FROM
    sales
GROUP BY
    product
ORDER BY
    total_revenue DESC;
