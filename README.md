# 🚗 Car Sales Dashboard: End-to-End Business Intelligence Project

![PowerBI](https://img.shields.io/badge/Power--BI-Analytics-orange.svg)
![PowerQuery](https://img.shields.io/badge/Power--Query-ETL-blue.svg)
![DAX](https://img.shields.io/badge/DAX-Calculations-green.svg)
![Data-Size](https://img.shields.io/badge/Data--Size-~13K%20Rows-success.svg)

##  Project Overview
This project delivers a robust, end-to-end Business Intelligence solution designed for a US-based car dealership giant. Analyzing approximately **13,000 car sales transactions** spanning across 2022 and 2023, this dynamic Power BI dashboard tracks critical sales metrics, year-over-year growth, and customer preferences to drive data-backed strategic decisions.

---

##  Business Objectives & KPIs
The primary goal is to provide the management team with a 360-degree view of their sales performance and identify growth opportunities. Key metrics tracked include:
* **Year-to-Date (YTD) Sales:** Total revenue generated in the current year ($371M achieved, marking a **+23.6% growth**).
* **Month-to-Date (MTD) Sales:** Short-term tracking for monthly targets.
* **Year-over-Year (YoY) Growth:** Comparative analysis to baseline current performance against the previous year.
* **Average Price Variance:** Deep-dive into pricing differences across various models and body styles.

---

##  Tech Stack & Methods
* **BI Tool:** Microsoft Power BI
* **ETL & Data Modeling:** Power Query (Data cleaning, schema mapping, column merges, and generating a custom **Calendar Table** for advanced time intelligence).
* **Calculations:** Advanced DAX (Data Analysis Expressions) for complex time intelligence formulas and KPI generation.

---

##  Key Features & Dashboard Pages

### 1. Executive Summary & KPIs
* Flashy KPI cards tracking **YTD Sales ($371M)**, **MTD Sales**, and **YoY Growth (+23.6%)**.
* Clear indicators showing whether the company is meeting its revenue and sales volume targets compared to the previous period.

### 2. Interactive Sales Trends & Distributions
* **Trend Analysis:** Visualizing sales progress over time to identify peak buying seasons.
* **Customer Preferences:** Interactive pie charts analyzing sales distribution by car colors, body styles (SUV, Sedan, Hatchback, etc.), and engine types.

### 3. Geographical & Brand Performance
* **Interactive US Map:** Geographical bubble map showing sales density across different US states and regions.
* **Top Brands Grid:** Ranking table/bar chart showing which car manufacturers and models are generating the most revenue and higher profit margins.

---

##  Repository Structure
```text
├── Data/
│   └── Car_Sales_Dataset.csv        # The raw dataset (~13K records)
├── Dashboards/
│   └── Car_Sales_Dashboard.pbix     # The main Power BI project file
├── Screenshots/
│   └── dashboard_preview.png        # Screenshot of the dynamic dashboard
└── README.md                        # Project documentation
