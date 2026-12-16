# Where the Agent Runs: Three Ways to Host an Agent

Once an agent is built, where does it actually run? This causes a lot of confusion. There are broadly three places, and the lecturer's advice is to start with the simplest.

## The three options

```mermaid
flowchart LR
    A["<b>1 Your own infrastructure</b><br/>AWS Lambda, ECS, Cloud Run,<br/>Kubernetes, Render<br/><i>Any framework and model.<br/>State and scaling are yours.</i>"]
    B["<b>2 A managed runtime</b><br/>AWS AgentCore Runtime, Google Agent Runtime,<br/>Microsoft Foundry, LangSmith Deployment<br/><i>Any framework and model.<br/>Memory and identity built in.</i>"]
    C["<b>3 The model lab runs the agent</b><br/>Claude Managed Agents,<br/>OpenAI Agents API<br/><i>The lab's own harness.<br/>Only the lab's models.</i>"]
    A -- "more built-in features,<br/>less control" --> B -- "more built-in,<br/>most locked in" --> C
    style A fill:#e6f4ea,stroke:#7fbf93
    style B fill:#fff4d6,stroke:#e0c26a
    style C fill:#fde8e0,stroke:#e3a592
```

### 1. Your own infrastructure (start here)

An agent is, at the end of the day, **a piece of software**: a Python program making many calls out to the cloud (LLM calls to a provider, an internal gateway or an internal inference platform). It is heavily **I/O bound**, so deploy it wherever you deploy Python programs today:

- an AWS **Lambda** serverless function, or ECS;
- **Cloud Run** on GCP;
- **Kubernetes**, wherever it runs;
- **Render**, if you have a container and want a free or cheap deployment.

**Scaling worries.** Many people ask what happens when they need swarms of agents. The agent's own work is light: it loops with tools and calls your gateway. The heavy lifting is on the other side: LLM inference (cloud or internal), and tool calls such as RAG and vector queries. Scaling the agent code is usually simple, especially behind something like **FastAPI**, and can be done massively.

### 2. A managed runtime

Offerings such as **Amazon Bedrock AgentCore** (the full name; usually "AgentCore"), **Google Agent Runtime** (the new, shorter name; it used to be a long Vertex AI name), **Microsoft Foundry**, and LangChain's **LangSmith Deployment** (formerly LangGraph Platform).

The lecturer's view: running and scaling agents is a bit of a red herring. What makes them useful is **the other stuff**: identity management, memory management, and extra permissions and security. AgentCore also comes with a gateway, memory and other parts that let you build a full agent architecture easily. It is popular, so **Week 3 uses AgentCore** for hands-on practice.

### 3. The model lab runs the agent

Labs such as Anthropic and OpenAI offer managed runtimes, for example **Claude Managed Agents**, where Claude runs on the lab's hardware in the lab's sandbox, configured the way the lab wants. Part of the agent loop is decided by the lab too, which has other benefits.

This is the option the lecturer has the **hardest time seeing the value** in, especially for enterprises, which are much more likely to pick option 1 or 2.

## Which to choose

| | Own infrastructure | Managed runtime | Lab runs it |
| --- | --- | --- | --- |
| Frameworks and models | Any | Any | The lab's harness and models only |
| State and scaling | Yours | Platform helps | The lab's |
| Memory and identity | You build | Built in | Lab-provided |
| Complexity | Simplest | Medium | Least to run, but locked in |

The lecturer's mindset is that **simpler is better**: prefer option 1, or option 2 when you will benefit from the extra features (that is what AgentCore shows this week).

## Common pitfalls

- **Treating an agent as special infrastructure.** It is a Python program; deploy it like one.
- **Fearing agent scalability.** The agent is I/O bound. The gateway, inference and tools do the heavy work.
- **Picking a managed runtime for scaling alone.** Its value is identity, memory and permissions.
- **Lock-in with a lab-run agent.** You get the lab's harness and only its models.

## Related

- [Systems architecture around the agent](systems-architecture-around-the-agent.md)
- [The spectrum of agent frameworks](agent-frameworks.md)
- [Durable execution and LangGraph](durable-execution-and-langgraph.md)
- [Best practices](best-practices.md)
