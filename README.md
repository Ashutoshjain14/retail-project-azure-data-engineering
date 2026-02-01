# End-to-End Azure Data Engineering Project

## 📌 Project Overview
This project demonstrates a **production-style end-to-end Azure Data Engineering pipeline** designed and implemented to reflect real-world data engineering practices, with a strong focus on scalability, reusability, and analytics readiness.

The solution ingests data from **multiple heterogeneous sources**, processes it using a **medallion architecture (Bronze → Silver → Gold)**, and serves curated data directly to **Power BI** via **Azure Databricks**.

---

## 🏗️ Architecture Overview

**Data Sources → Ingestion → Storage → Transformation → Analytics**

1. **Source Systems**
   - JSON file hosted in a GitHub repository
   - Three relational tables stored in Azure SQL Database

2. **Ingestion Layer**
   - Azure Data Factory (ADF)
   - Parameterized pipelines for reusability and scalability

3. **Storage Layer**
   - Azure Data Lake Storage Gen2 (ADLS)
   - Parquet format
   - Container-based medallion architecture

4. **Transformation Layer**
   - Azure Databricks (PySpark)
   - Business logic, cleansing, and modeling

5. **Serving & Analytics Layer**
   - Gold tables created and managed in Databricks
   - Power BI connected directly to Databricks for reporting

---

## 📂 Medallion Architecture

### 🟤 Bronze Layer (Raw)
- Stores ingested data **as-is**
- Parquet format for optimized storage and performance
- One-to-one mapping with source systems

**Contents:**
- JSON data from GitHub
- Tables from Azure SQL Database

---

### ⚪ Silver Layer (Transformed)
- Data cleansing and standardization
- Type casting and column normalization
- Removal of duplicates and invalid records

**Processing done in:** Azure Databricks (PySpark)

---

### 🟡 Gold Layer (Curated / Business-Ready)
- Aggregated and analytics-ready datasets
- Business logic applied
- Optimized for reporting and BI consumption

**Storage:**
- Gold tables written back to ADLS Gen2 (Gold container)
- Tables registered and managed directly within Databricks

---

## 🔄 Data Ingestion Details

### GitHub JSON Source
- JSON file hosted in a public GitHub repository
- Ingested using **ADF Copy Activity**
- Pipeline parameterized to allow easy source changes

### Azure SQL Database Source
- Three relational tables
- Parameterized dataset and pipeline
- Supports scalable ingestion of additional tables with minimal changes

### Output Format
- All ingested data stored in **Parquet** format
- Written to **Bronze container** in ADLS Gen2

---

## ⚙️ Azure Data Factory Design

- Fully parameterized pipelines
- Reusable datasets and linked services
- Supports multiple source systems
- Designed with scalability and maintainability in mind

---

## 🧠 Databricks Transformations

- PySpark-based transformations
- Schema enforcement and data quality handling
- Business transformations applied in notebooks
- Separation of concerns between Silver and Gold logic

**Gold tables** are created and managed directly in Databricks and stored in the Gold container.

---

## 📊 Power BI Integration

- Power BI connected **directly to Azure Databricks**
- No intermediate Synapse or SQL layer
- Reports built using curated Gold tables
- Optimized for analytics and visualization performance

---

## 🛠️ Tech Stack

- Azure Data Factory
- Azure Data Lake Storage Gen2
- Azure Databricks (PySpark)
- Azure SQL Database
- Power BI
- GitHub (source control for JSON data)

---

## 🎯 Key Learnings & Highlights

- Designing parameterized and reusable ADF pipelines
- Implementing a production-style medallion architecture
- Handling multiple data sources in a single pipeline
- Performing scalable transformations using Databricks
- Serving BI directly from Databricks Gold layer

---

## 🚀 Future Enhancements

- Add pipeline monitoring and alerting
- Implement incremental data loading
- Introduce data quality checks
- Add CI/CD for ADF and Databricks
- Implement Unity Catalog for governance

---



## 👤 Author

**Ashutosh Jain**  
Azure Data Engineering Enthusiast

