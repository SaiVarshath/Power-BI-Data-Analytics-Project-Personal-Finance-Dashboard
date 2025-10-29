# 📊 Power BI Data Analytics Project: Personal Finance Dashboard

This repository contains the resources for building a **Power BI Dashboard** designed for **Personal Finance and Budget Management**. The project demonstrates how to track income, expenses, savings, and net worth, helping users gain financial discipline and meet their savings goals.


***

## ✨ Project Goal & Learning Outcomes

The primary objective is to transform raw monthly financial data (from an Excel file) into an interactive, insightful Power BI dashboard.

### Key Learning Outcomes:
* **Power BI Data Import and Transformation:** Using Power Query to unpivot data for efficient analysis.
* **DAX Measures:** Writing **DAX formulas** (including `CALCULATE` and `DATEADD`) to create key metrics like **Total Income**, **Expense Percentage**, **Savings Percentage**, and **Cumulative Net Worth**.
* **Financial Literacy:** Applying a "Pay Yourself First" mindset by prioritizing **Income → Savings → Expense** in the data visualization.
* **Advanced Visualization:** Implementing **Tooltips** to display additional context, such as the cumulative net worth trend or the monthly Income vs. Expense chart, without cluttering the main dashboard.
* **Target Tracking:** Creating a **Savings Target** line to compare actual savings performance against a financial goal.

***

## ⚙️ Technical Stack & Implementation

| Category | Tool / Concept | Description |
| :--- | :--- | :--- |
| **Data Source** | **Excel File** | Simple, user-managed file for recording monthly Income, Expense, and Savings line items. |
| **Visualization Tool** | **Power BI Desktop** | The primary tool used for data modeling, DAX calculation, and dashboard design. |
| **Data Modeling** | **Power Query** | Used to unpivot the monthly columns into a single `Date` column and perform initial data type conversions. |
| **Custom Sorting** | **Disconnected Table** | A small, manually created table in Power BI used to define a custom sort order (e.g., Income first, then Savings, then Expense) for tables and visuals. |

***

## 📈 Dashboard Key Views & Insights

The final dashboard is structured to answer critical personal finance questions:

### 1. Key Performance Indicators (KPIs)
A prominent section featuring four core metrics, split into:
* **Current Selection:** KPIs (Net Worth, Income, Savings %, Expense %) reflecting the selected Year/Month.
* **All-Time:** Static KPIs showing overall performance for the entire dataset, providing context for comparison.

### 2. Income, Savings, and Expense Breakdown
* **Expense Allocation:** A **Bar Chart** visualizing how total spending is allocated across categories (e.g., Rent, EMI, Shopping). (A bar chart is recommended over a pie chart for better comparison of closely-valued components).
* **Savings Pattern:** A chart showing the breakdown of savings into categories (e.g., Mutual Funds, Fixed Deposit, Emergency Fund).

### 3. Financial Health Trend
* A **Line Chart** that plots **Income Change (Month-over-Month) Percentage**, **Expense Percentage**, and **Savings Percentage** over time.
* **Goal Tracking:** Includes a fixed line representing the **Savings Target** (e.g., 25%), allowing the user to quickly identify months where the goal was missed.

### 4. Detail Statement (P&L View)
* A **Matrix Table** providing a detailed, drill-down view of all absolute financial numbers (Income, Savings, Expense) by category, month, and year.

### 5. Tooltips (Advanced Insights)
* **Cumulative Net Worth:** Hovering over the Net Worth KPI reveals a time-series line chart showing the continuous growth (or decline) of the user's total net worth.
* **Spending/Saving Trend:** Hovering over the Expense and Savings breakdown charts reveals a trend line for that specific component (e.g., how "EMI" spending has changed over the years).
