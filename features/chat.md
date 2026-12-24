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

## Data class

Every conversation has a **data class**: how sensitive its content is. Choose it in the
selector next to the message box.

| Class | For | Models allowed |
|---|---|---|
| Public | Content already published | Any configured provider |
| Internal (default) | Specifications, code, sample data | Any configured provider |
| Sensitive | Real personal or confidential data | Private model only |
| Restricted | Health, financial or legally protected data | Private model only |

A **private model** runs in the EU or on the client's own servers.

- **Set the class before your first message.** The Council can also raise it, but only after
  reading a message, which has then already reached the provider.
- **The class can rise, never fall.** To work with less sensitive content, start a new
  conversation.
- **Without a private model, a sensitive or restricted message is refused.** It is neither
  saved nor sent, and your draft stays in the message box.
- **If the private model does not answer, you get an error.** The message never goes to
  another provider instead.
- **Agent tasks follow the class too.** A sensitive or restricted task fails with a clear
  message when no EU or on-premises model is available to the agents.

## Which model answers

The Council runs on a large language model. In [Settings](../settings/) you choose between
the platform default and the providers the platform offers. What you write in the chat,
including attachment text such as a PRD, is sent to that provider to produce the answer.
Sensitive and restricted conversations are the exception: they use only the private model,
whatever you chose in Settings.
See the [privacy policy]({{ site.baseurl }}/privacy/#ai-providers).
