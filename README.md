# Vendor Performance Analysis

## Project Overview

This project focuses on analyzing vendor performance using Python, database operations, exploratory data analysis, and Power BI.

The project follows an end-to-end data analytics workflow, starting with data ingestion and preparation, followed by exploratory analysis, vendor-level data summarization, performance analysis, and interactive business reporting.

## Project Objectives

* Analyze vendor performance using transactional and sales-related data
* Ingest and organize data for analytical use
* Perform exploratory data analysis to understand the dataset
* Generate vendor-level summary information
* Analyze and evaluate vendor performance
* Identify patterns and insights from vendor-related data
* Build an interactive Power BI report for business analysis
* Present the analysis through a structured performance report

## Project Structure

```text id="q7p4jx"
VENDOR-SYSTEM-ANALYSIS/
│
├── data/
│   └── Project datasets and supporting data
│
├── Exploratory Data Analysis.ipynb
│   └── Exploratory data analysis and data investigation
│
├── ingestion_db.py
│   └── Data ingestion and database operations
│
├── get_vendor_summary.py
│   └── Generation of vendor-level summary data
│
├── vendor_sales_summary.csv
│   └── Vendor sales summary dataset
│
├── Vendor Performance Analysis.ipynb
│   └── Detailed vendor performance analysis
│
├── vendor_performance.pbix
│   └── Interactive Power BI report
│
└── Vendor Performance Report.pdf
    └── Final vendor performance report
```

## Tools & Technologies

* Python
* Pandas
* Jupyter Notebook
* SQL / Database Operations
* Power BI
* Data Cleaning & Transformation
* Exploratory Data Analysis
* Data Visualization

## Project Workflow

### 1. Data Ingestion

The project begins by ingesting the available data and preparing it for further analysis using Python and database-related operations.

The `ingestion_db.py` script supports the data ingestion and database preparation process.

### 2. Exploratory Data Analysis

The `Exploratory Data Analysis.ipynb` notebook is used to explore the available data, understand its structure, examine patterns, and prepare the data for subsequent analysis.

### 3. Vendor Summary Generation

The `get_vendor_summary.py` script is used to generate vendor-level summary information.

The resulting `vendor_sales_summary.csv` file provides structured vendor summary data that can be used for further analysis.

### 4. Vendor Performance Analysis

The `Vendor Performance Analysis.ipynb` notebook performs detailed analysis of vendor performance using the prepared datasets and vendor-level summaries.

### 5. Power BI Reporting

The processed analytical data is used to create an interactive Power BI report in `vendor_performance.pbix`.

The dashboard provides a visual interface for exploring vendor performance and presenting analytical results.

### 6. Final Reporting

The `Vendor Performance Report.pdf` contains the final report generated from the project analysis and presents the results in a structured format.

## Key Deliverables

* Data ingestion and database preparation
* Exploratory Data Analysis notebook
* Vendor summary generation script
* Vendor sales summary dataset
* Vendor performance analysis notebook
* Interactive Power BI report
* Final vendor performance report

## Purpose

This project demonstrates an end-to-end data analytics workflow, from data ingestion and exploratory analysis to vendor-level analysis, business intelligence reporting, and final presentation of insights.

It showcases the use of Python, data processing, database operations, Jupyter Notebooks, and Power BI to transform raw data into structured analytical information and business reports.
