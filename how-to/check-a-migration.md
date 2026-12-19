---
title: Check a legacy migration
parent: How-to guides
nav_order: 6
---

# Check a legacy migration

1. Open **Migrations** in the sidebar.
2. Find the migration's card. The badge at the top right gives the result of the latest run:
   **Reconciled** or **Differences found**.
3. Check **Last successful run**. If it is older than the latest run, the latest run failed.
4. Read the table rows. Every table should be **Reconciled**, with **0** row differences and
   **0** PII leaks.

## What to do with each result

| You see… | It means… | What to do |
|---|---|---|
| Every table **Reconciled** | The copy in Bronze matches the source, and personal data is masked | Nothing. The evidence is attached to the feature for the gates |
| A table in **Mismatch** | Counts, sums, nulls or row hashes differ. The columns that differ are listed | The data engineer and data quality agents re-check the table, find the cause and re-run it. Follow it in the [Timeline]({{ site.baseurl }}/features/timeline/) |
| A table **Not reconciled** | The table was copied or rebuilt, but not checked since | Ask for a full run, so that the check runs too |
| **PII leaks** above 0 | A declared personal-data column was found in clear in Bronze | This blocks the migration at the security gate, whatever the counts say. It is triaged as a blocker in the [Approval Center]({{ site.baseurl }}/features/approvals/) |
| **The run stopped:** followed by an error | The run failed part-way, for example because the source could not be reached | Read the error. The figures shown are those of the failed run |

A failed run is never retried automatically: someone has to look at it first.

## Before you approve

A migrated table should only replace its legacy original once it is **Reconciled**, has
no leaks, and any converted query has been proven to return the same rows as the legacy one.
See [Legacy data migration]({{ site.baseurl }}/features/legacy-migration/#delivery-gates) for
what each gate checks, and [Review and approve a feature](../review-and-approve/) for how to
decide.
