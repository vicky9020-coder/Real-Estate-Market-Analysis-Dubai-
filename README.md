# Dubai Real Estate Market Analysis

This project analyzes Dubai real estate sales data from the **Dubai Land Department (DLD)** to understand market activity, property prices, sales trends, and the performance of different areas across Dubai.

I worked with transaction data from **2024 to September 2026**, using **Python and SQL** for the analysis and **Tableau** to build an interactive dashboard.

## Project Overview

The original dataset contained around **1.78 million real estate transaction records**.

After combining the datasets, selecting the required period, cleaning the data, and filtering for sales transactions, the final dataset contained **510,488 property sales**.

The analysis focuses on:

- Monthly transaction and sales value trends
- Residential apartment price trends
- Off-plan vs existing property sales
- Top areas by apartment sales
- Top areas by apartment price
- Year-over-year market growth

## Tools

- Python (Pandas)
- SQL (SQLite)
- Tableau Public
- Kaggle Notebook
- GitHub

## What I Did

I first used Python to combine and clean the raw DLD transaction data. This included checking missing values and duplicates, investigating unusual transaction values, standardizing fields, converting dates, and creating additional features such as year, month, price per square foot, and property area in square feet.

I then loaded the cleaned dataset into SQLite and used SQL queries to analyze transaction volumes, total sales value, property types, areas, off-plan vs existing properties, and year-over-year market performance.

Finally, I prepared summarized datasets for Tableau and built an interactive dashboard where the user can switch between different market analyses.

## Key Findings

- The cleaned dataset contains **510,488 sales transactions** with a combined value of approximately **AED 1.56 trillion**.
- From Jan 1 to Sep 10, transaction volume increased by around **22.7% from 2024 to 2025**, while sales value increased by approximately **34.4%**.
- **Off-plan properties accounted for around 63% of transactions**, showing strong demand for new developments.
- Existing properties had fewer transactions but generated a higher overall sales value and a higher average transaction value.
- **Business Bay** recorded approximately **AED 91 billion** in total sales value, making it one of the leading areas in the analysis.

> **Note:** 2026 data is year-to-date through September 10, 2026. September 2026 is a partial month, so it should not be treated as a complete monthly comparison.

## Tableau Dashboard

The interactive dashboard includes market activity, sales value trends, apartment price trends, off-plan vs existing sales, top areas, and YoY market growth.

**[View Interactive Tableau Dashboard](https://public.tableau.com/app/profile/mohamed.rifkhan7741/viz/DubaiRealEstateMarketAnalyticsDashboard/Dashboard1?publish=yes)**

## Project Files

`dubai_real_estate_market_analysis.ipynb`  
Python data cleaning, exploratory analysis, SQL analysis, and preparation of Tableau datasets.

`Dubai Real Estate Market Analytics Dashboard.twbx`  
Tableau workbook containing the final interactive dashboard.

## Data Source

Dubai Land Department (DLD) Real Estate Transactions Open Data.
