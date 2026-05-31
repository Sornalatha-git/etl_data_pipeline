# etl_data_pipeline
Serverless ETL Data Pipeline Deployment using AWS
#  Serverless ETL Data Pipeline Deployment on AWS

##  Overview

This project demonstrates the design and deployment of a fully serverless ETL (Extract, Transform, Load) pipeline using Amazon Web Services (AWS). The pipeline automates data ingestion, schema detection, transformation, storage optimization, metadata cataloging, and SQL-based analytics without managing any server infrastructure.

The system processes raw datasets stored in Amazon S3, transforms them using AWS Glue Studio, converts them into optimized Parquet format, and enables fast analytical querying using Amazon Athena.

---

# Tech Stack

| Technology            | Purpose                      |
| --------------------- | ---------------------------- |
| AWS Glue Studio       | Visual ETL Development       |
| Amazon S3             | Cloud Data Lake Storage      |
| AWS Glue Crawlers     | Automated Schema Detection   |
| AWS Glue Data Catalog | Metadata Management          |
| Amazon Athena         | Serverless SQL Query Engine  |
| AWS IAM               | Identity & Access Management |
| SQL                   | Data Analytics Queries       |

---

#  System Architecture

The architecture follows a layered serverless data engineering model:

```text id="y5q8p6"
Raw Data (CSV/JSON)
        ↓
Amazon S3 Source Bucket
        ↓
AWS Glue Crawler
        ↓
AWS Glue Data Catalog
        ↓
AWS Glue Studio ETL Job
        ↓
Transformation & Cleaning
        ↓
Parquet Output Generation
        ↓
Amazon S3 Target Bucket
        ↓
AWS Glue Crawler
        ↓
Amazon Athena SQL Analytics
```

---

#  ETL Workflow

## Step 1 — Data Ingestion

Raw CSV datasets are uploaded into Amazon S3 source buckets.

## Step 2 — Schema Detection

AWS Glue Crawlers automatically scan datasets and infer schema structures.

## Step 3 — Metadata Registration

Detected schemas are registered in the AWS Glue Data Catalog.

## Step 4 — ETL Transformation

AWS Glue Studio visually processes the dataset using:

* Data cleaning
* Type casting
* Null filtering
* Derived columns
* Schema mapping
* Aggregation

## Step 5 — Parquet Conversion

Processed data is converted into Parquet format with SNAPPY compression for optimized analytics.

## Step 6 — Analytics

Amazon Athena executes SQL queries directly on transformed datasets stored in S3.

---

# Transformations Applied

* Null value filtering
* Data type conversion
* Column renaming
* Derived column creation
* Data quality validation
* Aggregation logic
* Parquet optimization
* Partition-based querying

---

# AWS Services Used

| AWS Service           | Role                         |
| --------------------- | ---------------------------- |
| Amazon S3             | Raw & processed data storage |
| AWS Glue Studio       | ETL pipeline development     |
| AWS Glue Crawlers     | Schema discovery             |
| AWS Glue Data Catalog | Metadata repository          |
| Amazon Athena         | SQL analytics                |
| AWS IAM               | Security & permissions       |
| Amazon CloudWatch     | Monitoring & logs            |

---

#  Security Implementation

The project follows AWS cloud security best practices:

* IAM least-privilege access policies
* AES-256 server-side encryption
* S3 Block Public Access enabled
* CloudTrail logging enabled
* Secure Glue execution roles
* Controlled bucket permissions

---

### Optimization Benefits

* Reduced Athena query scan costs
* Faster analytical query execution
* Improved scalability using Parquet format
* Automatic Glue resource scaling

---

# Sample Athena Queries

```sql id="v0j3rk"
SELECT *
FROM processed_transactions;

SELECT COUNT(*)
FROM processed_transactions;

SELECT store_id,
SUM(total_amount) AS total_sales
FROM processed_transactions
GROUP BY store_id
ORDER BY total_sales DESC;
```

---

# 📈 Key Achievements

✅ Fully serverless architecture
✅ Automated schema management
✅ Optimized analytical querying
✅ Secure IAM-based access control
✅ Cost-efficient cloud pipeline
✅ Scalable ETL processing workflow

---

#  Future Enhancements

* Real-time streaming ETL using Amazon Kinesis
* Advanced orchestration using AWS Step Functions
* ML integration using Amazon SageMaker
* Automated data quality validation
* Enhanced monitoring dashboards
* Workflow automation & scheduling


---

#  Author

**Sornalatha**

---

# Conclusion

This project demonstrates how AWS managed services can be combined to build scalable, secure, and cost-efficient serverless ETL architectures for modern cloud-based analytics workflows.
