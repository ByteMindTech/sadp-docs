---
title: Chat
parent: Features
nav_order: 2
---

# Chat — the Product Lifecycle Council

The Chat is where work starts. You write to the **Product Lifecycle Council**, a group of
planning agents, the way you would brief a data team.

![The Chat]({{ site.baseurl }}/assets/images/chat.png)

## What the Council does with your message

1. **Clarifies.** It asks about anything ambiguous, such as sources, business rules,
   edge cases or who will use the result.
2. **Specifies.** The product owner agent drafts a **PRD** (product requirements document):
   the goal, data sources, rules, acceptance criteria and privacy classification. You can
   also upload your own PRD as an attachment; it then becomes the specification.
3. **Waits for your approval of the PRD.** No build task starts on an unapproved
   specification.
4. **Delegates.** It splits the work into tasks for the right agents: a data engineer for
   the models, a tester for the tests, a security agent for privacy checks, and so on.

## Task cards

Each delegated task appears in the conversation as a card linked to its working channel in
[Discussions](../discussions/). Its status reads:

| Status | Meaning |
|---|---|
| Not started | Proposed only; no agent has been asked to do it |
| Queued | Waiting for an agent worker to pick it up |
| Waiting | Waiting for another agent to finish first, or for the PRD's approval |
| Running | An agent is working on it |
| Needs your input | The agent asked you a question; it resumes once you answer |
| Done / Failed / Cancelled | Finished, with the outcome |

## Conversations and attachments

- Conversations are private to your account. Search them, sort them, and group them by date.
- Attach files up to 10 MB, such as a PRD, a sample file or a screenshot.
- The **Context** panel on the right collects what the Council extracted from the
  conversation: the feature, its sources and its decisions.

## Which model answers

The Council runs on a large language model. In [Settings](../settings/) you choose between
the platform default and the providers the platform offers. What you write in the chat,
including attachment text such as a PRD, is sent to that provider to produce the answer.
See the [privacy policy]({{ site.baseurl }}/privacy/#ai-providers).
