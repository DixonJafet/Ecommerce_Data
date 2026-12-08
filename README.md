# 🛒 E-commerce Data Analytics

An end-to-end analytics project built on Olist e-commerce data. 📊 The project ingests and cleans source CSV files, loads them into Snowflake, transforms them with dbt, and provides a Power BI report for exploring the resulting data.

---

## 🎥 Project Video

[Watch the E-commerce Data Analytics project video](https://www.youtube.com/watch?v=nOuqbzkKhcU)

---

## 📊 Power BI Dashboard

[Open the E-commerce Data Analytics dashboard](https://app.powerbi.com/view?r=eyJrIjoiNGVmYzBkZGItNzY4OS00MjU2LWE2MTEtNTE2NzJkOWI0ZDQ5IiwidCI6IjRhYmVmM2RjLWU2OTItNGRjOC05MmViLTkxNGExZjdjMmIyMSIsImMiOjZ9)

---

## 📋 Overview

The pipeline brings together cloud data ingestion, warehouse modeling, and business intelligence:

1. 📁 Source CSV files are placed in Amazon S3.
2. 🧹 An AWS Glue job cleans the data and loads it into Snowflake.
3. 🔧 dbt transforms the source tables into staging, intermediate, fact, and dimension models.
4. 📊 The Power BI report connects to the analytics data for visualization.

---

## 🧰 Tech Stack

| Layer | Technology |
|-------|------------|
| 🐍 **Data processing** | Python, PySpark, AWS Glue |
| ☁️ **Cloud storage and infrastructure** | Amazon S3, AWS, Terraform |
| ❄️ **Data warehouse** | Snowflake |
| 🔧 **Data transformation** | dbt, SQL |
| 📊 **Visualization** | Power BI |

---

## 🔄 Data Pipeline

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

The Glue job performs a full refresh of the configured tables: it truncates each destination table before loading the cleaned data. 🔄

---

## 📈 Analytics Models

The dbt models include:

- 🧱 **Staging:** source models for orders, customers, products, sellers, order items, payments, reviews, and geolocation.
- 🔗 **Intermediate:** order-level item and payment aggregations.
- 📈 **Facts:** order and order-item models with measures including revenue, freight, payment value, delivery time, and review score.
- 🗂️ **Dimensions:** customer, date, product, and seller models.

---

## ⚙️ Prerequisites

- ☁️ Access to AWS and Snowflake
- 🏗️ Terraform
- 🔌 AWS Glue with the Snowflake connector configured
- 🛠️ dbt configured to connect to Snowflake
- 📊 Power BI Desktop to open the report

See `Ecommerce_query.sql` for the Snowflake database, schema, table, stage, and pipe SQL definitions.

---