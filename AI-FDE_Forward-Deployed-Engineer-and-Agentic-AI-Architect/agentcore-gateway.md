# AgentCore Gateway: one list of tools for the agent

The **Amazon Bedrock AgentCore Gateway** sits between an agent and everything the agent can call. The agent talks to it over **MCP**, and sees **one list of tools**. Behind that list the gateway checks who is calling, applies rules, and reaches the real system. This note is the mental model for it. For the wider landscape see [API, MCP and model gateways](api-mcp-and-model-gateways.md), and for the suite it belongs to see [Amazon Bedrock AgentCore](amazon-bedrock-agentcore.md).

## How a tool call goes through

```mermaid
flowchart LR
    AG["<b>Agent</b><br/>MCP client"] -- "MCP over<br/>streamable HTTP" --> GW["<b>AgentCore Gateway</b><br/>1 Inbound auth: IAM or OAuth token<br/>2 Policy: Cedar rules on every call<br/>3 Outbound auth: API key, OAuth or IAM"]
    GW -- "HTTPS" --> EX["<b>External API</b><br/>described by OpenAPI"]
    GW -- "Invoke" --> LA["<b>Lambda function</b><br/>your own code on AWS"]
    GW -- "MCP" --> MS["<b>MCP server</b><br/>yours or a vendor's"]
    style AG fill:#d6ecf5,stroke:#5a9bb5,color:#1f3a4a
    style GW fill:#fdf0c8,stroke:#c9a640,color:#4a3d10
    style EX fill:#e2f0d9,stroke:#8fb87a,color:#26401a
    style LA fill:#fbddd3,stroke:#d08a72,color:#4a2a20
    style MS fill:#ece0f5,stroke:#a98bc4,color:#33204a
```

The gateway does three things:

1. **Inbound authentication.** Is this agent who it says it is? Usually AWS IAM (signed requests), or an OAuth token.
2. **Policy.** Is this agent allowed to call this tool with these inputs? Rules are written in **Cedar**, an open-source policy language created by Amazon. See [Defence in depth with Cedar](defence-in-depth-guardrails-with-cedar.md).
3. **Outbound authentication.** Once the call is allowed, the gateway attaches the credentials the target needs (an API key, OAuth, or IAM), so the agent never holds them.

## Three kinds of target

| Target | What it is | Typical use |
| --- | --- | --- |
| **External API** (HTTPS) | An endpoint described by an OpenAPI spec, with a key added by the gateway. | A third-party API such as a model provider. |
| **Lambda function** (Invoke) | Your own code on AWS, invoked directly. | Write the code, make it a Lambda, and it is exposed to the agent as a tool. |
| **MCP server** (MCP) | Another MCP server, yours or a vendor's. | Use someone else's tools with your auth and policy checks in one place, instead of connecting the agent directly. |

### MCP appears twice

"The gateway talks MCP" can mean two things: **the agent connects to the gateway over MCP** (the standard way to give an agent tools), and **the gateway can connect out to an MCP server** as one of its targets. They are separate links.

## Why it matters in an enterprise

The agent just sees one list of tools, stitched together from APIs, Lambda functions and MCP servers. A **central team** can decide which external MCP servers, internal MCP servers, shared APIs (such as a model API) and common Lambda tools to expose, and set up access once for every agent. That is the "gateways" layer of [Systems architecture around the agent](systems-architecture-around-the-agent.md).

## Turning an endpoint into a tool

An endpoint in your app becomes a tool the agent can use. A FastAPI route like this:

```python
@app.post(
    "/api/claims/{claim_id}/payment",
    operation_id="pay_claim",
)
def pay_claim(claim_id: str, request: PaymentRequest):
    """Pay an approved claim its payout once, unless it needs a handler's sign-off."""
```

appears to the agent as a tool named `undercover-app___pay_claim`, with the docstring as its description and `claim_id` and `amount` as its inputs. The name is the gateway **target name**, three underscores, then the `operation_id`. So the quality of the **operation ID and docstring** is the quality of the tool description the model reads. See [Tool calling](tool-calling.md).

### What happens on each call

```mermaid
flowchart LR
    S["<b>SigV4 checked</b><br/>who is calling"] --> P["<b>Policy decides</b><br/>may they do this"] --> K["<b>API key added</b><br/>by the gateway"] --> R["<b>Runs on Lambda</b><br/>the app handles it"]
    style S fill:#d6ecf5,stroke:#5a9bb5,color:#1f3a4a
    style P fill:#fbddd3,stroke:#d08a72,color:#4a2a20
    style K fill:#fdf0c8,stroke:#c9a640,color:#4a3d10
    style R fill:#e2f0d9,stroke:#8fb87a,color:#26401a
```

**SigV4** is AWS request signing. Roughly: SigV4 is **authentication** (is this who they say?), and Policy is **authorization** (are they allowed?). That is a slight oversimplification, because a coarse authorization check also happens at the SigV4 step, but it is a useful way to keep the two concerns apart.

## An example layout: an app on Lambda behind the gateway

```mermaid
flowchart LR
    NB["<b>Notebook or agent</b><br/>calls the agent's tools<br/>through the Gateway"] --> GW["<b>AgentCore Gateway</b><br/>Policy and Identity"] -- "API key" --> APP["<b>App on Lambda</b><br/>the API and the dashboard"]
    AG["<b>Agent and backend</b><br/>on your laptop,<br/>calling the backend with the API key"] --> DB[("<b>Supabase</b><br/>records, checkpoints,<br/>sign-in")]
    APP --> DB
    NB ~~~ AG
    style NB fill:#d6ecf5,stroke:#5a9bb5,color:#1f3a4a
    style GW fill:#fdf0c8,stroke:#c9a640,color:#4a3d10
    style APP fill:#e2f0d9,stroke:#8fb87a,color:#26401a
    style AG fill:#ece0f5,stroke:#a98bc4,color:#33204a
    style DB fill:#f1f5f9,stroke:#64748b,color:#1e293b
```

One shared database serves both the laptop and Lambda, so records stay consistent whichever side handles a call (see [Supabase](supabase-database-and-auth.md)).

## Common pitfalls

- Confusing the two MCP links, then asking the wrong question when something fails.
- Weak operation IDs and docstrings, so the model picks or fills tools badly.
- Treating SigV4 as the whole security story. It says who, not what they may do.
- Giving the agent the downstream API key instead of letting the gateway attach it.
- Putting a control only at the gateway. See [Defence in depth with Cedar](defence-in-depth-guardrails-with-cedar.md).

## Vocabulary

- **Target:** a system registered behind the gateway (API, Lambda or MCP server).
- **Inbound / outbound auth:** how the caller proves itself to the gateway, and how the gateway proves itself to the target.
- **SigV4:** the AWS signature scheme for authenticating API requests.
- **OpenAPI:** a standard description format for an HTTP API.
- **Cedar:** an open-source policy language from Amazon.

## Related

[Amazon Bedrock AgentCore](amazon-bedrock-agentcore.md) · [API, MCP and model gateways](api-mcp-and-model-gateways.md) · [Defence in depth with Cedar](defence-in-depth-guardrails-with-cedar.md) · [Agent security: three risks](agent-security-three-risks.md) · [MCP architecture](mcp-architecture.md)
