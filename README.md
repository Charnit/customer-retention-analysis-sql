# Customer Retention & Revenue Analysis (PostgreSQL)

## Project Overview
This project analyzes customer purchasing behavior for an online retail business using PostgreSQL.  
The goal was to understand **revenue trends, repeat customer behavior, and long-term retention** by transforming raw transactional data into analytics-ready tables.

The project follows an **end-to-end analytics workflow**:
- Raw data ingestion
- Data cleaning and transformation
- Business metric creation
- Customer retention (cohort) analysis

All analysis was performed using **SQL in PostgreSQL**, simulating real-world business analyst workflows.

## Business Questions
The analysis focuses on answering the following business questions:

1. How is revenue trending over time?
2. How many customers are purchasing each month?
3. What is the average order value (AOV)?
4. What percentage of customers return to make repeat purchases?
5. How does customer retention change over time after the first purchase?
6. Which customer cohorts show stronger or weaker long-term retention?

These questions are commonly used by business, product, and growth teams to evaluate customer health and revenue sustainability.

## Dataset
The dataset used for this project is the **Online Retail Dataset** from the UCI Machine Learning Repository.

It contains transactional data for an online retail business, including:
- Invoice number
- Product details
- Quantity and price
- Invoice date and time
- Customer ID
- Country

The raw dataset includes data quality issues commonly found in real-world systems, such as missing customer IDs, cancellations, and invalid transactions. These issues were intentionally handled during the data cleaning stage to reflect realistic analytics workflows.

## Data Model & Tables
The analysis was built using a clean, analytics-ready data model derived from raw transactional data.

### 1. raw_transactions
Stores the raw imported data from the source file with minimal modification.  
This table represents the **landing layer** of the data pipeline.

### 2. fact_sales
A cleaned fact table created from raw transactions:
- Removed cancellations and invalid transactions
- Filtered out records with missing customer IDs
- Added derived revenue fields
- Standardized date fields for analysis

This table serves as the **primary fact table** for all revenue and customer analysis.

### 3. monthly_kpis
An aggregated table created from the fact table to track:
- Monthly revenue
- Number of orders
- Active customers
- Average order value (AOV)

This table supports high-level business reporting and trend analysis.

### 4. customer_orders
Tracks the total number of orders per customer, enabling repeat customer analysis.

### 5. cohort_retention_final
A cohort-based retention table that measures customer retention over time:
- Cohorts are defined by the customer’s first purchase month
- Retention is calculated as a percentage of the original cohort size
- Used to analyze long-term customer behavior and churn

## SQL Techniques Used
This project demonstrates practical SQL techniques commonly used in business and data analytics roles:

- Data cleaning and filtering using `WHERE` clauses
- Creating analytics-ready tables using `CREATE TABLE AS`
- Aggregations with `GROUP BY` and `HAVING`
- Date transformations using `DATE_TRUNC`
- Calculating business KPIs such as revenue, AOV, and repeat customer rate
- Window-style cohort analysis using date arithmetic
- Percentage calculations and baseline normalization for retention analysis
- Structuring multi-step transformations using intermediate tables

All queries were written and executed in PostgreSQL.

## Key Insights & Recommendations

### Key Insights
- Revenue showed consistent growth over time, driven primarily by repeat customers rather than one-time purchases.
- Approximately **65% of customers returned to make more than one purchase**, indicating strong overall customer retention.
- Customer cohorts displayed predictable retention decay, with the largest drop occurring after the first purchase month.
- Later cohorts demonstrated slightly improved early retention, suggesting improvements in customer acquisition or onboarding quality.
- A small subset of customers contributed a disproportionate share of total revenue, highlighting revenue concentration.

### Recommendations
- Focus retention efforts on improving the **Month 1 experience**, where the largest customer drop-off occurs.
- Introduce targeted re-engagement campaigns for customers after their first purchase.
- Develop loyalty or bundling strategies for high-value repeat customers to maximize lifetime value.
- Monitor cohort retention trends regularly to detect early signs of churn or changes in customer behavior.

## How to Run This Project
1. Download the Online Retail dataset from the UCI Machine Learning Repository.
2. Load the raw CSV data into PostgreSQL.
3. Execute the SQL scripts in sequence to:
   - Clean and transform raw transactional data
   - Build analytics-ready fact and aggregate tables
   - Calculate customer retention cohorts and KPIs
4. Use the final tables (`monthly_kpis`, `fact_sales`, `cohort_retention_final`) for reporting or visualization in BI tools such as Power BI or Tableau.

All transformations and analysis are performed entirely in SQL.
