# BankFlow ETL – Banking Transaction Data Pipeline

An end-to-end banking transaction ETL pipeline built using **Python, Apache Airflow, PostgreSQL, SQL, and Docker**. The project demonstrates automated data ingestion, transformation, analytics, and anomaly detection through scheduled workflows.

## Project Overview

BankFlow ETL simulates a banking data engineering workflow that processes raw transaction data and transforms it into structured analytical datasets.

The pipeline follows a three-layer data architecture:

**Staging → Warehouse → Data Mart**

Apache Airflow orchestrates the pipeline through four DAGs covering data ingestion, transformation, analytics, and anomaly detection.

## Tech Stack

| Technology | Purpose |
|---|---|
| Python | ETL development and data processing |
| Apache Airflow 2.8.1 | Workflow orchestration |
| PostgreSQL 15 | Relational data storage |
| SQL | Data transformation and analytics |
| Docker | Containerization |
| Docker Compose | Multi-container management |
| Pandas | Data manipulation |
| psycopg2 | PostgreSQL connectivity |
| Faker | Synthetic transaction generation |

## Project Architecture

```text
BankFlow-ETL/
│
├── dags/
│   ├── ingest_dag.py
│   ├── transform_dag.py
│   ├── analytics_dag.py
│   └── alert_dag.py
│
├── data/
│   ├── raw/
│   └── exports/
│
├── scripts/
│   ├── generate_fake_data.py
│   └── setup_db.py
│
├── sql/
│   ├── staging/
│   │   └── create_raw_transactions.sql
│   ├── warehouse/
│   │   ├── create_dim_customer.sql
│   │   ├── create_dim_category.sql
│   │   └── create_fact_transactions.sql
│   └── mart/
│       ├── daily_spend_by_category.sql
│       └── monthly_txn_volume.sql
│
├── plugins/
├── logs/
├── docker-compose.yml
├── requirements.txt
└── README.md
```

## Airflow DAGs

### 1. Data Ingestion – `ingest_dag`

Scheduled execution: 6:00 AM daily.

- Validates input CSV files.
- Loads raw transaction records into PostgreSQL staging tables.
- Performs customer data upserts.
- Validates the number of records loaded.

### 2. Data Transformation – `transform_dag`

Scheduled execution: 7:00 AM daily.

- Cleans and transforms transaction records.
- Normalizes transaction amounts into USD using FX rates.
- Extracts year, month, day, and weekday from transaction dates.
- Identifies duplicate transactions.
- Flags high-value transactions above $1,000.
- Loads processed records into warehouse tables.

### 3. Data Analytics – `analytics_dag`

Scheduled execution: 8:00 AM daily.

- Calculates daily spending by merchant category.
- Generates monthly transaction volume metrics.
- Calculates business KPIs.
- Exports analytical reports as CSV files.
- Validates analytical table outputs.

### 4. Anomaly Detection – `alert_dag`

Scheduled execution: 9:00 AM daily.

- Identifies unusually large transactions.
- Monitors transaction failure rates.
- Detects duplicate transaction records.
- Generates alert summary reports.

## Database Architecture

The project uses PostgreSQL with three logical data layers.

| Layer | Tables | Purpose |
|---|---|---|
| Staging | `raw_transactions` | Stores ingested transaction data |
| Warehouse | `fact_transactions` | Stores cleaned transaction records |
| Warehouse | `dim_customer` | Stores customer information |
| Warehouse | `dim_category` | Stores transaction categories |
| Data Mart | `daily_spend_by_category` | Daily spending analytics |
| Data Mart | `monthly_txn_volume` | Monthly transaction metrics |

## Getting Started

### Prerequisites

- Git
- Docker Desktop
- Python 3.8+
- Docker Compose

### 1. Clone the repository

```bash
git clone https://github.com/pushpakganganmale123/BankFlow-ETL.git

cd BankFlow-ETL
```

### 2. Install Python dependencies

```bash
pip install -r requirements.txt
```

### 3. Generate synthetic transaction data

```bash
python scripts/generate_fake_data.py
```

### 4. Initialize Airflow

```bash
docker compose up airflow-init
```

### 5. Start the containers

```bash
docker compose up -d
```

### 6. Initialize database schemas

```bash
python scripts/setup_db.py
```

### 7. Access the Airflow dashboard

Open:

http://localhost:8080

Default local development credentials:

| Field | Value |
|---|---|
| Username | admin |
| Password | admin123 |

**Security note:** These are local development credentials. Change them before exposing the Airflow interface to any network.

### 8. Execute the ETL pipeline

Trigger the DAGs in the following order:

1. `ingest_dag`
2. `transform_dag`
3. `analytics_dag`
4. `alert_dag`

Monitor task execution and logs through the Airflow dashboard.

## Sample Analytics and Alert Output

Example alert report:

```text
==================================================
       BANKFLOW ETL ALERT SUMMARY
==================================================
Large transactions (>$1000) : 126
Transaction failure rate    : 20.0%
Duplicate transactions      : 0
==================================================
ALERTS DETECTED:
High number of large transactions: 126
==================================================
```

*Illustrative sample output; actual results depend on the generated transaction dataset.*

## Key Technical Concepts

- End-to-end ETL pipeline development.
- Automated workflow orchestration using Apache Airflow.
- Staging, warehouse, and data mart architecture.
- Python-based data ingestion and transformation.
- SQL-based analytical aggregations.
- PostgreSQL database management.
- Data deduplication and validation.
- Upsert operations.
- Financial KPI calculations.
- Anomaly detection.
- Docker-based application deployment.

## Author

**Pushpak Ganganmale**

- GitHub: https://github.com/pushpakganganmale123
- LinkedIn: https://www.linkedin.com/in/pushpakganganmale/

## Project Attribution

This repository is a customized and maintained version of an existing project. Original project attribution is retained for transparency.

## License

MIT License. Refer to the repository's LICENSE file for licensing terms.
