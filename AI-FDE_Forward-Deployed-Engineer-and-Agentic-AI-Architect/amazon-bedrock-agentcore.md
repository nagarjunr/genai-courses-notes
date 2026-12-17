# Amazon Bedrock AgentCore

**AgentCore** is a suite of AWS services, designed to work together, for building and deploying AI agents. People say "AWS Bedrock AgentCore", but the official name is **Amazon** Bedrock AgentCore (a pub-quiz detail).

## Why it exists

An AI agent is nothing special: a Python program (or any technology) that makes API calls to LLMs in the cloud and calls tools. You can already build and deploy one on AWS Lambda, in containers, or as any program you run in the cloud (see [Where the agent runs](where-the-agent-runs.md)).

But if you do that repeatedly you do the same work each time: set up AWS permissions for each function, associate API keys, configure MCP servers, deal with regions. AgentCore turns that into **standardised, optimised services** that share common components. It takes away much of the "grotty" AWS configuration around permissions and regions.

Agents can run on AWS **without** any of it. The lecturer's production-track course starts with Lambda and adds AgentCore afterwards.

## The services

```mermaid
flowchart LR
    GW["<b>Gateway</b><br/>APIs to MCP tools,<br/>model routing"] ~~~ PO["<b>Policy</b><br/>rules on every<br/>tool call"] ~~~ ID["<b>Identity</b><br/>which agent,<br/>which keys"] ~~~ OB["<b>Observability</b><br/>logs and traces<br/>in CloudWatch"] ~~~ ME["<b>Memory</b><br/>long-term memory<br/>for agents"] ~~~ RU["<b>Runtime</b><br/>serverless hosting<br/>for the agent"]
    style GW fill:#fdf0c8,stroke:#c9a640,color:#4a3d10
    style PO fill:#fbddd3,stroke:#d08a72,color:#4a2a20
    style ID fill:#d6ecf5,stroke:#5a9bb5,color:#1f3a4a
    style OB fill:#e2f0d9,stroke:#8fb87a,color:#26401a
    style ME fill:#ece0f5,stroke:#a98bc4,color:#33204a
    style RU fill:#f5d6e4,stroke:#c98aa8,color:#4a2035
```

Bolt-on features keep arriving: a harness, evaluations, a code interpreter, a browser, web search and payments.

| Service | What it does |
| --- | --- |
| **Gateway** | Turns APIs into MCP tools, and does model routing (see [API, MCP and model gateways](api-mcp-and-model-gateways.md)). |
| **Policy** | Checks rules every time an agent tries to make a tool call. |
| **Identity** | Manages which agent is doing what, and which API keys each can access. |
| **Observability** | Logging in AWS CloudWatch, set up so agents can be observed there. Langfuse remains an alternative (see [Observability with Langfuse](observability-with-langfuse.md)). |
| **Memory** | Organises long-term memories for agents (see [Agent memory](agent-memory-with-agentic-rag-over-mcp.md)). |
| **Runtime** | Runs your agent with serverless hosting. The lecturer calls it perhaps the most important. |
| **Harness** | Like Claude Managed Agents: runs the Claude Agent SDK in the cloud as a managed agent. |
| **Evaluations** | Built-in scoring of agents (Langfuse also does this). |
| **Code interpreter, browser, web search, payments** | Sandboxed code execution, a cloud web browser, search, and agent payments. More arrive all the time. |

## What you gain beyond productivity

It is very productive, but also drives **consistency and sharing** across an enterprise:

- a common gateway, one way to connect to the outside world
- common standard policies
- standardised observability
- memory that can be shared across teams, so information can be combined across parts of the firm

## Trade-offs

It is towards the **heavyweight** end of the gateway scale: lock-in, cost, and a layer that is still changing. It makes the most sense when the client already uses AWS and wants those standard services. See [API, MCP and model gateways](api-mcp-and-model-gateways.md#lightweight-or-heavyweight) and [Where the agent runs](where-the-agent-runs.md).

## Common pitfalls

- Believing agents need AgentCore to run on AWS. They do not.
- Forgetting the lock-in: moving away later is a big job.
- Treating the service list as fixed. New features keep arriving.

## Vocabulary

- **Serverless:** hosting where the cloud runs your code on demand, with no servers to manage.
- **CloudWatch:** AWS's logging and monitoring service.
- **Harness (AgentCore):** a managed runtime for an agent loop.

## Related

[API, MCP and model gateways](api-mcp-and-model-gateways.md) · [Where the agent runs](where-the-agent-runs.md) · [Systems architecture around the agent](systems-architecture-around-the-agent.md) · [Agent security: three risks](agent-security-three-risks.md)
