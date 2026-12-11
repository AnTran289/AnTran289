# Hi, I'm An 👋

I'm a Bachelor of IT graduate from the University of Wollongong, Australia, building my career in **Data Engineering**.

I enjoy designing data pipelines that turn raw, imperfect data into reliable, analytics-ready datasets. My interests include **SQL, Python, data modelling, ETL/ELT, cloud data platforms, orchestration, and data quality**.

My GitHub showcases hands-on projects exploring the engineering decisions behind data ingestion, transformation, testing, and deployment.

## 🛠️ Tech Stack

**Languages & Data Processing**  
Python · SQL · pandas · PostgreSQL

**Data Engineering & Analytics**  
dbt · Snowflake · Apache Airflow · Dimensional Modelling · ETL/ELT · Data Quality

**BI & Reporting**  
Power BI · Microsoft Fabric

**Cloud & Development**  
AWS (ECS, ECR, S3, EventBridge, CloudWatch) · Docker · GitHub Actions · Git · FastAPI · Streamlit

## 🚀 Featured Projects

### [FreshLoop Power BI Demo](https://github.com/AnTran289/freshloop-powerbi-demo)

Built a Power BI reporting solution for a food-rescue marketplace, with three pages covering orders, mobile engagement, and deal availability.

- Reconciled **13,960 historical PostHog events** and **49 unique deal IDs** for the internal reporting project.
- Resolved PostgreSQL TLS validation by configuring an Azure VNet data gateway, then verified report queries and refresh after migrating the semantic model.
- Published an offline **Power BI demo** with synthetic data, DuckDB SQL examples, and previews of all three pages.

**Tech:** `Power BI` `SQL` `Supabase PostgreSQL` `PostHog` `Azure VNet` `Microsoft Fabric`

---

### 🏠 [Student Rental Intelligence](https://github.com/AnTran289/student-rental-intelligence)

A Data Engineering project exploring advertised student rental prices in Wollongong, Australia.

Designed a data pipeline to ingest and validate rental observations, apply business rules, deduplicate listings, and produce analytics-ready datasets using dimensional modelling.

**Engineering highlights:**
- Apache Airflow 3 DAG orchestrating CSV validation → transactional Python ingestion → dbt build → batch reconciliation.
- Python-based ingestion with schema validation, idempotent replay handling, and data quality checks.
- dbt staging, intermediate, fact, dimension, and analytical models.
- Deduplication using business keys and latest-record selection.
- Verified fresh and replay DAG runs (all four tasks successful in each); 44 dbt tests and 43 Python unit tests passed.
- Developed with Snowflake and subsequently migrated to local PostgreSQL.

**Tech:** `Python` `SQL` `PostgreSQL` `Apache Airflow` `Snowflake` `dbt` `Docker` `pytest`

---

### 🌧️ [VULU StormWatch](https://github.com/AnTran289/vulu-stormwatch)

A cloud-deployed weather data pipeline and rainfall-risk service developed for integration with the VULU community platform.

Processes weather forecasts, stores structured observations, calculates rainfall-based risk indicators, and exposes results through a read-only API.

**Engineering highlights:**
- Python ingestion and transformation workflows.
- PostgreSQL persistence and API-based data access.
- AWS container deployment and scheduled cloud workflows.
- Automated testing and CI/CD with GitHub Actions.

**Tech:** `Python` `PostgreSQL` `FastAPI` `Docker` `AWS` `GitHub Actions`

---

### 🌦️ [StormWatch Vietnam](https://github.com/AnTran289/StormWatch-Vietnam)

An end-to-end weather Data Engineering project transforming forecast data into analytical datasets for rainfall and storm-risk monitoring.

Uses PostgreSQL, dbt transformations, Airflow orchestration, and Streamlit reporting.

**Tech:** `Python` `SQL` `PostgreSQL` `Apache Airflow` `dbt` `Docker` `Streamlit`

---

### 🛒 [Supermarket Price Intelligence Pipeline](https://github.com/AnTran289/supermarket-price-pipeline)

A data pipeline for validating, transforming, and analysing supermarket pricing data.

Uses PostgreSQL and dbt to build analytics-ready datasets supporting price comparisons, promotions, and data quality analysis.

**Tech:** `Python` `SQL` `PostgreSQL` `dbt` `pandas` `Docker` `Streamlit`

## 📚 Currently Focusing On

- Advanced SQL and technical interview preparation
- Data pipeline orchestration and reliability
- Data modelling and warehouse architecture
- Distributed processing with PySpark
- Lakehouse architecture and Databricks fundamentals

## 📫 Connect With Me

[LinkedIn](https://www.linkedin.com/in/khaantrann/) · [GitHub](https://github.com/AnTran289)
