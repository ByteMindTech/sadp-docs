---
title: Analytics and operations tools
parent: Features
nav_order: 13
---

# Analytics and operations tools

These tools run alongside the dashboard. Open them from the cards on the
[Platform](../platform/) page. They all use your **SADP account (single sign-on)**: sign in
once, and the tools recognise you. What you can see in each one depends on your role.

## Apache Superset

Business intelligence: dashboards and charts on the Gold layer.

**SADP — Medallion pipeline (macro view)** gives the whole pipeline on one page:

- tables and views from Raw to Gold, Gold rows served, the dbt test pass rate, and the hours
  since the last dbt run;
- rows by layer, and tables by layer and project;
- rows per layer over time, and dbt results by layer;
- the models and tests not passing, and the full inventory of tables.

![The medallion macro view in Superset]({{ site.baseurl }}/assets/images/superset-medallion.png)

It reads a snapshot published after each pipeline run, never the live database, so
looking at a dashboard can never slow down or block a pipeline.

## Grafana

Monitoring dashboards:
- **SADP — Agent worker**: tasks by queue state, finished tasks per hour by outcome, task
  duration per agent, failure share, and LLM cost over 24 hours.
- **SADP Pipeline Demo**: pipeline runs, step durations, tokens by agent and model, data
  quality score, dbt test pass rate, and objects per storage bucket.

## Apache Airflow and Dagster

The schedulers. In Airflow, each pipeline is a DAG; its runs, task logs and retries are
visible there. In Dagster, the same build appears as assets with their lineage.

## Object storage (MinIO console)

S3-compatible object storage, hosted on the platform. Raw files and legacy-migration extracts
land here, migrated Bronze tables are stored here, and Gold tables are exported here daily
as Parquet.

The MinIO project was archived in 2026, and its images were withdrawn. SADP now runs
**Silo**, the maintained fork of MinIO. Silo keeps MinIO's console, its S3 API and the
SADP sign-in, and reads existing MinIO data as it is. The tool is still listed as **MinIO**
and works as before.

## Redpanda Console

The event-streaming broker's console: topics, messages, consumer groups and the schema registry.

## MLflow

Experiment tracking and the model registry for machine-learning work on Gold data.
