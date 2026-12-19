# 📊 RetailIQ – Retail Sales & Customer Intelligence

**An Interactive Retail Analytics Dashboard Using Microsoft Power BI**

## 📌 Project Overview

RetailIQ is a Business Intelligence and Data Visualization project developed using Microsoft Power BI to analyze large-scale retail transaction data and generate meaningful business insights.

The project focuses on understanding retail business performance through sales analysis, profitability tracking, customer activity, product performance, brand comparisons, and store contributions.

Using data cleaning, Star Schema modelling, DAX calculations, and interactive visualizations, RetailIQ transforms approximately **1 million retail transaction records** into an interactive dashboard that supports data-driven business decisions.

## 🎯 Problem Statement

Retail businesses generate large volumes of transactional data across products, customers, brands, stores, and time periods. However, analyzing raw sales figures alone does not provide a complete picture of business performance.

High sales revenue does not necessarily indicate higher profitability. Businesses must also evaluate costs, discounts, net sales, and profit margins to understand their financial performance.

RetailIQ addresses this challenge by providing a centralized dashboard to monitor financial KPIs, compare business performance, and identify important sales and profitability trends.

## ✨ Key Features

- **Sales Performance Analysis:** Monitor Gross Sales, Net Sales, Total Orders, and Quantity Sold.
- **Profitability Analysis:** Evaluate Gross Profit, Gross Profit Margin, and brand-wise profit contributions.
- **Product & Brand Analysis:** Identify top-performing products, compare brands, and analyze category-wise performance.
- **Customer Intelligence:** Examine customer activity, sales distribution by gender and age group, and customer contributions.
- **Store Analysis:** Compare sales and profitability contributions across different store locations.
- **Time-Based Analysis:** Explore monthly sales trends using fiscal-year and month filters.
- **Interactive Dashboards:** Use slicers, cross-filtering, tooltips, and drill-down functionality to explore business data dynamically.

## 📂 Dataset Overview

The project uses a large-scale retail sales dataset containing approximately **1,002,661 transaction records**, supported by six dimension tables.

| Table | Records | Purpose |
|---|---:|---|
| FactSales | 1,002,661 | Central transaction data |
| DimCustomer | 32,400 | Customer information |
| DimProduct | 1,719 | Product, brand, and category details |
| DimStore | 285 | Store and location information |
| DimDate | 1,461 | Date and fiscal-year information |
| DimPaymentMethod | 6 | Payment method details |
| DimOrderType | 4 | Order type information |

The dataset includes transaction details, product information, customer records, store locations, payment methods, order types, discounts, unit costs, and sales amounts.

## ⚙️ Data Cleaning & Preprocessing

Data preparation was performed using **Power Query Editor** in Power BI.

Key activities included:

- Inspecting dataset structure, columns, and data types.
- Checking for duplicate records and missing values.
- Standardizing text fields and correcting data types.
- Validating financial attributes such as Gross Sales, Net Sales, and COGS.
- Preparing fact and dimension tables for analytical modelling.

## 🏗️ Data Modelling – Star Schema

The project follows a **Star Schema architecture**, consisting of one central fact table (FactSales) connected to six dimension tables.

- FactSales stores transactional and financial information.
- DimCustomer provides customer-related attributes.
- DimProduct supports product, brand, and category analysis.
- DimStore enables geographical and store-level analysis.
- DimDate supports time-based analysis.
- DimPaymentMethod and DimOrderType provide payment and order-related information.

One-to-many relationships were established between the dimension tables and the central fact table to support consistent filtering and analytical calculations.

A separate `_Measures` table was also created to organize DAX calculations.

## 📐 DAX Measures & Business Metrics

DAX (Data Analysis Expressions) was used to develop reusable measures for financial and operational analysis.

| Measure | Purpose |
|---|---|
| Gross Sales | Total sales value before discounts |
| Net Sales | Sales value after discounts |
| Total COGS | Total cost of goods sold |
| Gross Profit | Net Sales minus COGS |
| Gross Profit Margin % | Gross Profit as a percentage of Net Sales |
| Total Orders | Distinct count of orders |
| Unique Customers Served | Distinct count of customers |
| Total Quantity Sold | Total units sold |
| Brand
