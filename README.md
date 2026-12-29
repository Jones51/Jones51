# Hi, I'm João Marcos Antunes 👋

**Data Analyst & Engineer** · SQL · Power BI (DAX) · Python · Dashboards & KPIs · Data Quality · Databricks · dbt · AWS · Azure

<p><img alt="SQL" src="https://img.shields.io/badge/SQL-30363d?style=flat-square"> <img alt="Power BI" src="https://img.shields.io/badge/Power%20BI-30363d?style=flat-square"> <img alt="DAX" src="https://img.shields.io/badge/DAX-30363d?style=flat-square"> <img alt="Python" src="https://img.shields.io/badge/Python-30363d?style=flat-square"> <img alt="Excel" src="https://img.shields.io/badge/Excel-30363d?style=flat-square"> <img alt="Databricks" src="https://img.shields.io/badge/Databricks-30363d?style=flat-square"> <img alt="dbt" src="https://img.shields.io/badge/dbt-30363d?style=flat-square"> <img alt="PySpark" src="https://img.shields.io/badge/PySpark-30363d?style=flat-square"> <img alt="AWS" src="https://img.shields.io/badge/AWS-30363d?style=flat-square"> <img alt="Airflow" src="https://img.shields.io/badge/Airflow-30363d?style=flat-square"> <img alt="Azure" src="https://img.shields.io/badge/Azure-30363d?style=flat-square"> <img alt="Microsoft Fabric" src="https://img.shields.io/badge/Microsoft%20Fabric-30363d?style=flat-square"> <img alt="Kestra" src="https://img.shields.io/badge/Kestra-30363d?style=flat-square"></p>

I'm a data analyst and data engineer with a Computer Engineering degree and 6+ years of experience across analytics, BI and data engineering in energy, telecom, finance, tax and logistics. I turn data into KPIs and dashboards that support business decisions, using SQL, Power BI (DAX, Power Query), Python and advanced Excel, with automated data-quality checks, and I build the data models and pipelines behind them. Based in Sorocaba, Brazil (UTC−3).

## Main tools

| Area | Tools |
| --- | --- |
| Analysis & BI | Dashboards and KPIs, Power BI, Power BI Service (workspaces, static and dynamic row-level security, Entra security groups), Power Query, calculation groups, PBIP and TMDL, DAX Studio and Performance Analyzer, composite models with DirectQuery and Import, Power Automate, Microsoft Fabric (Lakehouse, Direct Lake), advanced Excel, Tableau |
| Languages | SQL, Python (Pandas, NumPy), DAX |
| Data modeling | Medallion architecture, SQL views and CTEs, query optimization, star schema and SCD Type 2 |
| Transformation & quality | dbt, DuckDB, data tests, automated data validation |
| Warehouses & databases | Google BigQuery, Databricks (SQL), PostgreSQL, MongoDB |
| Integrations | SAP data extraction, ODBC, REST APIs, VTEX, Pipedrive |
| Orchestration & CI/CD | Apache Airflow, Kestra, GitHub Actions, Databricks Jobs |
| Distributed processing | PySpark (Apache Spark), Delta Lake |
| Cloud | AWS (S3, Glue, Athena), Azure (Data Factory, Data Lake Gen2, SQL Database, Key Vault; AZ-900), Google Cloud (BigQuery), Huawei Cloud, GaussDB |
| AI-assisted development | Parallel AI agents (git worktrees), MCP server |

## Featured projects

### [Olist on Azure · Power BI with Row-Level Security](https://github.com/Jones51/olist-azure-powerbi)
How did revenue, delivery time and customer satisfaction evolve at Olist between 2016 and 2018? An Azure pipeline (Data Factory, Data Lake Gen2, Azure SQL, Key Vault) feeds a star-schema model and a three-page Power BI report, with static and dynamic row-level security tested in Power BI Desktop and in the Power BI Service.

<img alt="Power BI Executive Overview page of the Olist report: revenue, orders, average order value, late delivery rate and review score, revenue by month and by region" src="images/olist-executive-overview.png" width="100%">

### [Brazilian Holidays and Business Days · Microsoft Fabric](https://github.com/Jones51/fabric-holidays-brazil)
How many business days does Brazil lose to national holidays each year? A Fabric Lakehouse, PySpark notebooks with data validation, a Direct Lake semantic model with DAX measures and a Power BI report versioned as code (PBIP). Since 2024 there are 10 national holidays a year, but only 6 to 9 fall on a weekday.

<img alt="Power BI report of Brazilian national holidays: cards with holidays and business days for the selected year, holidays by year split into weekday and weekend, holidays by month and the list of holidays" src="images/fabric-holidays-dashboard.png" width="100%">

### [Bike-share Operations · Power BI, DirectQuery and Power Automate](https://github.com/Jones51/bike-share-operations)
Which bike-share stations need a truck now? A Power BI composite model, with DirectQuery for live data and Import for history, over hourly CityBikes captures in Azure SQL. Power Automate flows capture, load and refresh the model, including a button inside the report.

<img alt="Power BI page of bike-share stations in São Paulo: stations that need a truck, a map of empty and full stations, and a ranked list with suggested moves" src="images/bike-share-live-operations.png" width="100%">

### [Sales Dashboard · Business KPIs](https://github.com/Jones51/claude-data-dashboard)
Revenue, profit, margin and losses by channel and category against the previous year, for a fictitious online pet store. Google Sheets, JavaScript and D3.js, built with AI assistance (Claude).

