---
title: AI agents and delivery gates
parent: Features
nav_order: 10
---

# AI agents and delivery gates

## The agents

SADP's work is done by fifteen agents, each with one job, like the roles of a data team.

| Agent | Role |
|---|---|
| Product strategist | Product intent, user value, priorities and success metrics |
| Requirements analyst | Personas, journeys, edge cases and acceptance criteria |
| Product owner | Turns the Council's work into an approved PRD, and makes the business acceptance decision |
| Lifecycle facilitator | Orchestration, handoffs, dependencies and blocked items |
| Data product architect | Source fit, medallion targets, data contracts and privacy classification |
| System designer | Domain model, data contracts and non-functional requirements |
| Platform architect | System topology, component choice, infrastructure and cost estimates |
| Data engineer | Ingestion and transformation pipelines: Python, SQL and dbt |
| App developer | APIs, integration services and MCP servers |
| DevOps engineer | Infrastructure as code, containers, CI/CD and monitoring |
| Tester | Unit, integration and regression tests |
| Data quality | Freshness, completeness, schema drift and SLA monitoring |
| SecOps guardrail | Security scanning, personal-data detection and GDPR compliance |
| FinOps | Cost telemetry, budgets and spend forecasts |
| QA release | Release gating, rollback checks and changelogs |

Each agent declares the **capability** it needs: deep reasoning, coding, or fast
responses. It never names a vendor's model. The platform maps each capability to a model
from a configurable list of providers, which can include models hosted on your own
infrastructure.

Agents also follow shared **skills**: written procedures for recurring kinds of work. For
example, the data product architect, data engineer and data quality agents share the
[legacy migration](../legacy-migration/) skill, which covers each of their parts in moving a
legacy system into the platform.

## Delivery gates

Every feature passes the same gates, from intake (G0) to evolution (G8). Four of them run
**in parallel, as independent reviews**, and must all pass before the release decision:

| Gate | Passes when |
|---|---|
| G3 — Tests | Test coverage is at least 80 %, with personal-data tests for any change touching Bronze |
| G4 — Quality | The quality score is at least 70 (below 40 blocks and escalates) |
| G5 — Security | No critical or high findings, and data-residency policy checks pass |
| G6 — Cost | Within budget: warning at 80 %, blocked at 100 %, escalated at 120 % |

Their findings are deduplicated and triaged as **blocker**, **warning**, **suggestion** or
**approved**. A blocker stops the feature until it is fixed or explicitly waived by a
person. **No agent approves its own work.**

## Autonomy levels

| Level | The agent may… |
|---|---|
| L1 | Propose only |
| L2 | Act within policy, and report |
| L3 | Act fully autonomously |

An escalation freezes L2 and L3 actions on the affected feature until a person decides.
