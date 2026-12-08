---
title: Follow and troubleshoot a feature
parent: How-to guides
nav_order: 4
---

# Follow and troubleshoot a feature

## See everything that happened

1. Open **Timeline**.
2. In **All features**, choose the feature.
3. Optionally, narrow it down with **From / To** (your local dates), an **agent**, or a **status**
   such as *Failure*.

## Find out why something failed

| Look at | You learn |
|---|---|
| **Approvals**, expanded feature | The failed task and the agent's reason, in plain words |
| **Timeline**, status *Failure* | When it failed, and what happened before |
| **Discussions**, `feature-<id>` channel | What the agents said to each other: questions, handoffs, results |
| **Event Log** | The raw events: `task_failed`, `validation_result`, `escalation_triggered` |
| **Airflow** (scheduled runs) | The log of each pipeline step, and which dbt test failed |

## Common situations

- **A task stays "Waiting".** It waits for another task, or for the PRD's approval. Approve the
  PRD, or check the task it depends on.
- **"Needs your input".** An agent asked a question. Answer it in the chat.
- **"A task it waited for failed…, so it was not run".** Fix the first failure. The tasks after
  it will follow.
- **A test fails repeatedly.** Usually a rule was left open, such as a tie or a boundary date.
  Clarify it in the chat. The Council updates the PRD and the agents retry.
- **Blocked by cost.** The feature reached 100 % of its budget. See [Track LLM costs](../track-costs/).
