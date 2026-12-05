# Customer Shopping Behavior Analysis

An end-to-end data analytics project exploring retail shopping patterns, customer segments, and product performance across 3,900+ transactions (\$233K total revenue). 

The workflow covers raw data cleaning in Python, business problem-solving using MySQL, and building an interactive 3-page dashboard in Power BI.

---

## Tech Stack
* **Data Cleaning & Prep:** Python (Pandas, NumPy), Jupyter Notebook
* **Database & Analysis:** MySQL 
* **Data Visualization:** Microsoft Power BI

---

## Project Workflow

### 1. Data Cleaning (Python)
* Loaded the raw customer shopping dataset into Jupyter Notebook for initial inspection.
* Handled missing values, standardized column names, and fixed character encoding issues (such as BOM characters in headers).
* Created derived columns (e.g., age groups and purchase frequency buckets) and exported the cleaned dataset into a MySQL database.

### 2. Exploratory Data Analysis (MySQL)
Wrote 20 SQL queries to answer specific business questions around revenue, discounts, and retention:
* **Customer Segmentation:** Grouped buyers into *New*, *Returning*, and *Loyal* segments based on their previous purchase history using `CASE` statements and CTEs.
* **Product & Category Ranking:** Used `ROW_NUMBER()` and `RANK()` window functions to find the top 3 most-purchased items within each category and rank locations by revenue.
* **Discount & Subscription Impact:** Compared average order values between subscribers and non-subscribers, and tracked how seasonal discounts affect overall purchase volume.
* **Shipping & Payment Trends:** Evaluated customer preferences across shipping types (Standard, Express, Free Shipping) and payment methods.

### 3. Power BI Dashboard
Built a 3-page interactive report with dynamic filters for **Gender**, **Season**, and **Product Category**:

1. **Executive Overview:** Tracks high-level KPIs (\$233K Total Revenue, 99K Previous Purchases, \$59.76 Revenue Per Customer, and \$60 Average Purchase Amount) alongside regional, seasonal, and age-group breakdowns.
2. **Customer Intelligence:** Focuses on user behavior—comparing subscribers (27%) vs. non-subscribers (73%), purchase frequency curves, review rating distributions, and discount usage across categories.
3. **Product Intelligence:** Uses treemaps and bar charts to break down item-level revenue, product sizes, and fulfillment/payment method splits.

---

## Key Takeaways from the Data
* **Clothing dominates revenue:** Clothing brings in the highest share of total sales across all seasons, followed by Accessories.
* **Low subscription penetration:** 73% of the customer base consists of non-subscribers, pointing to a clear opportunity to introduce targeted membership perks for repeat buyers.
* **Consistent order values:** The average purchase amount stays steady around \$60 across different shipping tiers and age groups.

---

## Dashboard Preview


### Executive Overview
![Executive Overview](executive_overview_ss_dashbord_1.png).

### Customer Intelligence
![Customer Intelligence(customer_intelligence_ss_dashbord_2.png).

### Product Intelligence
![Product Intelligence](product_intelligencee_ss_dashbord_3.png).

---

## Repository Structure
```text
├── data/
│   └── customer_behavior_cleaned.csv
├── notebooks/
│   └── data_cleaning.ipynb
├── sql/
│   └── analysis_queries.sql
├── dashboard/
│   └── customer_shopping_behavior.pbix
├── images/
│   ├── executive_overview.png
│   ├── customer_intelligence.png
│   └── product_intelligence.png
└── README.md
```

---
