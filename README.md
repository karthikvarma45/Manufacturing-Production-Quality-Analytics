# Manufacturing Production & Quality Analytics

An end-to-end Data Engineering project built using **Azure Databricks, PySpark, Delta Lake, and Lakeflow Spark Declarative Pipelines**. This project transforms raw manufacturing data into clean, validated, and business-ready analytics using the Medallion Architecture.

## Project Overview

Manufacturing companies need to monitor production output, machine performance, product quality, and machine downtime. However, raw data often contains missing values, duplicates, inconsistent formats, and invalid records.

This project builds a data pipeline that ingests manufacturing datasets, cleans and validates the data, creates analytical tables, and supports business reporting through Databricks AI/BI Dashboards.

## Business Objectives

- Analyze actual production against ideal production.
- Monitor machine performance and efficiency.
- Identify product defects and quality issues.
- Analyze machine downtime and its reasons.
- Identify missing, duplicate, and invalid records.
- Provide reliable data for business decision-making.

## Technology Stack

| Technology | Purpose |
|---|---|
| Azure Databricks | Data Engineering platform |
| PySpark | Data transformation |
| Delta Lake | Reliable data storage |
| Auto Loader | Incremental data ingestion |
| Lakeflow Spark Declarative Pipelines | Data pipeline development |
| Databricks Workflows | Pipeline orchestration |
| Databricks SQL | Data analysis |
| AI/BI Dashboards | Business visualization |
| Python | Data processing |

## Source Datasets

The project uses four CSV datasets:

| Dataset | Description |
|---|---|
| `machines.csv` | Machine details and manufacturing information |
| `production.csv` | Production records and output quantities |
| `quality_inspections.csv` | Product inspection and defect information |
| `machine_downtime.csv` | Machine downtime events and reasons |

## Project Architecture

The project follows the **Medallion Architecture**, consisting of Bronze, Silver, and Gold layers.

```mermaid
flowchart TD
    A["Source CSV Files"] --> B["Databricks Volume"]
    B --> C["Auto Loader"]

    subgraph BRONZE["Bronze Layer - Raw Data"]
        D1["bronze_machines"]
        D2["bronze_production"]
        D3["bronze_quality_inspections"]
        D4["bronze_machine_downtime"]
    end

    C --> D1
    C --> D2
    C --> D3
    C --> D4

    subgraph SILVER["Silver Layer - Cleansing and Validation"]
        E1["Data Cleaning"]
        E2["Standardization"]
        E3["Type Conversion"]
        E4["Duplicate Detection"]
        E5["Business Validation"]
        E6["Valid Records"]
        E7["Rejected Records"]
    end

    D1 --> E1
    D2 --> E1
    D3 --> E1
    D4 --> E1
    E1 --> E2 --> E3 --> E4 --> E5
    E5 --> E6
    E5 --> E7

    subgraph GOLD["Gold Layer - Analytics"]
        G1["gold_daily_production"]
        G2["gold_machine_performance"]
        G3["gold_quality_analysis"]
        G4["gold_downtime_analysis"]
    end

    E6 --> G1
    E6 --> G2
    E6 --> G3
    E6 --> G4

    G1 --> H["Databricks AI/BI Dashboard"]
    G2 --> H
    G3 --> H
    G4 --> H

    O["Databricks Workflows"] --> P["Lakeflow Spark Declarative Pipelines"]
    P -.-> BRONZE
    P -.-> SILVER
    P -.-> GOLD
```

## 1. Bronze Layer – Raw Data Ingestion

The Bronze layer stores raw data received from source CSV files.

**Activities:**
- Upload CSV files to Databricks Volumes.
- Use Auto Loader (`cloudFiles`) for ingestion.
- Preserve original source values.
- Add ingestion metadata.
- Store raw data as Delta tables.

**Metadata columns:**
- `ingestion_timestamp`
- `source_file_name`

**Bronze tables:**
- `bronze_machines`
- `bronze_production`
- `bronze_quality_inspections`
- `bronze_machine_downtime`

## 2. Silver Layer – Data Cleaning and Validation

The Silver layer transforms raw data into clean and standardized records.

**Data cleaning activities:**
- Handle missing values.
- Remove duplicate records.
- Standardize column names and formats.
- Convert columns into appropriate data types.
- Validate business rules.
- Separate valid and rejected records.
- Capture rejection reasons.

