---
title: Costs
parent: Features
nav_order: 6
---

# Costs

Every call an agent makes to a language model is metered. Costs shows the tokens and the
spend, so you know what each feature and each agent costs.

![Cost breakdown]({{ site.baseurl }}/assets/images/costs.png)

## What you can do

- **Choose a period**: the last 7 days, the last 30 days, or all time.
- **Filter** by agent and by model.
- **Group** by agent, model, day, week or month.
- **Sort** any column: tokens in, tokens out, requests, cost.
- **Pricing**: *Approximate* applies a static rate card of list prices, which is fast.
  *Exact* applies the live list prices published by the model gateway.

Amounts are in US dollars, the currency the providers bill in. Elsewhere in the dashboard,
your currency preference in [Settings](../settings/) applies.

## Budgets

The FinOps agent watches spend against the budget of each feature. At **80 %** it warns,
at **100 %** it blocks further spending, and at **120 %** it escalates to a person.
A blocked feature appears as a blocked action on the [Dashboard](../dashboard/).
