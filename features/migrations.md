---
title: Migrations
parent: Features
nav_order: 7
---

# Migrations

The Migrations page shows the data moved from legacy systems into SADP, such as Oracle,
SQL Server, SAP or SAS. Each migration copies tables into the platform, masks their personal
data and then checks the copy against the source. This page shows whether that check passed,
table by table. Open it from **Migrations** in the sidebar, below Costs.

See [Legacy data migration](../legacy-migration/) for how a migration works.

## One card per migration

Each migration has its own card, named after its identifier (for example
`example_oracle_finance`). The card shows the **latest run**:

- **Run status**: *Reconciled* when every table matches its source and no personal data
  leaked, or *Differences found* when at least one check failed.
- **Latest run**: when it started and how many seconds it took.
- **Runs**: how many runs this migration has had.
- **Last successful run**: the latest run that reconciled, or *never*.
- **The run stopped**: if the latest run failed part-way, the error it stopped on.
  The page shows the failed run. It does not fall back to the last good one.

The page refreshes every 30 seconds.

## One row per table

| Column | What it means |
|---|---|
| **Table** | The source table, as `SCHEMA.TABLE` |
| **Status** | *Reconciled*, *Mismatch* or *Not reconciled* (see below) |
| **Extracted** | Rows copied from the source |
| **In Bronze** | Rows in the Bronze table, after personal data was masked |
| **Source rows** | Rows counted in the source when the copy was checked |
| **Row differences** | Rows that differ between the source and Bronze. Shown in red when not zero |
| **PII hashed** | The personal-data columns replaced by a one-way hash in Bronze |
| **PII leaks** | Personal values found in clear in Bronze. Shown in red when not zero |

### Table status

| Status | Meaning |
|---|---|
| **Reconciled** | Row counts, column sums, null counts and row-by-row hashes all match the source |
| **Mismatch** | A check failed. The columns that differ are listed under the status |
| **Not reconciled** | The table was copied, but not yet checked against the source, or it was rebuilt after the last check |

A table can show figures from more than one run. A partial run, such as one that rebuilds
a single table, updates only that table's row.

A **PII leak** blocks the migration at the security gate, even when every count matches.

## When the page is empty

- *No migration has run yet*: no run report exists. Runs appear here as soon as a
  migration has run.
- *The reports folder is not mounted*: this server cannot read the migration reports.
  Contact your administrator.
- *Report files that could not be read*: a report is damaged. The page names the file and
  shows every other migration.

See [Check a legacy migration]({{ site.baseurl }}/how-to/check-a-migration/) for what to do with each
result.
