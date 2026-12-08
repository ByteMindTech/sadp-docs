---
title: Approvals
parent: Features
nav_order: 3
---

# Approval Center

Agents build; people decide. Every feature appears here with its progress through the
delivery gates, and nothing is released without a person's decision.

![The Approval Center]({{ site.baseurl }}/assets/images/approvals.png)

## Status of a feature

The status is derived from what actually happened to the feature, never typed in by hand:

| Status | Meaning |
|---|---|
| Draft | No pipeline activity yet |
| Waiting Tests | The build started; tests are not complete |
| Waiting Security | Tests passed; the security review is not complete |
| Waiting requester | Ready for the business decision |
| Approved | A person approved it |
| Rejected | A person rejected it |
| Deployed | Deployed after an approval that still stands |
| Rolled back | A failure after deployment |

**The latest decision stands.** If you approve a feature and later reject it, it shows as
rejected. **Request changes** sends it back to its pipeline status, so the agents can rework it.

## What you can review

Expand a feature to see:
- the steps of its pipeline (the dots), and which passed;
- blocking issues, such as a failed task with the reason the agent gave;
- the risk level (low to critical), computed from warnings and failures.

## Deciding

Choose **Approve**, **Reject** or **Request changes**. A reason is required to reject or to
request changes. Your decision is recorded with your name and becomes part of the
feature's history in the [Timeline](../timeline/).

Filter by status with the tabs at the top. The number on each tab is how many features
are in that state.
