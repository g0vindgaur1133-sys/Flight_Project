# ✈️ US Flight On-Time Performance — End-to-End Data Engineering Project

A complete data pipeline built on **AWS S3 + Databricks + Snowflake** that ingests raw BTS flight data, transforms it through Bronze → Silver → Gold layers, and exposes analytics-ready tables for reporting and BI dashboards.

---

## 📌 Project Overview

This project analyzes **US domestic flight on-time performance** using data from the Bureau of Transportation Statistics (BTS) for **2021–2022** (6 months of data per year). The pipeline follows the **Medallion Architecture** (Bronze → Silver → Gold) to progressively clean, enrich, and aggregate the data.

**Key Questions Answered:**
- Which airlines have the highest on-time performance by month?
- What are the busiest and most delayed routes?
- Which airports have the worst departure delays?
- What is the breakdown of delay causes (weather, carrier, NAS, security)?

---

## 🏗️ Architecture

```
BTS Website
    │
    ▼
Phase 0: Download & Upload
    │  downloadfiles.py  →  upload.py
    ▼
AWS S3 (Raw CSVs)  ──  s3://govind-project1/
    │
    ▼
Phase 1: Bronze Layer (Databricks)
    │  S3 CSV → Delta Table + DQ flags
    ▼
Phase 2: Silver Layer (Databricks)
    │  Deduplicate → Transform → Enrich → Delta Table
    ▼
Phase 3: Gold Layer (Databricks → Snowflake)
    │  4 Aggregated KPI tables → S3 Parquet → Snowflake STAGING
    ▼
Phase 4: Snowflake (DDL + Snowpipe)
       Reporting views & analytics tables
```

---

## 📁 Project Files Reference

| File | Phase | Purpose |
|------|-------|---------|
| `code/phase0_download_data.py` | Phase 0 | Download BTS CSVs, airport/carrier references, upload all to S3 |
| `notebooks/phase1_bronze_layer.py` | Phase 1 | Databricks notebook — read S3 CSV → Bronze Delta table + DQ flags |
| `notebooks/phase2_silver_layer.py` | Phase 2 | Databricks notebook — deduplicate, transform, enrich, write Silver Delta |
| `notebooks/phase3_gold_snowflake.py` | Phase 3 | Databricks notebook — build 4 Gold aggregates, load to Snowflake STAGING |
| `notebooks/phase4_snowflake_setup.sql` | Phase 4 | Snowflake DDL — databases, schemas, staging tables, reporting views |

---

## 🔄 Pipeline Phases

### Phase 0 — Data Ingestion
- Downloads monthly ZIP files from the [BTS PREZIP endpoint](https://transtats.bts.gov/PREZIP/)
- Extracts CSVs (~400K+ rows per month) and uploads to S3 with partitioned paths: `year=YYYY/month=MM/`
- Validates row counts after each download

### Phase 1 — Bronze Layer
- Reads raw CSVs from S3 into a Databricks Delta table
- Adds **Data Quality flags**: `flightnull`, `originnull`, `total_nulls`, `data_clean`
- Preserves all raw columns for full auditability

### Phase 2 — Silver Layer
- **Deduplication** using Window functions partitioned by `FlightDate + FlightNumber + Origin + Dest + Airline`
- **Time conversion**: HHMM → minutes (`dep_min`, `arr_min`)
- **Boolean flags**: `is_cancelled`, `is_diverted`, `is_dep_delay`, `is_arr_delay`
- **Delay categorization**: `early` / `on time` / `minor delay` / `major delay` / `severe delay` / `cancelled`
- **Date enrichment**: year, month, quarter, day-of-week
- **Cancellation reason decoding**: A=Carrier, B=Weather, C=Security, D=NAS issue
- Written back to S3 as Delta format: `s3://govind-project1/silver/flight_data`

### Phase 3 — Gold Layer (4 Aggregated Tables)

| Gold Table | Granularity | Key Metrics |
|------------|-------------|-------------|
| `monthly_airline_kpi` | Year / Month / Airline | Total flights, delays, cancellations, on-time %, monthly rank |
| `gold_route_kpi` | Year / Route (Origin-Dest) | Avg arrival delay, on-time %, total airlines per route |
| `gold_airport_departure_kpi` | Year / Month / Airport | Departure delays, cancellations, avg air time, geo coordinates |
| `delay_cause_table` | Year / Month / Airline | Delay breakdown by cause: weather, security, NAS, late aircraft |

### Phase 4 — Snowflake Setup
- Creates `flight_analysis` database with `staging` schema
- Configures **S3 Storage Integration** via IAM role
- Creates **Snowpipe** with `AUTO_INGEST = TRUE` for each Gold table (event-driven loading)
- Sets **Time Travel** retention to 10 days on all tables

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Data Source | BTS (Bureau of Transportation Statistics) |
| Cloud Storage | AWS S3 |
| Processing | Databricks (PySpark) |
| Storage Format | Delta Lake (Bronze/Silver), Parquet (Gold) |
| Data Warehouse | Snowflake |
| Ingestion | Snowpipe (AUTO_INGEST) |
| Language | Python 3, SQL |

---

## ⚙️ Setup & Usage

### Prerequisites
- AWS account with S3 bucket (`govind-project1`) and IAM role configured
- Databricks workspace with S3 access
- Snowflake account with ACCOUNTADMIN privileges
- Python 3.8+ with packages: `requests`, `boto3`, `zipfile`

### Step 1 — Download & Upload Data
```bash
pip install requests boto3
python code/phase0_download_data.py   # downloads CSVs
python code/upload.py                  # uploads to S3
```

### Step 2 — Run Databricks Notebooks (in order)
```
1. notebooks/phase1_bronze_layer.py
2. notebooks/phase2_silver_layer.py
3. notebooks/phase3_gold_snowflake.py
```

### Step 3 — Set Up Snowflake
```sql
-- Run in Snowflake worksheet
notebooks/phase4_snowflake_setup.sql
```

---

## 🗂️ S3 Bucket Structure

```
s3://govind-project1/
├── year=2021/
│   ├── month=01/  *.csv
│   └── month=02/  *.csv
├── year=2022/
│   └── ...
├── bronze_delta/
├── silver/
│   └── flight_data/
└── gold/
    ├── airline/
    ├── gold_route_kpi/
    ├── gold_airport_departure_kpi/
    └── delay_cause_table/
```

---

## 📊 Snowflake Tables

```sql
flight_analysis.staging.monthly_airline_kpi
flight_analysis.staging.gold_route_kpi
flight_analysis.staging.gold_airport_departure_kpi
flight_analysis.staging.delay_cause_table
```

---

## 📈 Sample Insights

- **Rank airlines** by on-time performance month-over-month using `monthly_rank`
- **Identify worst routes** by average arrival delay from `gold_route_kpi`
- **Map airport performance** using lat/lon in `gold_airport_departure_kpi`
- **Drill into delay causes** (weather vs. carrier vs. NAS) from `delay_cause_table`

---

## 👤 Author

**Govind**
Data Engineering Project — BTS US Flight Performance Analysis (2021–2022)

---

## 📄 Data Source

[Bureau of Transportation Statistics — On-Time Reporting](https://www.bts.gov/topics/airlines-and-airports/on-time-performance)
