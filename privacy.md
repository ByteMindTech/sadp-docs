---
title: Privacy policy
nav_order: 5
permalink: /privacy/
---

# Privacy policy

*Last updated: 24 December 2026*
{: .fs-3 .text-grey-dk-000 }

This policy explains what personal data the SADP demonstration platform at
**dashboard.bytemind.fr** (and its tools on `*.bytemind.fr`) processes, why, with whom it is
shared, and your rights. It describes what the platform actually does. If it changes, this
page changes too.

1. TOC
{:toc}

---

## Who is responsible

**ByteMind Consulting** is the data controller.
Contact for any privacy question or request: **[contact@bytemind.fr](mailto:contact@bytemind.fr)**.

## What we collect, and why

| Data | Where it comes from | Why |
|---|---|---|
| **Account**: username, e-mail, first and last name, password (stored hashed) | You, when you create an account | To sign you in and identify your actions |
| **GitHub profile**: GitHub username, name and e-mail | GitHub, if you choose *Continue with GitHub* and authorise it | To create and sign in to your account |
| **What you write**: chat messages, attachments, PRDs, answers to agents, approval decisions and their reasons | You | To provide the service: plan and build what you ask for, and keep the history of decisions |
| **Preferences**: language, theme, currency, time zone, date format, chat model | You, in Settings | To show the dashboard the way you chose |
| **Activity**: what you and the agents did, with time and feature (Timeline, Events, Notifications) | The platform | Audit trail, notifications, and the service itself |
| **Technical logs**: IP address, browser user agent, page requested, time | Your browser, when it calls the dashboard's server or a tool protected by single sign-on | Security and troubleshooting |

We do **not** use analytics, advertising or tracking tools, and we do not sell or rent your data.
We do not use your data to train AI models.

**Legal basis.** Processing your account and what you write is necessary to provide the
service you asked for (GDPR Art. 6(1)(b)). Technical logs rely on our legitimate interest in
keeping the platform secure (Art. 6(1)(f)).

## Cookies and browser storage

Only what is needed to sign you in and remember your choices. No consent banner is needed,
because nothing here tracks you.

| Name | Type | Purpose |
|---|---|---|
| `sadp_session` | Cookie and local storage | Keeps you signed in to the dashboard |
| `_sadp_oauth2` | Cookie (`.bytemind.fr`) | Single sign-on for the tools (Superset, Grafana, Airflow…) |
| `KEYCLOAK_SESSION`, `AUTH_SESSION_ID`, `KC_RESTART` and similar | Cookies (sign-in server) | The sign-in session itself |
| `sadp_user_settings:<id>`, `sadp_last_theme` | Local storage | Your preferences and theme, on this browser |
| `oauth_state`, `pkce_verifier:<state>` | Session storage | Protects the sign-in exchange; deleted when the tab closes |

A sign-in session ends after 2 hours of inactivity, and in any case after 24 hours.

## AI providers
{: #ai-providers }

SADP is built on large language models (LLMs). **When you use the Chat, the text you write, and
attachment text such as a PRD, is sent to an external LLM provider to produce the answer.**
The agents also send the context of their tasks to these providers. As of the date above,
the platform calls:

| Provider | Role | Where data may be processed |
|---|---|---|
| **OpenRouter** (United States) | Gateway: it forwards each request to the company hosting the chosen model, such as Z.ai for GLM models | Outside the EU, including the United States |
| **Anthropic** (United States) | The agents' default model provider | May be outside the EU |

The other providers listed in Settings (Qwen, Zhipu, Moonshot, MiniMax) are not configured on
this demo. Selecting one does not send your data to them; the request goes to the providers above.

These providers process the content under their own terms and privacy policies. Transfers
outside the EU rely on the safeguards those providers offer, such as the EU–US Data Privacy
Framework or standard contractual clauses.

**Data class.** Each conversation has a data class, *internal* by default. Once you mark a
conversation *sensitive* or *restricted*, its later messages can only go to a private model
hosted in the EU or on-premises. If none is available, the message is refused, and it is not
sent to the providers above. Messages sent before the change have already reached them. See
[Data class]({{ site.baseurl }}/features/chat/#data-class).

{: .warning }
> **Do not enter real personal data, customer data or confidential information in the Chat
> or in attachments.** This is a demonstration platform, and its pipeline uses synthetic data.
> Describe your data ("a column with customer e-mails") rather than pasting it.

Inside the data pipeline, personal fields are masked with a one-way SHA-256 hash when they
enter the Bronze layer. This applies to the data the pipeline processes, not to what you type in the Chat.

## Where your data is stored

On servers rented from **OVHcloud in France (EU)**, operated by ByteMind. Your messages,
attachments, preferences and activity are stored in the platform's database and files
there. The sign-in server (Keycloak) stores your account there too. Monitoring tools that
you open with single sign-on (Superset, Grafana, Airflow…) keep your username, name and e-mail
to show who you are.

This documentation site is hosted by **GitHub Pages** (GitHub, Inc., United States). GitHub may
log visitors' IP addresses to deliver and secure the site. See
[GitHub's privacy statement](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement).
The site itself loads no analytics or tracking.

## How long we keep it

| Data | Kept |
|---|---|
| Account, preferences, conversations, attachments, decisions, activity | As long as your account exists. Deleted on request (see below) |
| Technical logs | In rotating log files that are overwritten as they fill (at most about 150 MB per service), usually days to weeks |
| Sign-in events | Not stored: the sign-in server does not record login events |

## Who can see it

- **ByteMind** administrators, to operate and secure the platform.
- **Other users of the demo** can see shared, platform-wide views: the Timeline, Events,
  Discussions, Approvals and Costs, including feature names and your approval decisions with
  your name. **Your chat conversations are private** to your account.
- **The AI providers** listed above, for the content they process.
- **GitHub**, only if you sign in with GitHub. It learns that you authorised *ByteMind SADP*.

## Your rights
{: #your-rights }

Under the GDPR you have the right to **access** your data, **rectify** it, **erase** it,
**restrict** or **object** to its processing, and to **data portability**. To use any of them,
write to **[contact@bytemind.fr](mailto:contact@bytemind.fr)** from the e-mail address of your
account. We answer within one month.

To delete your account and its data, ask the same way. If you signed in with GitHub, you can
also revoke *ByteMind SADP* in your GitHub settings, under *Applications → Authorized OAuth Apps*.

If you think your data is mishandled, you can complain to the French data-protection
authority, the **CNIL** ([cnil.fr](https://www.cnil.fr)).

## Security

Access to the dashboard and the tools requires signing in. Passwords are stored hashed by the
sign-in server, traffic is encrypted (HTTPS), and secrets are kept out of the code. No system
is perfectly secure: in case of a breach affecting you, we will inform you and the CNIL as the
law requires.

## Children

The platform is meant for professionals and is not directed at children under 16.

## Changes

We update this page when the platform's processing changes, and update the date at the top.
