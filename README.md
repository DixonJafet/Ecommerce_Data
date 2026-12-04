# E-commerce Data Analytics

An end-to-end analytics project built on Olist e-commerce data. The project ingests and cleans source CSV files, loads them into Snowflake, transforms them with dbt, and provides a Power BI report for exploring the resulting data.

---

## Overview

The pipeline brings together cloud data ingestion, warehouse modeling, and business intelligence:

1. Source CSV files are placed in Amazon S3.
2. An AWS Glue job cleans the data and loads it into Snowflake.
3. dbt transforms the source tables into staging, intermediate, fact, and dimension models.
4. The Power BI report connects to the analytics data for visualization.

---

## Tech Stack

| Layer | Technology |
|-------|------------|
| **Data processing** | Python, PySpark, AWS Glue |
| **Cloud storage and infrastructure** | Amazon S3, AWS, Terraform |
| **Data warehouse** | Snowflake |
| **Data transformation** | dbt, SQL |
| **Visualization** | Power BI |

---

## Data Pipeline

```text
Olist CSV files
      ↓
Amazon S3 (raw/)
      ↓
AWS Glue: clean, deduplicate, normalize empty values
      ↓
Snowflake (ecommerce_db.processed_data)
      ↓
dbt: staging → intermediate → facts and dimensions
      ↓
Power BI report
```

The Glue job performs a full refresh of the configured tables: it truncates each destination table before loading the cleaned data.

---

## Project Structure

```text
.
├── raw/                         # Source CSV datasets
├── data_cleaning.py             # AWS Glue / PySpark ingestion job
├── Ecommerce_query.sql          # Snowflake setup and SQL statements
├── dbt/
│   └── models/
│       ├── staging/             # Source cleanup and standardization
│       ├── intermediate/        # Reusable aggregations
│       ├── facts/               # Order and order-item facts
│       ├── dimensions/          # Customer, date, product, seller dimensions
│       └── sources.yml          # Snowflake source definitions
├── terraform-snowpipe/          # Terraform infrastructure definitions
└── BI/
    └── ecommerce_bi.pbix        # Power BI report
```

---

## Analytics Models

The dbt models include:

- **Staging:** source models for orders, customers, products, sellers, order items, payments, reviews, and geolocation.
- **Intermediate:** order-level item and payment aggregations.
- **Facts:** order and order-item models with measures including revenue, freight, payment value, delivery time, and review score.
- **Dimensions:** customer, date, product, and seller models.

---

## Getting Started

### Prerequisites

- Access to AWS and Snowflake
- Terraform
- AWS Glue with the Snowflake connector configured
- dbt configured to connect to Snowflake
- Power BI Desktop to open the report

### Configure and run

1. Review the AWS and Snowflake settings in the Glue job, SQL scripts, and Terraform configuration. Values may need to be updated for your environment.
2. Configure credentials and secrets using secure storage. Do not put credentials in source code or commit local secret files.
3. Review the Terraform plan before provisioning the infrastructure in `terraform-snowpipe/`.
4. Upload the source CSV files from `raw/` to the S3 location expected by the Glue job.
5. Run the Glue job to clean and load the source tables into Snowflake.
6. Configure dbt for the Snowflake connection and run the models.
7. Open `BI/ecommerce_bi.pbix` in Power BI Desktop and configure its data connection if needed.

See `Ecommerce_query.sql` for the Snowflake database, schema, table, stage, and pipe SQL definitions.

---

## Security

Never publish private keys, credentials, populated Terraform variable files, or Terraform state files. Use secure secret storage and environment-specific configuration for deployments.
