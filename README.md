# Sales Insights - Data Analysis using Tableau and SQL

This project provides sales insights for an India-based hardware company. The analysis was performed using Tableau and SQL to uncover trends and provide data-driven business solutions.

### About Project

- Performed sales insights analysis for a hardware company based in India.
- Developed ETL mappings using SQL to extract data from unstructured sources and transformed it into a staging area for data cleaning.
- Designed a star schema data model within Tableau.
- Developed a Tableau dashboard to perform quantitative analysis and visualizations.
- Provided insights based on various parameters affecting company performance to support business decision-making.

## Technologies Used

- Advanced Excel: Used for initial data exploration and visualization.
- MySQL / SQL Server: Used for data storage, extraction, and transformation.
- Tableau / Power BI: Used for creating interactive dashboards and data modeling.
- Statistics: Applied statistical methods to interpret data trends.

## Technical Certifications and Background

- Data Visualization with Tableau
- Databases and SQL for Data Science
- Statistics for Data Science
- Data Visualization with Advanced Excel

## Project - India Based Hardware Company Sales Insights

### Problem Statements

The Sales Director requires visibility into the performance of the company across various Indian states to inform discount strategies and marketing efforts.

- Q1. Revenue breakdown by cities.
- Q2. Revenue breakdown by years and months.
- Q3. Top 5 customers by revenue and sales quantity.
- Q4. Top 5 products by revenue.
- Q5. Net Profit and Profit Margin by Market.

### Approach - Project Planning and Aims Grid

#### 1. Purpose
To unlock sales insights that were previously hidden from the sales team, supporting decision-making and automating manual data gathering processes.

#### 2. Stakeholders
- Sales Director
- I.T. Team
- Customer Service Team
- Data and Analytics Team

#### 3. End Result
An automated dashboard providing quick and current sales insights to support data-driven decision-making.

#### 4. Success Criteria
- Dashboards uncovering sales order insights with the latest available data.
- Sales team enabled to make better decisions, aiming for a 10% cost saving.
- Sales analysts saving 20% of their time by eliminating manual data gathering.

### Setup Process

Step 1: Download the database files (db_dump.sql or db_dump.xlsx).
Step 2: Import the data into MySQL and perform ETL (Extract, Transform, Load) as required.
Step 3: Use Tableau Public or Tableau Desktop to perform data analysis.
Step 4: Connect Tableau to the MySQL or Excel database.
Step 5: Save the analysis file in .twb or .twbx format.

## Data Analysis Using SQL

1. Show all customer records:
   SELECT * FROM customers;

2. Show total number of customers:
   SELECT count(*) FROM customers;

3. Show transactions for Chennai market (market code Mark001):
   SELECT * FROM transactions where market_code='Mark001';

4. Show distinct product codes sold in Chennai:
   SELECT distinct product_code FROM transactions where market_code='Mark001';

5. Show transactions where currency is US dollars:
   SELECT * from transactions where currency="USD";

6. Show transactions in 2020 joined by date table:
   SELECT transactions.*, date.* FROM transactions INNER JOIN date ON transactions.order_date=date.date where date.year=2020;

7. Show total revenue in year 2020:
   SELECT SUM(transactions.sales_amount) FROM transactions INNER JOIN date ON transactions.order_date=date.date where date.year=2020 and transactions.currency="INR\r" or transactions.currency="USD\r";

8. Show total revenue in year 2020, January:
   SELECT SUM(transactions.sales_amount) FROM transactions INNER JOIN date ON transactions.order_date=date.date where date.year=2020 and date.month_name="January" and (transactions.currency="INR\r" or transactions.currency="USD\r");

9. Show total revenue in year 2020 in Chennai:
   SELECT SUM(transactions.sales_amount) FROM transactions INNER JOIN date ON transactions.order_date=date.date where date.year=2020 and transactions.market_code="Mark001";

## Data Analysis Using Tableau

The analysis includes a Star Schema design to link dimension tables (customers, date, markets, products) with the fact table (transactions).

### Dashboard Features

- Revenue Analysis: Breakdown of sales performance by geography and time.
- Profit Analysis: Detailed view of net profit and profit margins across different markets.
- Performance Tracking: Identification of top-performing products and key customers.

## Project References

- Tableau Project Dashboard: Sales Insights Analysis
- MySQL Installation and Configuration
- OLTP and OLAP Database Concepts
- Star Schema: Fact Tables and Dimension Tables

## Related Analysis Projects

- Spotify Data Analysis using Python
- Statistics for Data Science using Python
- Python Libraries for Data Science

## Maintainer

### Mohit Shyam Amode
Data Analyst

Mohit is a Data Analyst with over 4 years of professional experience in dashboard development, SQL, and structured data analysis. He specializes in data visualization, query optimization, and translating complex operational requirements into actionable insights.

- Email: mohitshyamamode@gmail.com
- LinkedIn: linkedin.com/in/mohitamode
- Key Skills: Python, SQL, R, Tableau, Power BI, R Shiny, Streamlit