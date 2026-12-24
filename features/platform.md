---
title: Platform
parent: Features
nav_order: 8
---

# Platform

The Platform page lists each component of SADP: what it does, why it was chosen, how you
sign in to it, and its live health. Cards for tools with a web interface link straight to
them.

![Platform components]({{ site.baseurl }}/assets/images/platform.png)

## Reading a card

- **Name and version**, and a **health dot**: available, maintenance, or unknown.
- **Purpose** and the reason it was chosen.
- **Sign-in**: *Native OIDC* means the tool signs you in with your SADP account.
  *oauth2-proxy* means the SADP sign-in protects it. *No browser auth* means it has no web
  interface, such as an engine used by other components.
- **Profile required**: the component is optional and only runs when that deployment
  profile is enabled, for example `ml` or `dagster`.

On the demo platform, Redpanda (streaming) and Qdrant (vector search) are currently stopped.
Their cards are still listed, but their links lead to an error page.

Filter by category: orchestration, storage, compute, streaming, security, monitoring or
transformation.

See [Analytics and operations tools](../tools/) for what each tool is for.
