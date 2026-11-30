# Hi, I'm João Marcos Antunes 👋

**Data Engineer & Data Analyst** · SQL · Python · Databricks · dbt · Data Modeling · Power BI · BigQuery · Azure · Huawei Cloud

I'm a Computer Engineer with 6+ years of experience in data engineering and analytics: data modeling in a cloud data lake, SAP data integration with a Databricks data lake, ETL/ELT pipelines and dashboards that support business decisions, across energy, telecom, finance, tax and logistics. Based in Sorocaba, Brazil (UTC−3).

## Main tools

| Area | Tools |
| --- | --- |
| Languages | SQL, Python (Pandas, NumPy), DAX |
| Data modeling | Medallion architecture, SQL views and CTEs, query optimization |
| Transformation & quality | dbt (personal projects), DuckDB, data tests, automated data validation |
| Warehouses & databases | Google BigQuery, Databricks (SQL), PostgreSQL, MongoDB |
| Integrations | SAP data extraction, ODBC, REST APIs, VTEX, Pipedrive |
| Orchestration & CI/CD | Kestra, GitHub Actions |
| BI | Power BI, Power Query |
| Cloud | Azure (AZ-900), Huawei Cloud, GaussDB |

## Featured projects

### [Brazil Economic Indicators Pipeline](https://github.com/Jones51/indicadores-br)
Selic, inflation (IPCA) and USD/BRL from official APIs: incremental load, weekly reconciliation, tests and CI.
[Live dashboard](https://jones51.github.io/indicadores-br/dashboard/) · [dbt docs](https://jones51.github.io/indicadores-br/)

```mermaid
flowchart LR
    A["Central Bank + IBGE APIs"] --> B["Python ingestion"]
    B --> C[("DuckDB")]
    C --> D["dbt models + tests"]
    D --> E["Dashboard + docs"]
```

### [Job Postings Pipeline](https://github.com/Jones51/dbt-duckdb-pipeline)
dbt + DuckDB marts over ~692k job postings, rebuilt by GitHub Actions on every push and every week.
Built following Luke Barousse's [dbt course](https://www.youtube.com/watch?v=1Bf049kXV2g).
[dbt docs](https://jones51.github.io/dbt-duckdb-pipeline/)

```mermaid
flowchart LR
    A[("Parquet files")] --> B["dbt staging"]
    B --> C["dbt marts + tests"]
    C --> D[("Published DuckDB")]
```

### [Kestra Orchestration](https://github.com/Jones51/kestraOrchestration)
Parallel ingestion of two public datasets into PostgreSQL, joined and loaded into MongoDB.

```mermaid
flowchart LR
    A["orders.csv"] --> C[("PostgreSQL")]
    B["products.csv"] --> C
    C --> D["join"] --> E[("MongoDB")]
```

### [Multi-target ETL](https://github.com/Jones51/bigQuery_ETL)
Python ETL from a REST API into PostgreSQL, MongoDB and Google BigQuery.

```mermaid
flowchart LR
    A["REST API"] --> B["Python + Pandas"]
    B --> C[("PostgreSQL")]
    B --> D[("MongoDB")]
    B --> E[("BigQuery")]
```

### [Oil & Gas Dashboard](https://github.com/Jones51/oilGasDashboard)
Power BI dashboard over a wells dataset, with DAX data tests and a Power Automate notification flow.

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
