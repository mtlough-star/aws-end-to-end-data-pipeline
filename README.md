# 🚀 AWS End-to-End Data Engineering Pipeline

> A production-style, serverless data engineering project built on AWS that ingests raw CSV data, transforms it using PySpark, and serves analytics-ready Parquet data via Athena.

---

## 📌 Project Overview

This project demonstrates a **real-world AWS data engineering pipeline** using a modern data lake architecture. It focuses on core skills expected of junior to early-mid data engineers: ingestion, ETL development, metadata management, data quality, and analytics enablement.

The pipeline ingests customer churn data into Amazon S3, processes it with AWS Glue (PySpark), and makes it queryable through Amazon Athena.

---

## 🏗️ Architecture

```
CSV Dataset
    ↓
Amazon S3 (raw zone)
    ↓
AWS Glue Crawler
    ↓
AWS Glue Data Catalog
    ↓
AWS Glue ETL Job (PySpark)
    ↓
Amazon S3 (processed zone, Parquet)
    ↓
AWS Glue Crawler
    ↓
Amazon Athena
```

> 📷 *See `architecture.png` for a visual diagram of the pipeline.*

---

## 🧰 Tech Stack

| Category     | Technology                       |
| ------------ | -------------------------------- |
| Language     | Python                           |
| Processing   | PySpark (AWS Glue)               |
| Storage      | Amazon S3                        |
| Metadata     | AWS Glue Data Catalog & Crawlers |
| Query Engine | Amazon Athena                    |
| File Format  | Parquet (Snappy compression)     |

---

## 🗂️ Data Lake Structure

```
s3://tech-etl-pipeline-project-mtl/
├── raw/
│   └── WA_Fn-UseC_-Telco-Customer-Churn.csv
└── processed/
    └── parquet/
```

* **Raw Zone**: Immutable source data
* **Processed Zone**: Cleaned, analytics-ready Parquet files

---

## 🔄 ETL Workflow

1. **Ingest** raw CSV data into the S3 raw zone
2. **Crawl** raw data to create Glue Catalog tables
3. **Transform** data using AWS Glue (PySpark):

   * Schema mapping and type normalization
   * Data quality validation (row and column checks)
4. **Write** optimized Parquet output to S3 processed zone
5. **Crawl** processed data for analytics
6. **Query** data using Amazon Athena

---

## 🧪 Data Quality Checks

The ETL job includes built-in data quality validation:

* Column count validation
* Schema enforcement
* Safe handling of numeric and string fields

These checks help ensure pipeline reliability and production readiness.

---

## ▶️ How to Run the Pipeline

1. Upload raw CSV data to the S3 `raw/` folder
2. Run the **raw data Glue crawler**
3. Execute the **AWS Glue ETL job**
4. Run the **processed data Glue crawler**
5. Query the processed table in **Amazon Athena**

---

## 📊 Sample Athena Query

```sql
SELECT
  churn,
  COUNT(*) AS customer_count,
  AVG(monthlycharges) AS avg_monthly_charges
FROM tech_etl_db.processed_telco_churn
GROUP BY churn;
```

---

## 🧠 Key Learnings

* Building serverless ETL pipelines using AWS Glue
* Managing schemas and metadata with Glue Crawlers
* Debugging real-world AWS issues (S3 paths, missing tables, crawler failures)
* Designing data lake zones aligned with industry best practices

---

## 🔮 Future Enhancements

* Add partitioning for performance optimization
* Automate execution using EventBridge
* Implement record-count reconciliation
* Parameterize Glue jobs for reusability
* Visualize insights with Amazon QuickSight

---

## 👤 Author

**Matthan Lough**
Aspiring Data Engineer

* GitHub: *your-github-url*
* LinkedIn: *your-linkedin-url*

---

⭐ *If you're a recruiter or hiring manager, this project was built to reflect real-world AWS data engineering practices rather than tutorial shortcuts.*
