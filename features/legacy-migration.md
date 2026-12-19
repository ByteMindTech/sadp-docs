---
title: Legacy data migration
parent: Features
nav_order: 12
---

# Legacy data migration

SADP can move data and logic out of legacy platforms and into its
[medallion pipeline](../data-pipeline/). A migration copies the source tables, masks their
personal data, and then **proves** that the copy matches the source. Nothing counts as
migrated on the strength of a claim alone.

## Supported sources

| Source | What is migrated | How SADP reads it |
|---|---|---|
| **Oracle**, **PostgreSQL**, **SQL Server**, **IBM Db2**, **Teradata** | Data | A read-only database account with `SELECT` rights only. SQL Server connections are always encrypted |
| **SAP S/4HANA** | Data | The SAP Gateway **OData** services, with a technical user. SADP never reads the HANA database directly |
| **SAS** | Data | A folder of SAS datasets (`.sas7bdat`, `.xpt`) |
| **IBM DataStage** | Logic | Job exports (`.dsx`, `.xml`). The data comes from the database the job reads |
| **SQL scripts** | Logic | Queries in the Oracle, T-SQL, Teradata, Db2, PostgreSQL, MySQL, Snowflake or BigQuery dialect |

Proprietary drivers, such as Teradata's, are supplied by the customer. SADP does not bundle
them.

## Three lanes, all ending in proof

| Lane | What happens |
|---|---|
| **Data** | Tables are copied from the source into **Raw** as Parquet files, then built into **Bronze** with personal data hashed |
| **Proof** | Bronze is reconciled against the source: row counts, column sums, null counts, and a row-by-row hash comparison |
| **Logic** | Legacy SQL and DataStage jobs are converted into dbt models. Each converted query is run next to the legacy one on the same data, and must return the same rows |

Migrated Bronze tables are stored in **DuckLake**. A table is rebuilt as a whole. If the
privacy check fails, the rebuild is rolled back, so a half-masked table is never left behind.

## One manifest per migration

A migration is described in one short YAML file, the **manifest**. It is written once,
reviewed by a person, and then run as often as needed:

```yaml
migration_id: example_oracle_finance
source:
  kind: oracle                # oracle, postgres, sqlserver, db2, teradata, sap_odata, sas_files
  host: legacy-oracle.internal
  database: FINPDB
  user: sadp_reader           # read-only account
  vault_path: secret/data/sadp/migration/example_oracle_finance
data_zone: eu-primary
classification: sensitive
schedule: null                # manual; a cron expression runs it on a schedule
tables:
  - name: FIN.CUSTOMERS
    primary_key: [customer_id]
    pii: [email, iban, full_name]
  - name: FIN.GL_ENTRIES
    mode: incremental         # copy only the rows changed since the last run
    cursor: last_update
    primary_key: [entry_id]
```

- **No password in the file.** The source password is read from the platform's secrets
  vault.
- **Data residency is checked first**, before a single row leaves the source. The data zone
  (`on-prem`, `eu-primary` or `us-edge`) must allow the data's classification. Personal data
  is never allowed in `us-edge`.
- **Personal data is declared per table**, under `pii`. Bronze replaces those columns with
  `SHA256(LOWER(TRIM(value)))`, as for every other source. SADP also scans the copied data
  itself. A text column that looks personal but is not declared stops that table until a
  person either declares it or confirms it is not personal data.
- **Discovery drafts the manifest.** SADP can read a source schema and propose the table list:
  row counts, primary keys, a column for incremental loads, and the columns that look
  personal. A person reviews the draft before it is used.

## Who runs it

Migrations are run by the [agents](../agents/) under the same rules as any other feature:

| Agent | Responsibility |
|---|---|
| Data product architect | The manifest: scope, data residency, the list of personal-data columns, the cut-over plan |
| Data engineer | Discovery, the runs, converting the legacy logic into dbt models, scheduling |
| Data quality | Reconciliation, the proof that converted queries match, the evidence for the gates |

In production, **Apache Airflow** runs each migration as its own pipeline,
`sadp_migration_<id>`: it first validates the manifest and data residency, then copies,
masks and reconciles. A run that finds a difference fails, and is never retried
automatically. Someone has to look at it first.

## Delivery gates

A migration produces evidence for the [delivery gates](../agents/#delivery-gates):

| Gate | What the migration must show |
|---|---|
| G3 — Tests | A reconciliation for every Bronze table, and no declared personal-data column left in clear |
| G4 — Quality | Zero row differences. Any accepted difference is written down with its reason |
| G5 — Security | Data residency passes, no personal data leaked, credentials only in the vault |
| G6 — Cost | The volume moved (rows and gigabytes) is recorded. The copy runs on the platform's own compute |

A reconciliation mismatch or a personal-data leak is a **blocker**, like any other. No agent
approves its own migration.

## Following a migration

The dashboard's [Migrations](../migrations/) page shows the latest run of each migration, table
by table.