**Validation examples:**
- Production quantities must follow valid business rules.
- Required identifiers should not be missing.
- Machine records should contain valid machine information.
- Quality inspection records should have valid inspection data.
- Downtime records should contain valid event information.

Rejected records are retained separately with rejection reasons for data-quality monitoring.

## 3. Gold Layer – Business Analytics

The Gold layer contains aggregated and business-ready tables.

| Gold Table | Purpose |
|---|---|
| `gold_daily_production` | Daily production analysis |
| `gold_machine_performance` | Machine-level performance analysis |
| `gold_quality_analysis` | Product quality and defect analysis |
| `gold_downtime_analysis` | Downtime analysis by machine and reason |

**Key metrics:**

- Total Production
- Ideal Production
- Production Achievement %
- Production Runs
- Run Minutes
- Total Downtime
- Downtime Events
- Defect Rate
- Good Units

## 4. Pipeline Orchestration

The project uses Databricks tools to manage and execute the data pipeline.

**Lakeflow Spark Declarative Pipelines**
- Defines the data transformation pipeline.
- Manages dependencies between data tables.
- Supports incremental data processing.

**Databricks Workflows**
- Orchestrates pipeline execution.
- Manages task dependencies.
- Supports scheduled and automated execution.

## 5. Dashboard Design

The planned Databricks AI/BI Dashboard contains three pages.

### Page 1 – Production Overview

- Total Production
- Ideal Production
- Production Achievement %
- Daily Production Trends
- Production by Factory
- Production by Product

### Page 2 – Machine Performance

- Machine Performance
- Production by Machine
- Run Minutes
- Downtime by Machine
- Machine Efficiency

### Page 3 – Quality & Downtime

- Total Defects
- Defect Rate
- Good Units
- Defect Type Analysis
- Downtime Reasons
- Downtime Trends

## 6. Business Questions

This project helps answer the following questions:

1. What is the total production output?
2. How does actual production compare with ideal production?
3. Which machines have the highest production?
4. Which machines experience the most downtime?
5. What are the major reasons for machine downtime?
6. What is the overall product defect rate?
7. Which defect types occur most frequently?
8. How many valid and rejected records are available?
9. What are the main reasons for data rejection?

## End-to-End Data Flow

1. Collect manufacturing CSV datasets.
2. Upload datasets into Databricks Volumes.
3. Ingest raw data using Auto Loader.
4. Store raw records in Bronze Delta tables.
5. Clean and validate records in the Silver layer.
6. Separate valid and rejected records.
7. Create aggregated Gold analytical tables.
8. Orchestrate pipeline execution using Databricks Workflows.
9. Build business dashboards using Databricks AI/BI.

## Project Structure

```text
Manufacturing-Production-Quality-Analytics/
│
├── data/
│   ├── machines.csv
│   ├── production.csv
│   ├── quality_inspections.csv
│   └── machine_downtime.csv
│
├── notebooks/
│   ├── 01_data_exploration
│   ├── 02_bronze_ingestion
│   ├── 03_silver_transformation
│   ├── 04_gold_analytics
│   └── 05_data_validation
│
├── pipeline/
│   └── lakeflow_pipeline
│
├── dashboard/
│   └── manufacturing_dashboard
│
└── README.md
```

## Key Learning Outcomes

- Understanding the Medallion Architecture.
- Working with PySpark and Delta Lake.
- Implementing incremental data ingestion with Auto Loader.
- Building data-cleaning and validation logic.
- Creating analytical tables using PySpark.
- Understanding Lakeflow Spark Declarative Pipelines.
- Orchestrating workflows in Databricks.
- Designing manufacturing analytics dashboards.

## Conclusion

The Manufacturing Production & Quality Analytics project demonstrates an end-to-end Data Engineering workflow using Databricks. It converts raw manufacturing data into structured, validated, and analytics-ready datasets, helping businesses understand production performance, machine efficiency, product quality, and downtime.

---

**Technologies:**  PySpark | Delta Lake | Auto Loader | Lakeflow Spark Declarative Pipelines | Databricks Workflows | Databricks SQL | AI/BI Dashboards | Python

**Project:** Manufacturing Production & Quality Analytics
