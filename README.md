# Data Warehose and Analytics Project

## 📌 Project Overview

This project demonstrates the design and development of a modern **Data Warehouse using Microsoft SQL Server**. It brings together sales data from two different source systems (ERP and CRM), transforms raw data into clean and structured information, and prepares it for analytical reporting and business intelligence.

The project follows the **Medallion Architecture (Bronze, Silver, and Gold layers)** to build a structured ETL pipeline and create a business-ready data model.

Through this project, I gained practical experience in SQL development, ETL processes, data cleaning, data integration, data modeling, and analytical SQL queries.

## 🎯 Project Objectives

- Design and build a modern data warehouse using SQL Server.
- Integrate data from CRM and ERP source systems.
- Develop ETL pipelines to extract, transform, and load data.
- Clean, standardize, and transform raw data.
- Implement the Bronze, Silver, and Gold architecture.
- Build a Star Schema using fact and dimension tables.
- Develop SQL queries to analyze customer behavior, product performance, and sales trends.

## 🏗️ Data Architecture

This project follows the Medallion Architecture, which consists of three layers:

![Data Architecture](02_docs/data_architecture.png)

### 1. Bronze Layer
- Stores raw data from CRM and ERP source systems.
- Loads data from CSV files into SQL Server.
- Preserves the original structure of the source data.

### 2. Silver Layer
- Performs data cleansing and standardization.
- Handles missing values, duplicates, and data inconsistencies.
- Integrates data from different source systems.
- Prepares clean and reliable data for analysis.

### 3. Gold Layer
- Contains business-ready data.
- Implements a Star Schema data model.
- Organizes data into fact and dimension tables.
- Supports analytical queries and reporting.

## 🛠️ Technologies & Tools

- **Microsoft SQL Server** – Database management and data warehousing.
- **SQL** – Data extraction, transformation, cleaning, and analysis.
- **SQL Server Management Studio (SSMS)** – Database development and management.
- **Git & GitHub** – Version control and project management.
- **Draw.io** – Data architecture and data model diagrams.

## 📂 Project Structure

```text
data-warehouse-project/
│
├── 00_setup/               # Setup instructions
│
├── 01_datasets/            # Source datasets
│   ├── source_crm/         # CRM data
│   └── source_erp/         # ERP data
│
├── 02_docs/                # Project documentation
│
├── 03_scripts/              # SQL scripts
│   ├── init_database.sql   # Database initialization
│   ├── bronze/             # Bronze layer scripts
│   ├── silver/             # Silver layer scripts
│   └── gold/               # Gold layer scripts
│
└── 04_tests/                # Data quality checks
```

## 🔄 ETL Process

The project implements an ETL workflow consisting of the following stages:

1. **Extract:** Import raw CSV files from CRM and ERP source systems.
2. **Transform:** Clean, standardize, validate, and integrate the data.
3. **Load:** Store transformed data in the appropriate warehouse layers.
4. **Model:** Build fact and dimension tables for analytical purposes.

## 📊 Data Modeling

The Gold Layer uses a Star Schema to organize business data into fact and dimension tables.

The model includes:

- **Dimension Tables:**
  - Customer Dimension
  - Product Dimension

- **Fact Table:**
  - Sales Fact

This structure simplifies analytical queries and enables efficient reporting.

## 📈 Key Analysis Areas

The data warehouse supports analysis in three major business areas:

**Customer Analysis**
- Understand customer behavior.
- Analyze customer demographics and purchasing patterns.

**Product Analysis**
- Evaluate product performance.
- Identify product categories and product trends.

**Sales Analysis**
- Analyze sales performance.
- Identify sales trends and patterns.
- Generate business insights using SQL queries.

## 🚀 What I Learned

Working on this project helped me develop practical skills in:

- Designing a modern data warehouse architecture.
- Working with relational databases using SQL Server.
- Developing ETL pipelines and stored procedures.
- Cleaning and transforming raw datasets.
- Integrating data from multiple source systems.
- Building fact and dimension tables.
- Implementing Star Schema data modeling.
- Performing data quality checks.
- Writing SQL queries for business analysis.
- Using Git and GitHub for version control.

## 📚 Learning Resources & Acknowledgment

This project was built as a hands-on learning exercise inspired by the **Data Warehouse and Analytics Project by Data With Baraa**.

Special thanks to **Data With Baraa** for providing the educational resources and project guidance that helped me understand and implement modern data warehousing concepts.

Original project repository:
https://github.com/DataWithBaraa/sql-data-warehouse-project

Original YouTube tutorial:
https://youtu.be/9GVqKuTVANE

## 👨‍💻 About Me

I am a technology enthusiast passionate about Machine Learning, Data Science, Artificial Intelligence, and Data Engineering. I enjoy exploring complex problems, experimenting with data-driven solutions, and building practical projects that combine analytical thinking with technical implementation.

My interests include developing Machine Learning models, working with data pipelines, exploring AI-driven applications, and understanding how emerging technologies can solve real-world problems.

I am continuously learning and expanding my technical skills through hands-on projects, experimentation, and research. I am particularly interested in opportunities in Machine Learning Engineering, AI/ML Research & Development (R&D), and Data Science, where I can contribute to innovative solutions while continuing to grow as an engineer.

Always curious, continuously learning, and building with purpose.

This project is part of my journey toward developing practical skills in data analytics and data engineering.

**Thank you for visiting my repository!** ⭐
