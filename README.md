
# ChronosLedger
### Event-Driven Order Reconciliation & SLA Lakehouse

ChronosLedger is a cloud-based data engineering project built using the Brazilian E-Commerce Public Dataset (Olist).

## Project Objectives

- Incremental batch ingestion
- Data validation and deduplication
- Invalid record quarantine
- Order-payment reconciliation
- Delivery SLA analysis
- Monthly business KPIs
- Idempotent data processing
- Cost-optimized SQL analytics

## Architecture

The project follows a Medallion Architecture:

1. Bronze - Raw data ingestion
2. Silver - Validation, cleaning and deduplication
3. Gold - Reconciliation and analytics
4. Serving - SQL analytics using AWS Athena

## Technology Stack

- Python
- SQL
- AWS S3
- AWS SQS
- AWS Lambda
- AWS Glue
- AWS Athena
- AWS Glue Data Catalog
- AWS CloudFormation
- Apache Iceberg / Parquet

## Project Structure

- config/ - Environment configurations
- contracts/ - Data schemas and interface definitions
- data/ - Local development data
- src/ - Pipeline implementation
- tests/ - Unit and integration tests
- infrastructure/ - AWS infrastructure templates
- scripts/ - Pipeline execution scripts
- notebooks/ - Data exploration
- docs/ - Technical documentation

## Team Responsibilities

- Member 1: Bronze Layer and ingestion
- Member 2: Silver Layer and data quality
- Member 3: Gold Layer, reconciliation, SQL serving and AWS infrastructure coordination

## Getting Started

Install dependencies:

```bash
pip install -r requirements.txt
```

Configure local environment using `.env.example`.

Implementation and deployment instructions will be added as the project progresses.
