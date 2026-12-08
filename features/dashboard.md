---
title: Dashboard (home)
parent: Features
nav_order: 1
---

# Dashboard (home)

The home page answers one question: *is everything flowing, and does anything need me?*

![The dashboard home page]({{ site.baseurl }}/assets/images/home.png)

## What you see

- **Welcome header** with three counters: agents working right now, features **awaiting
  your approval**, and **blocked actions** (agent actions stopped by a policy or a gate).
- **Health strip** for the data pipelines, streaming, security (share of records rejected
  at the privacy gate) and active incidents.
- **Active agents.** Each of the fifteen agents with its state: active, blocked, error or
  idle, and the task it is on. Filter by state or by period (1 h to 30 days), or search by name.
- **Approval queue.** The features waiting for a decision, with a link to the
  [Approval Center](../approvals/).
- **Platform KPIs.** Event throughput, error rate, data freshness (time since the last
  ingestion) and active pipelines.

## Live updates

The page updates itself. The control at the top right sets how often: live, every 30 s,
every minute, every 5 minutes, or off. The build version next to the bell is the release
running on the server.

The **notifications bell** collects events that concern you, such as a task that needs
your input or a feature ready for approval. Read state is kept per user.
