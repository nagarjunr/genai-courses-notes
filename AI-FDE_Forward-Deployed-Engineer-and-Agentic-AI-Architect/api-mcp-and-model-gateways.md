# API, MCP and model gateways

A **gateway** is common infrastructure that becomes your front door: to the outside world, and also to services inside the enterprise. It is one of the few architecture decisions the lecturer says is worth agreeing **up front**, rather than deferring until after experiments. Many enterprises are investing heavily in common AI gateways. It is the "gateways" layer in [Systems architecture around the agent](systems-architecture-around-the-agent.md).

## Three gateways

```mermaid
flowchart LR
    A["<b>API gateway</b><br/>The front door to a company's APIs<br/>Keys, rate limits and logs<br/><i>Azure API Management, AWS API Gateway, Kong</i>"]
    M["<b>MCP gateway</b><br/>Turns APIs into tools for agents<br/>Who can call which tool<br/><i>AWS AgentCore Gateway, MuleSoft Agent Fabric</i>"]
    L["<b>Model gateway</b><br/>One API in front of many models<br/>Budgets and fallbacks<br/><i>AWS AgentCore Gateway, OpenRouter, LiteLLM</i>"]
    A ~~~ M ~~~ L
    style A fill:#d6ecf5,stroke:#5a9bb5,color:#1f3a4a
    style M fill:#fdf0c8,stroke:#c9a640,color:#4a3d10
    style L fill:#e2f0d9,stroke:#8fb87a,color:#26401a
```

| Gateway | What it is | Why you want it |
| --- | --- | --- |
| **API gateway** | Not AI-specific. Companies have had one for a long time. A front door for external integrations and for exposing internal services. | Manage keys, logs and rate limiting across every API any product connects to. |
| **MCP gateway** | A place that holds a set of tools for agents. Tools map to API endpoints, or to other MCP servers. | Control which agent can access which tool, with what scopes, and manage permissions. |
| **Model gateway** | One place to route requests to different LLMs. | Configure the supported models, budgets and fallbacks. Like [OpenRouter](openrouter-providers.md), but dedicated to your enterprise. |

LiteLLM is known as a lightweight abstraction layer, but it can also run as a **proxy**, and then it is effectively a model gateway.

The lecturer compares it to the 2007 iPhone launch: three products (an iPod, a phone, an internet communicator) that turned out to be one device. Many products now do all three gateway jobs together.

## What you meet in industry

Ranked by how much they are used in **AI projects** (not as plain API gateways), using the slide's evidence:

| # | Product | Notes |
| --- | --- | --- |
| 1 | **AWS Bedrock AgentCore Gateway** | Does all three. More US job adverts mention AgentCore than Azure API Management or Kong. The likely number one, depending on whether the client already uses AWS. |
| 2 | **Azure API Management** (established API platform) | Predates AI and is Azure's one-stop shop for API access, now also the place for AI gateway work. In use as an AI gateway at 1,200+ enterprises by Microsoft's count (Nov 2025). AWS has an equivalent API Gateway. |
| 3 | **Databricks Unity AI Gateway** | Thousands of customers by Databricks' count, often on by default. |
| 4 | **Kong AI Gateway** (established API platform) | Cloud-independent. Hundreds of AI Gateway customers by Kong's count (Aug 2026). |
| 5 | **Prisma AIRS AI Gateway (Portkey)** | Bought by Palo Alto Networks to secure AI traffic (May 2026). |
| Early | Apigee, MuleSoft Agent Fabric, Cloudflare AI Gateway, Bifrost | Newer, still maturing. |
| Developer favourites | LiteLLM, OpenRouter, Composio | More consumer-oriented, a subset of the job. The lecturer uses and likes Composio. |

It is a fast-moving space, so treat the list as a snapshot.

## Gateways side by side

✅ yes, ◐ partial (preview, experimental or limited), blank no.

| Product | LLM router | API gateway | MCP gateway, external | MCP gateway, internal |
| --- | --- | --- | --- | --- |
| AgentCore Gateway | ✅ | ◐ | ◐ | ✅ |
| Azure API Management | ✅ | ✅ | | ✅ |
| Databricks AI Gateway | ✅ | | ◐ | ✅ |
| Kong | ✅ | ✅ | | ✅ |
| Prisma AIRS (Portkey) | ✅ | | ◐ | ✅ |
| Apigee | ✅ | ✅ | | ✅ |
| MuleSoft | ✅ | ✅ | ✅ | ✅ |
| Cloudflare | ✅ | ◐ | | ✅ |
| Bifrost | ✅ | | | ✅ |
| LiteLLM | ✅ | ◐ | | ✅ |
| OpenRouter | ✅ | | | |
| Composio | | | ✅ | ◐ |

Reading it: every product except Composio is an LLM router. Many are also API gateways. Most are **internal** MCP gateways (set up internal tools behind one interface), and only some support **external** MCP.

## Lightweight or heavyweight

```mermaid
flowchart LR
    K["<b>Key check in the app</b><br/>a few lines of code"] --> R["<b>Model router</b><br/>OpenRouter or LiteLLM"] --> AC["<b>AgentCore Gateway</b><br/>tools, models and a Policy"] --> P["<b>API management platform</b><br/>Kong or Azure API Management"]
    style K fill:#e2f0d9,stroke:#8fb87a,color:#26401a
    style R fill:#eaf3d4,stroke:#a8c07a,color:#33401a
    style AC fill:#fdf0c8,stroke:#c9a640,color:#4a3d10
    style P fill:#fbe3c8,stroke:#d09a5a,color:#4a3010
```

| | Lightweight (left) | Heavyweight (right) |
| --- | --- | --- |
| Pros | Quick, cheap and easy to replace. | Policy, catalog and audit in one place. |
| Cons | Controls are repeated in every app. | Cost, lock-in, and a layer that is still changing. |

The lecturer's advice: this is infrastructure worth investing in, but he leans towards lighter weight, and always asks **how hard it would be to migrate off**. Innovations come along, the world changes, MCP might be replaced by something else. A light integration is easy to move. AgentCore sits towards the heavy end: it is an all-in solution that ticks many boxes, migrating away is a big deal, and if it matches the client's requirements, going all-in is entirely sensible. Pick the one that works best for the client.

## Common pitfalls

- Choosing a heavyweight platform without asking what migrating away would cost.
- Treating gateways as an AI-only question when the client already runs an API gateway that can do the job.
- Repeating key checks and limits in every app because there is no common gateway.
- Reading "partial" support (preview, experimental) as production-ready.
- Deciding the gateway late. Unlike most architecture choices, agree it early.

## Vocabulary

- **Gateway:** a common entry point that applies keys, limits, routing and logging.
- **LLM router:** routes requests to different models.
- **Proxy (LiteLLM):** running a library as a standalone service in front of models.
- **Internal / external MCP gateway:** one that exposes your own tools, versus one that connects to outside MCP servers.

## Related

[Amazon Bedrock AgentCore](amazon-bedrock-agentcore.md) · [Systems architecture around the agent](systems-architecture-around-the-agent.md) · [Agent security: three risks](agent-security-three-risks.md) · [OpenRouter providers](openrouter-providers.md) · [MCP architecture](mcp-architecture.md) · [Best practices](best-practices.md)
