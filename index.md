---
title: Home
layout: home
nav_order: 1
description: "SADP turns a request written in plain language into tested, governed data products, built by a team of AI agents under human approval."
permalink: /
---

# SADP — Sovereign Agentic Data Platform
{: .fs-9 }

Ask for a data product in plain language. A team of specialised AI agents designs it,
builds it, tests it and asks for your approval before anything reaches production.
{: .fs-6 .fw-300 }

[Open the dashboard](https://dashboard.bytemind.fr){: .btn .btn-primary .fs-5 .mb-4 .mb-md-0 .mr-2 }
[See a complete use case]({{ site.baseurl }}/use-case/){: .btn .fs-5 .mb-4 .mb-md-0 }

---

## What SADP does

SADP is a data platform operated by AI agents and governed by people. It is built by
[ByteMind](https://bytemind.fr) on open-source components, with data sovereignty and
privacy designed in from the start.

- **Requests in plain language.** You describe what you need in the
  [Chat]({{ site.baseurl }}/features/chat/). The Product Lifecycle Council, a group of
  planning agents, turns it into a specification (PRD) and a plan of tasks.
- **Agents that do the work.** Specialised agents (product owner, architect, data engineer,
  tester, security, FinOps and more) design, build and test the data models.
- **People who decide.** Nothing ships without passing automated quality gates and your
  decision in the [Approval Center]({{ site.baseurl }}/features/approvals/).
- **A governed pipeline.** Data flows through the medallion layers, Raw → Bronze → Silver →
  Gold. Personal data is masked when it enters Bronze, and only Gold is served to
  dashboards and AI.
- **Everything visible.** Every agent action appears in the
  [Timeline]({{ site.baseurl }}/features/timeline/), every LLM token in
  [Costs]({{ site.baseurl }}/features/costs/), and the health of each component in
  [Platform]({{ site.baseurl }}/features/platform/).

![The SADP dashboard home page]({{ site.baseurl }}/assets/images/home.png)

## Where to start

| You want to… | Read |
|---|---|
| Understand each screen and tool | [Features]({{ site.baseurl }}/features/) |
| Follow one request from idea to dashboard | [Complete use case: Q4 discounts]({{ site.baseurl }}/use-case/) |
| Do something specific | [How-to guides]({{ site.baseurl }}/how-to/) |
| Know what happens to your data | [Privacy policy]({{ site.baseurl }}/privacy/) |

## About this demo

The platform at [dashboard.bytemind.fr](https://dashboard.bytemind.fr) is a demonstration
instance. The business data in its pipeline is synthetic: generated e-commerce orders,
customers, products and discounts. You can [create an account]({{ site.baseurl }}/how-to/sign-in/)
to try it. Please do not enter real personal or confidential information: see the
[privacy policy]({{ site.baseurl }}/privacy/) for why.

Questions: [contact@bytemind.fr](mailto:contact@bytemind.fr).
