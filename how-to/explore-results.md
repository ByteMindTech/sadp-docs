---
title: Explore the results
parent: How-to guides
nav_order: 5
---

# Explore the results

## In Superset

1. From the **Platform** page, open **Superset**. You are signed in with your SADP account.
2. Open **Dashboards → SADP — Medallion pipeline (macro view)**.
3. Read the top row: tables per layer, Gold rows served, test pass rate, and hours since the
   last run.
4. **Models and tests not passing** should be empty. If it isn't, it names the model or test
   at fault.
5. **Inventory** lists every table with its layer, project and row count.

The snapshot behind this dashboard is refreshed after every pipeline run.

## As files

Gold tables are exported every day to object storage as Parquet:

```
sadp-gold/<schema>/<table>/dt=<YYYY-MM-DD>/<table>.parquet
```

Open **MinIO** from the Platform page to browse them, if your role allows it. Any tool that
reads Parquet can use them: DuckDB, pandas, Spark.

## The runs themselves

Open **Airflow** to see each pipeline's runs, their steps and logs. A red run has a
failed step; click it to read the log.
