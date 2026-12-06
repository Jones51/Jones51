# Hi, I'm João Marcos Antunes 👋

**Data Engineer & Data Analyst** · SQL · Python · Databricks · dbt · PySpark · AWS · Airflow · Power BI · BigQuery · Azure · AI Agents & MCP

<p><img alt="SQL" src="https://img.shields.io/badge/SQL-30363d?style=flat-square"> <img alt="Python" src="https://img.shields.io/badge/Python-30363d?style=flat-square"> <img alt="Databricks" src="https://img.shields.io/badge/Databricks-30363d?style=flat-square"> <img alt="dbt" src="https://img.shields.io/badge/dbt-30363d?style=flat-square"> <img alt="PySpark" src="https://img.shields.io/badge/PySpark-30363d?style=flat-square"> <img alt="AWS" src="https://img.shields.io/badge/AWS-30363d?style=flat-square"> <img alt="Airflow" src="https://img.shields.io/badge/Airflow-30363d?style=flat-square"> <img alt="Power BI" src="https://img.shields.io/badge/Power%20BI-30363d?style=flat-square"> <img alt="AI Agents &amp; MCP" src="https://img.shields.io/badge/AI%20Agents%20%26%20MCP-1f6feb?style=flat-square"></p>

I'm a Computer Engineer with 6+ years of experience in data engineering and analytics: data modeling in a cloud data lake, SAP data integration with a Databricks data lake, ETL/ELT pipelines and dashboards that support business decisions, across energy, telecom, finance, tax and logistics. Based in Sorocaba, Brazil (UTC−3).

## Main tools

| Area | Tools |
| --- | --- |
| Languages | SQL, Python (Pandas, NumPy), DAX |
| Data modeling | Medallion architecture, SQL views and CTEs, query optimization, star schema and SCD Type 2 (personal projects) |
| Transformation & quality | dbt (personal projects), DuckDB, data tests, automated data validation |
| Warehouses & databases | Google BigQuery, Databricks (SQL), PostgreSQL, MongoDB |
| Integrations | SAP data extraction, ODBC, REST APIs, VTEX, Pipedrive |
| Orchestration & CI/CD | Kestra, GitHub Actions, Databricks Jobs (personal projects) |
| Distributed processing & AWS | PySpark, AWS S3, Glue, Athena, Apache Airflow (personal projects) |
| BI | Power BI, Power Query |
| AI-assisted development | Parallel AI agents (git worktrees), MCP server |
| Cloud | Azure (AZ-900), Huawei Cloud, GaussDB |

## Featured projects

### [Brazil Economic Indicators Pipeline](https://github.com/Jones51/indicadores-br)
Selic, inflation (IPCA) and USD/BRL from official APIs: incremental load, weekly reconciliation, tests and CI.
[Live dashboard](https://jones51.github.io/indicadores-br/dashboard/) · [dbt docs](https://jones51.github.io/indicadores-br/)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="diagrams/indicadores-br-dark.png">
  <img alt="Architecture: Central Bank and IBGE APIs, Python ingestion, DuckDB raw layer, dbt staging and marts on GitHub Actions, published as a warehouse, dashboard and docs. IBGE series stop at staging." src="diagrams/indicadores-br.png" width="100%">
</picture>

### [Job Postings Pipeline v2 · Databricks](https://github.com/Jones51/dbt-databricks-pipeline)
dbt on Databricks: a tested star schema over 491k jobs, SCD2 snapshots, incremental loads and a weekly scheduled job.
Evolution of [v1](https://github.com/Jones51/dbt-duckdb-pipeline), built following Luke Barousse's [dbt course](https://www.youtube.com/watch?v=1Bf049kXV2g).
[dbt docs](https://jones51.github.io/dbt-databricks-pipeline/)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="diagrams/job-postings-v2-dark.png">
  <img alt="Architecture: a weekly Databricks Job loads job posting Parquet files into raw tables; dbt builds staging views, intermediate counts, a star schema and SCD2 snapshots." src="diagrams/job-postings-v2.png" width="100%">
</picture>

### [Inside Airbnb Data Pipelines · Spark, AWS & Airflow](https://github.com/Jones51/data-pipelines-spark-aws-airflow)
PySpark processing, an AWS data lake with S3, Glue and Athena, and Airflow 3 DAGs with CI.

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

### [Job Postings Pipeline v1 · DuckDB](https://github.com/Jones51/dbt-duckdb-pipeline)
dbt + DuckDB marts over ~692k job postings, rebuilt by GitHub Actions on every push and every week.
Built following Luke Barousse's [dbt course](https://www.youtube.com/watch?v=1Bf049kXV2g).
[dbt docs](https://jones51.github.io/dbt-duckdb-pipeline/)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="diagrams/job-postings-dark.png">
  <img alt="Architecture: job posting Parquet files, Python download, dbt staging view and three tested marts on GitHub Actions, published as a DuckDB warehouse." src="diagrams/job-postings.png" width="100%">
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

### [Oil & Gas Dashboard](https://github.com/Jones51/oilGasDashboard)
Power BI dashboard over a wells dataset, with DAX data tests and a Power Automate notification flow.

<img alt="Power BI dashboard of oil and gas wells in Brazil: wells per month and year, totals onshore and offshore, and wells by basin" src="images/oil-gas-dashboard.png" width="100%">

## Professional highlights

- Replaced a weekly manual SAP CSV extraction (about 4 hours) with a direct ODBC connection to a Databricks data lake, writing the SQL queries; the run became automated and takes under 1 hour (energy client)
- Migrated and optimized 17 scripts, consolidating them into about 9
- Set up Kestra and developed the Python pipelines running in production, with daily execution checks and failure debugging
- Built BigQuery loads with staging tables, MERGE, key-based deduplication and SHA-256 change history
- Integrated VTEX, PostgreSQL and Pipedrive with upserts, batch processing, retries and a circuit breaker
- 80% shorter payment release time and 50% lower resource allocation through automated validation tools
- Technical coordination of 50+ projects across China, Brazil and Mexico

## Certifications

Microsoft Azure Fundamentals (AZ-900) · Google Advanced Data Analytics · IBM Python 101 for Data Science

## Let's talk

Open to Data Engineer, Data Analyst and Analytics Engineer roles (remote, or hybrid in the Sorocaba region).

📫 [LinkedIn](https://www.linkedin.com/in/joao-marcos-antunes-dev/) · [joaomarcosa51@gmail.com](mailto:joaomarcosa51@gmail.com)
