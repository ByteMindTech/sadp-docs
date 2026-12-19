---
title: Features
nav_order: 2
has_children: true
permalink: /features/
---

# Features

SADP has two parts: the **dashboard** at
[dashboard.bytemind.fr](https://dashboard.bytemind.fr), where you talk to the agents and
decide, and the **data platform** behind it, where data is ingested, transformed, tested
and served. One sign-in gives you both.

## The dashboard

| Screen | What it is for |
|---|---|
| [Dashboard (home)](dashboard/) | Live overview: agents at work, approvals waiting, pipeline health, platform KPIs |
| [Chat](chat/) | Ask for a data product; the Product Lifecycle Council plans it and delegates tasks to agents |
| [Approvals](approvals/) | Review each feature's tests, security and risk, then approve, reject or request changes |
| [Timeline](timeline/) | Every agent action in time order, filterable by feature, agent, status and date |
| [Discussions and Event Log](discussions/) | The agents' working channels, and the raw platform event stream |
| [Costs](costs/) | LLM tokens and spend by agent, model and period |
| [Migrations](migrations/) | Each legacy migration's latest run, table by table: reconciled or not, and personal data masked or leaked |
| [Platform](platform/) | Each component, what it does, and its live health; links to the tools |
| [Settings](settings/) | Language, theme, currency, time zone, date format, and the model that answers the chat |

## Behind the dashboard

| Capability | What it is for |
|---|---|
| [AI agents and delivery gates](agents/) | Fifteen specialised agents and the quality gates their work must pass |
| [Data pipeline](data-pipeline/) | Raw → Bronze → Silver → Gold, privacy masking, tests, scheduling, storage |
| [Legacy data migration](legacy-migration/) | Move Oracle, SQL Server, Db2, Teradata, SAP, SAS and DataStage into the pipeline, with proof that the copy matches |
| [Analytics and operations tools](tools/) | Superset, Grafana, Airflow, Dagster, object storage, Redpanda, MLflow — with single sign-on |
