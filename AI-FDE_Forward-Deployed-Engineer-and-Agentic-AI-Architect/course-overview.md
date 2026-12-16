# Course Overview: Everything You Can Do

The course slide "Everything you can do" shows the topics and technologies for each of the three weeks. Each week builds one skill set from [the FDE roadmap](fde-role-and-roadmap.md): AI engineering, AI architecture, then forward deployed engineering. At the end of Week 2 the lecturer had covered 67% of the program, and Week 3 was shown as "coming right up".

```mermaid
flowchart LR
    subgraph W1["Week 1: AI Engineering"]
        direction TB
        T1["Agent loops and tools, frontier LLMs, model selection, agent frameworks,<br/>coding agents, the ADLC, open-source and local models, token cost,<br/>context engineering, harness engineering"]
        K1["Tech: OpenAI SDK, OpenRouter, LangChain, Claude Code, Claude Agent SDK"]
    end
    subgraph W2["Week 2: AI Architecture"]
        direction TB
        T2["System design, agent architecture, evals and observability, cost and speed trade-offs,<br/>agentic RAG and memory, MCP, durable state, human in the loop, swarms, self-improvement"]
        K2["Tech: Langfuse, Qdrant / vector db, MCP, LangGraph, Supabase"]
    end
    subgraph W3["Week 3: Forward Deployed Engineering"]
        direction TB
        T3["Customer discovery, governance and compliance, security and guardrails,<br/>API and MCP gateways, enterprise context layer, enterprise integrations,<br/>cloud infrastructure, production deployment, operational handover, adoption"]
        K3["Tech: serverless, AWS AgentCore Gateway, Policy, Memory and Runtime"]
    end
    W1 --> W2 --> W3
    style W1 fill:#e6f4ea,stroke:#9bc5a8
    style W2 fill:#fff4d6,stroke:#e0c26a
    style W3 fill:#fde8e0,stroke:#e3a592
```

Week 3 is the only week built on one cloud: its technologies are **serverless** and four **AWS AgentCore** services (Gateway, Policy, Memory, Runtime). The week 3 topics are about half business (discovery, governance, handover, adoption) and half technical (security, gateways, context layer, deployment).

## Related

- [What is an FDE? The role and the roadmap](fde-role-and-roadmap.md): the three skill sets and two kinds of experience.
- [Course resources and further reading](course-resources.md): the course's links by week and day.
- [Index of notes](README.md): the roadmap with a note for each topic.
