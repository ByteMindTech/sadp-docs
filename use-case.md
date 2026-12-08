---
title: "Complete use case: Q4 discounts"
nav_order: 3
permalink: /use-case/
---

# Complete use case: which Q4 discount applies to each order line?

This walk-through follows one real feature delivered on the demo platform, from the first
chat message to a scheduled pipeline whose results appear in the dashboards. The data is synthetic.
{: .fs-5 .fw-300 }

1. TOC
{:toc}

---

## The business need

Finance and marketing run several promotions during Q4: percentage discounts, fixed promo
prices and "buy X get Y" offers. They need to know, **for each order line, which discount
actually applied and what the customer paid**, so they can check the promotions against
the redemptions.

## Step 1 — Ask in the Chat

A business user opens [Chat]({{ site.baseurl }}/features/chat/) → **New conversation** and writes in plain language:

> For Q4, I need to know which discount applies to each order line and the resulting net
> price. Three discount types: percentage off, fixed promo price, and buy-X-get-Y. Only one
> discount per line, the cheapest for the customer. Customer e-mails in redemptions are personal data.

The **Product Lifecycle Council** asks follow-up questions: what happens on ties? Are the
promo dates inclusive? Can discounts stack? The user answers in the same conversation.

## Step 2 — The PRD

The product owner agent writes the **PRD**, with ten numbered requirements, each with
acceptance criteria. The main ones:

| # | Requirement |
|---|---|
| R1 | Bronze staging models for the four sources: discounts, order lines, products, redemptions |
| R2 | The three discount types, each computing a non-negative unit price; malformed or unknown discounts are excluded, never applied silently |
| R3–R4 | A discount applies only to its product and only within its promo period (inclusive) |
| R5 | **The lowest unit price wins**; ties go to the lower priority, then the newer discount, then the discount id. Deterministic |
| R6 | Never more than one discount per line |
| R7–R8 | A Gold fact with gross and net unit prices and line amounts, `net ≤ gross`, `net ≥ 0` |
| R10 | `customer_email` is personal data: **masked in Bronze**, never in clear text downstream |

The PRD appears in the conversation. **No build starts until the user approves it.**

## Step 3 — Agents build it

Once the PRD is approved, the Council delegates. Task cards appear in the chat, and the
work is visible live in the [Timeline]({{ site.baseurl }}/features/timeline/) and in the feature's channel in
[Discussions]({{ site.baseurl }}/features/discussions/):

- The **data product architect** maps the sources to the medallion layers and classifies
  `customer_email` as personal data.
- The **data engineer** writes the dbt models:

  | Layer | Models |
  |---|---|
  | Raw | `discounts`, `order_lines`, `products`, `redemptions` (seed data) |
  | Bronze | `stg_discounts`, `stg_order_lines`, `stg_products`, `stg_redemptions` (e-mail hashed with SHA-256) |
  | Silver | `int_candidates` (every valid discount for every line, with its unit price), `int_winning_discount` (one winner per line) |
  | Gold | `fct_order_line_discounts` |

- The **tester** writes the tests: keys unique and not null, a single winner per line,
  `net_price ≤ list_price`, `net_amount ≤ gross_amount`, and no `@` anywhere in Bronze e-mails.

The agents commit their work to a feature branch of the workspace repository and open a pull
request.

## Step 4 — Gates and failures, out in the open

The first attempts did not pass, and the platform showed it. The [Approval Center]({{ site.baseurl }}/features/approvals/)
listed failed tasks with the agent's reason, for example *"model `int_candidates` needs unique on its
primary key"*, and the feature stayed in **Waiting Tests**. The tester and the data engineer
iterated until the whole build passed:

> **39 / 39** dbt nodes pass: 4 seeds, 7 models, 28 tests.

The security review checked that no clear-text e-mail reached Bronze. The cost review checked
the LLM spend in [Costs]({{ site.baseurl }}/features/costs/) against the feature's budget.

## Step 5 — Decide

The feature reached the requester for the business decision. In the
[Approval Center]({{ site.baseurl }}/features/approvals/), the user expanded it, reviewed the steps and the risk
level, and chose **Approve**. The decision is recorded with their name.

## Step 6 — Run in production on a schedule

After the merge, an **Airflow** DAG builds the feature's dbt project into the platform's
warehouse every day. The run:

1. loads the seed data into Raw;
2. builds and tests every model, from Bronze to Gold; a failed test fails the run;
3. exports the Gold table to object storage as Parquet:
   `gold/fct_order_line_discounts/dt=<date>/fct_order_line_discounts.parquet`;
4. publishes a fresh snapshot of the pipeline for the dashboards.

The Gold table exposes, for each order line: `order_line_id`, `order_id`, `product_id`,
`customer_id`, `quantity`, `ordered_at`, `list_price`, `winning_discount_id`, `stackable`,
`net_price`, `currency`, `gross_amount`, `net_amount`.

## Step 7 — See it

In **Superset**, the *SADP — Medallion pipeline* dashboard shows the feature's tables in every
layer next to the platform's, with their row counts and the result of each test. If a test
starts failing, it appears in *Models and tests not passing*.

![The medallion macro view]({{ site.baseurl }}/assets/images/superset-medallion.png)

## What this shows

| Promise | Where you saw it |
|---|---|
| Plain-language requests | Step 1 |
| A written, approved specification before any code | Step 2 |
| Specialised agents, visible at every step | Step 3 |
| Failures shown, not hidden; tests decide | Step 4 |
| A person makes the decision | Step 5 |
| Personal data masked at Bronze | Steps 2–4 |
| Scheduled, tested, observable production runs | Steps 6–7 |

Try it yourself with the [how-to guides]({{ site.baseurl }}/how-to/).
