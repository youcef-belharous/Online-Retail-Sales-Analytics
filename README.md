# Online Retail Sales Analytics

## Project Overview

This project focuses on analyzing online retail sales data to identify business trends, evaluate product performance, and understand customer purchasing behavior.

The objective was to transform raw transactional data into meaningful business insights through data cleaning, analysis, and interactive visualization.

## Dataset

The project uses the **Online Retail Dataset** from the UCI Machine Learning Repository.

- Original dataset: 541,909 transactions
- Period: December 2010 – December 2011
- Business domain: Online Retail
- Data includes invoices, products, quantities, prices, customers, and countries.

## Tools & Technologies

- **Python** – Data processing and analysis
- **Pandas** – Data cleaning and transformation
- **Microsoft Power BI** – Interactive dashboard and data visualization
- **Microsoft Excel** – Data inspection
- **Jupyter Notebook / Google Colab** – Python development

## Project Workflow

### 1. Data Preparation

- Imported and inspected the original dataset.
- Handled missing values and reviewed transaction records.
- Created a Revenue column using Quantity × UnitPrice.
- Identified cancelled transactions and reviewed unusual values.
- Prepared a cleaned dataset for analysis.

### 2. Data Analysis

Analyzed the dataset to explore:

- Overall revenue performance.
- Monthly sales trends.
- Top-performing products.
- Revenue distribution by country.
- Customer purchasing behavior.
- Customer revenue segmentation.

### 3. Dashboard Development

Created an interactive Power BI dashboard containing:

- Total Revenue
- Total Orders
- Total Customers
- Monthly Revenue Trend
- Monthly Quantity Sold
- Revenue by Country
- Top 10 Products by Revenue
- Interactive Country and Date Range filters

## Dashboard Preview

![Online Retail Sales Analytics Dashboard](dashboard_overview.png)

## Key Results

Based on the prepared analytical dataset:

| KPI | Result |
|---|---:|
| Total Revenue | £10.11M |
| Total Orders | 21,901 |
| Total Customers | 4,337 |

*Revenue represents the sum of the Revenue field in the prepared dataset. It is not profit.*

## Repository Structure

```text
Online-Retail-Sales-Analytics/
│
├── Online_Retail_Analytics_Portfolio.pbix
├── online_retail_sales_analysis.ipynb
├── customer_analysis.csv
├── online_retail_clean.zip
├── dashboard_overview.png
└── README.md
```

## Skills Demonstrated

- Data Cleaning and Preparation
- Exploratory Data Analysis (EDA)
- Python Programming
- Data Transformation with Pandas
- Business Intelligence
- Data Visualization
- KPI Development
- Interactive Dashboard Design
- Customer and Sales Analysis

## Project Objective

This project demonstrates practical skills in Data Analytics and Business Intelligence by combining Python-based data preparation with Power BI reporting to support data-driven business decisions.
