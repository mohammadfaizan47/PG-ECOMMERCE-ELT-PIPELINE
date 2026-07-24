# PG-ECOMMERCE-ELT-PIPELINE
Project Name → Production-Grade E-Commerce ELT Pipeline - "Batch ELT with Managed SaaS Stack" \
\
A production-grade ELT (Extract, Load, Transform) data pipeline simulating a real-world 
e-commerce platform's backend data infrastructure. Built to demonstrate practical data 
engineering skills — from data generation and ingestion to transformation, orchestration, 
and quality monitoring — using a mix of managed SaaS tools and open-source frameworks.

## Project Goal 
Simulate an e-commerce company's data platform where transactional data (users, products, 
orders, order items, inventory) is generated, stored in a relational database, replicated 
into a cloud data lake, transformed through a medallion architecture (Bronze → Silver → Gold), 
validated for quality, and orchestrated end-to-end — mirroring how real companies build 
scalable, production-grade data infrastructure.

## Tech Stack:
```
Data Generation      : Python, Faker
Source Database      : AWS RDS (PostgreSQL 18)
Ingestion / EL       : Fivetran (query-based incremental sync via 'updated_at' cursor)
Storage              : AWS S3
Transformation       : Databricks (Pyspark, SQL)
Data Quality         : Great Expectations
Governance           : Unity Catalog
Orchestration        : Apache Airflow (self-hosted, Docker)
CI/CD                : Github Actions
Secrets Management   : AWS Secrets Manager
Testing              : Pytest
Version Control      : Git, Github
```
## Repository Structure:
```
PG-ECOMMERCE-ELT-PIPELINE/
├── config/ # Environment configs (dev, prod, data generation)
│ ├── dev.yaml
│ ├── prod.yaml
│ └── gen.yaml
├── dags/ # Airflow DAGs (orchestration)
├── docs/ # Data dictionary — one .md per source table
│ ├── users.md
│ ├── products.md
│ ├── orders.md
│ ├── order_items.md
│ └── inventory.md
├── expectations/ # Great Expectations suites (data quality)
├── notebooks/ # Databricks/PySpark exploration notebooks
├── tasks/ # Core Python modules
│ ├── init.py
│ └── faker_generator.py
├── tests/ # Pytest test suite
├── venv/ # Python 3.11 virtual environment (gitignored)
├── .env.example # Environment variable template
├── .gitignore
├── LICENSE # MIT
├── Makefile # Common command shortcuts
├── project_guide.txt # Personal working notes (gitignored)
├── requirements.txt # Python dependencies
└── run_faker.py # Entry point — generates & inserts fake data into RDS
```
