---
title: Timeline
parent: Features
nav_order: 4
---

# Agent Timeline

The audit trail of the platform: every agent action, in time order, grouped by day and by
lifecycle phase.

![The Agent Timeline]({{ site.baseurl }}/assets/images/timeline.png)

## Reading an entry

Each entry shows the time, the agent, what it did, the event type (for example
`task_queued`, `task_started` or `agent_responded`) and the feature it belongs to. Entries
from the Council also show which model answered, how many tokens it used and what it cost.
Expand an entry for its details.

## Filters

- **Feature.** Lists every feature you can see, including new ones as soon as an agent
  works on them, and filters to that exact feature.
- **Agent.** Shows one agent's activity only.
- **From / To dates.** Dates are **your local days**: "from 7 December" starts at midnight
  where you are, not at midnight UTC. Each date field limits the other, so a range
  cannot end before it starts.
- **Status.** Success, failure, in progress, pending or warning.

A range with no activity shows an empty timeline, not an error. **Refresh** reloads the
list, and new activity also appears on its own.
