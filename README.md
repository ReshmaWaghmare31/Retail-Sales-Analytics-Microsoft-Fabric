# Retail-Sales-Analytics-Microsoft-Fabric

Project Overview

This project focuses on developing an end-to-end Retail Sales Analytics solution using Microsoft Fabric. The objective is to analyze retail business data, including sales, products, customers, stores, inventory, and returns, to generate meaningful business insights and support data-driven decision-making.

The project uses Microsoft Fabric Lakehouse, Data Pipelines, and Dataflow Gen2 for data ingestion, storage, cleaning, and transformation. Power BI is used to create interactive dashboards for business analysis.

Technologies Used:
Microsoft Fabric
OneLake
Fabric Lakehouse
Data Pipeline
Dataflow Gen2
Power Query
Power BI
DAX

Project Architecture:

The project follows the Medallion Architecture approach:
Data Sources → Data Pipeline / Dataflow Gen2 → OneLake / Lakehouse → Bronze → Silver → Gold → Power BI Dashboard

Data Sources:
The project uses retail sample datasets in CSV and Excel formats.

Sales Data
Product Data
Customer Data
Store Data
Inventory Data
Returns Data

Project Implementation:

1. Data Ingestion
Created Data Pipelines in Microsoft Fabric to ingest retail data from CSV and Excel files.
Loaded source data into Microsoft Fabric Lakehouse.
Used OneLake for centralized data storage.

2. Lakehouse Implementation
Created a Fabric Lakehouse to store and manage retail datasets.
Organized data using Bronze, Silver, and Gold layers.
Maintained raw, cleaned, and business-ready datasets.

3. Data Transformation Using Dataflow Gen2
Used Dataflow Gen2 and Power Query for data cleaning and transformation.
Removed duplicate records.
Handled missing and null values.
Changed data types and standardized column names.
Filtered and prepared data for reporting.

4. Medallion Architecture:

Bronze Layer:
Stores raw data received from source systems.
Maintains the original source data.

Silver Layer:
Stores cleaned and transformed data.
Handles duplicates, null values, and data inconsistencies.

Gold Layer:
Stores business-ready datasets.
Prepares data for Power BI reporting and analysis.

5. Power BI Dashboard
Developed interactive dashboards to analyze:

Total Sales and Revenue
Total Orders
Product Performance
Customer Analysis
Store Performance
Monthly Sales Trends
Inventory Analysis
Returns Analysis
Business Objectives

Analyze overall retail sales performance.
Identify top-performing products and stores.
Understand customer purchasing patterns.
Monitor monthly sales trends.
Analyze inventory and product returns.
Support business decisions through interactive reports.

Key Learning Outcomes:

Hands-on experience with Microsoft Fabric.
Understanding of OneLake and Lakehouse architecture.
Working with Fabric Data Pipelines.
Data ingestion and transformation using Dataflow Gen2.
Understanding of Medallion Architecture.
Data visualization and reporting using Power BI.

Project Outcome:

Successfully developed a Retail Sales Analytics solution using Microsoft Fabric to integrate, transform, and analyze retail business data and present meaningful insights through interactive Power BI dashboards.

<img width="956" height="392" alt="image" src="https://github.com/user-attachments/assets/4681ec09-456c-4d8f-bd21-5937391b48e8" />

<img width="539" height="305" alt="image" src="https://github.com/user-attachments/assets/88a2c45c-e370-42d8-ba50-6aa23e906121" />

