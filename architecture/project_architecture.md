## Project Overview

This project simulates a real-world Azure Data Engineering solution for an e-commerce company. The objective is to build an end-to-end data platform capable of ingesting, processing, transforming, storing, and visualizing business data using Azure technologies.

---

# Business Problem

The company generates large amounts of data from:

- Customers
- Orders
- Products
- Payments
- Reviews

Business users need reliable reporting and analytics to answer questions such as:

- What is the total revenue?
- What are the top-selling products?
- Who are the most valuable customers?
- How do sales evolve over time?
- Which regions generate the most revenue?

To support these requirements, a scalable data platform is needed.

---

# Project Goals

The solution will:

- Ingest raw e-commerce data.
- Store data in Azure Data Lake Storage Gen2.
- Apply data quality checks and transformations.
- Implement a Medallion Architecture (Bronze, Silver, Gold).
- Build a Star Schema Data Warehouse.
- Load curated data into Azure SQL Database.
- Create business dashboards using Power BI.

---

# Source Dataset

Dataset:

Brazilian E-Commerce Public Dataset by Olist

Source:

https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce

Main Files:

- olist_customers_dataset.csv
- olist_orders_dataset.csv
- olist_order_items_dataset.csv
- olist_order_payments_dataset.csv
- olist_order_reviews_dataset.csv
- olist_products_dataset.csv
- olist_sellers_dataset.csv
- olist_geolocation_dataset.csv

---

# Solution Architecture

Raw Data
→ Azure Data Lake Storage Gen2 (Bronze)
→ Azure Databricks (Silver Processing)
→ Azure Databricks (Gold Transformation)
→ Azure SQL Database
→ Power BI Dashboards

---

# Technologies Used

## Cloud

- Microsoft Azure

## Storage

- Azure Data Lake Storage Gen2

## Data Integration

- Azure Data Factory

## Data Processing

- Azure Databricks
- PySpark

## Data Warehouse

- Azure SQL Database

## Analytics

- Power BI

## Version Control

- GitHub

---

# Medallion Architecture

## Bronze Layer

Purpose:

Store raw data exactly as received from source systems.

Characteristics:

- No transformations
- Historical retention
- Source of truth

---

## Silver Layer

Purpose:

Store clean and validated data.

Transformations:

- Remove duplicates
- Handle null values
- Validate data types
- Standardize formats

---

## Gold Layer

Purpose:

Store business-ready analytical datasets.

Tables:

- DimCustomer
- DimProduct
- DimSeller
- DimDate
- FactSales

---

# Data Warehouse Design

The final warehouse follows a Star Schema model.

## Dimension Tables

- DimCustomer
- DimProduct
- DimSeller
- DimDate

## Fact Tables

- FactSales

---

# Expected Deliverables

- Azure Resource Group
- Azure Data Lake Storage Gen2
- Azure Data Factory Pipelines
- Azure Databricks Notebooks
- Star Schema Data Warehouse
- Power BI Dashboards
- GitHub Repository Documentation

---

# Project Status

Current Phase:

Project Planning and Architecture Design

Next Phase:

Azure Environment Setup and Data Lake Implementation