<img alt="Sales dashboard with revenue, profit, margin, delivered orders, average ticket and a month by month comparison" src="images/sales-dashboard.png" width="100%">

### [Brazil Economic Indicators Pipeline](https://github.com/Jones51/indicadores-br)
Selic, inflation (IPCA) and USD/BRL from official APIs: incremental load, weekly reconciliation, tests and CI.
[Live dashboard](https://jones51.github.io/indicadores-br/dashboard/) · [dbt docs](https://jones51.github.io/indicadores-br/)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="diagrams/indicadores-br-dark.png">
  <img alt="Architecture: Central Bank and IBGE APIs, Python ingestion, DuckDB raw layer, dbt staging and marts on GitHub Actions, published as a warehouse, dashboard and docs. IBGE series stop at staging." src="diagrams/indicadores-br.png" width="100%">
</picture>

### [Job Postings Pipeline · Databricks](https://github.com/Jones51/dbt-databricks-pipeline)
dbt on Databricks: a tested star schema over 491k jobs, SCD2 snapshots, incremental loads and a weekly scheduled job.
Evolution of a [DuckDB version](https://github.com/Jones51/dbt-duckdb-pipeline) rebuilt by GitHub Actions on every push and every week.
Built following Luke Barousse's [dbt course](https://www.youtube.com/watch?v=1Bf049kXV2g).
[dbt docs](https://jones51.github.io/dbt-databricks-pipeline/)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="diagrams/job-postings-v2-dark.png">
  <img alt="Architecture: a weekly Databricks Job loads job posting Parquet files into raw tables; dbt builds staging views, intermediate counts, a star schema and SCD2 snapshots." src="diagrams/job-postings-v2.png" width="100%">
</picture>

### Inside Airbnb · Spark, AWS, Airflow & Delta Lake
[Data pipelines](https://github.com/Jones51/data-pipelines-spark-aws-airflow): PySpark processing, an AWS data lake with S3, Glue and Athena, and Airflow 3 DAGs with CI.

[Incremental loads on Databricks](https://github.com/Jones51/databricks-delta-airbnb): Delta Lake `MERGE` over two London snapshots (102,942 listings), safe to rerun, with local Spark tests and CI.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="diagrams/airbnb-dark.png">
  <img alt="Two independent flows: an AWS data lake with S3, Glue and Athena, and a local Airflow 3 pipeline that joins Postgres bookings with listings in Spark." src="diagrams/airbnb.png" width="100%">
</picture>

### [Task Control · AI Agents & MCP](https://github.com/Jones51/task_control)
Team task tracking on Postgres with row level security and a read-only MCP server for Claude.
Built by an orchestrator and 14 AI agents working in parallel, with review before every merge. 215 unit tests and 36 database tests.
[Live demo](https://task-control-rust.vercel.app) (Google sign-in, read-only, fictitious data)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="diagrams/task-control-dark.png">
  <img alt="Architecture: the browser signs in with Google through Supabase Auth and uses a Next.js app backed by Postgres with row level security; Claude clients call read-only MCP tools with personal access tokens; insights come from a rules engine with optional Gemini and Claude Haiku." src="diagrams/task-control.png" width="100%">
</picture>

### [Kestra Orchestration](https://github.com/Jones51/kestraOrchestration)
Parallel ingestion of two public datasets into PostgreSQL, joined and loaded into MongoDB.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="diagrams/kestra-dark.png">
  <img alt="Flow: a PostgreSQL trigger starts Kestra, orders and products load into PostgreSQL in parallel, are joined with SQL and loaded into MongoDB." src="diagrams/kestra.png" width="100%">
</picture>

### [Multi-target ETL](https://github.com/Jones51/bigQuery_ETL)
Python ETL from a REST API into PostgreSQL, MongoDB and Google BigQuery.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="diagrams/multi-target-etl-dark.png">
  <img alt="Architecture: a public REST API, Python extraction with retries and Pandas transformation, appended to PostgreSQL, MongoDB and BigQuery." src="diagrams/multi-target-etl.png" width="100%">
</picture>

## Professional highlights

- Payment release from 5 days to under 1, with automated validation of invoices and tax books
- Monthly automated tax compliance check of active customer records against Brazil's Federal Revenue registry, with mismatches on a dashboard
- Power BI dashboards with Power Query and DAX measures tracking strategic KPIs, on star schema models, published to the Power BI Service with row-level security
- Replaced a weekly manual SAP CSV extraction (about 4 hours) with a direct ODBC connection to a Databricks data lake, writing the SQL queries; the run became automated and takes under 1 hour (energy client)
- Migrated and optimized 17 scripts, consolidating them into about 9
- Technical coordination of 50+ projects across China, Brazil and Mexico
- Built BigQuery loads with staging tables, MERGE, key-based deduplication and SHA-256 change history
- Integrated VTEX, PostgreSQL and Pipedrive with upserts, batch processing, retries and a circuit breaker
- Set up Kestra and developed the Python pipelines running in production, with daily execution checks and failure debugging

## Certifications

Microsoft Azure Fundamentals (AZ-900) · Google Advanced Data Analytics · IBM Python 101 for Data Science

## Let's talk

Open to Data Analyst and Data Engineer roles (remote, or hybrid in the Sorocaba region).

📫 [LinkedIn](https://www.linkedin.com/in/joao-marcos-antunes-dev/) · [joaomarcosa51@gmail.com](mailto:joaomarcosa51@gmail.com)
