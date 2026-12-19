---
title: Data pipeline
parent: Features
nav_order: 11
---

# Data pipeline

## The medallion layers

Data moves through four layers. Each one adds a guarantee.

| Layer | What it holds | Guarantee |
|---|---|---|
| **Raw** | Data as it arrived: files, database extracts, legacy migrations, event streams | Nothing changed, for replay and audit |
| **Bronze** | Typed, cleaned staging models (`stg_*`) | **Personal data masked** |
| **Silver** | Joined and enriched business entities (`int_*`) | **Quality-checked** |
| **Gold** | Facts and dimensions (`fct_*`, `dim_*`) ready for BI and AI | The **only** layer consumers read |

### Privacy at the Raw → Bronze gate

Personal fields, such as e-mail addresses, are replaced by a one-way hash,
`SHA256(LOWER(TRIM(value)))`, the moment they enter Bronze. The same e-mail always gives the
same hash, so joins and counts still work, but the address itself never leaves Raw.
Access policies let dashboards and AI read Gold and deny them Raw.

### Tests at every layer

Every model is built with **dbt** and ships with tests: keys unique and not null,
accepted values, relationships, and business rules written as SQL tests. A model whose
tests fail does not move on.

## Scheduling

- **Apache Airflow** runs the pipelines every day: the platform's medallion build, and the
  build of each feature the agents deliver. A run that has a failed step is marked failed.
- **Dagster** runs the same medallion build as software-defined assets, for comparison.

## Where the results go

After each run:
- **Gold tables are exported to object storage** (S3-compatible, hosted on the platform) as Parquet, one
  file per table per day (`<schema>/<table>/dt=<date>/<table>.parquet`), with a manifest
  of row counts.
- A **pipeline snapshot** (tables per layer, row counts, test results) is published for the
  [medallion dashboard](../tools/#apache-superset).
Gold tables are also **registered in the data catalog** (Unity Catalog) with their schema, so
they can be found and their lineage traced.

## Legacy sources

Data from legacy systems, such as Oracle, SQL Server, Db2, Teradata, SAP and SAS, enters Raw
through [legacy migrations](../legacy-migration/). It passes the same privacy gate into Bronze,
where migrated tables are kept in **DuckLake**, and is then reconciled against its source.
The [Migrations](../migrations/) page shows the result.

## Streaming

Operational events (orders, payments, inventory, clickstream) flow through **Redpanda**, a
Kafka-compatible broker, into Raw, and from there through the same layers.
