# Durable Execution and LangGraph

Week 2 Day 3 is the move from pilot to production. This note explains **durable execution** (a run that can stop part way and carry on from where it left off) and introduces **LangGraph**, the framework and runtime built for it. Later notes cover its two main features in more depth: durable state and human in the loop.

## What you should be able to do by the end of the day

- Build agent workflows that are **durable**.
- Build **stateful** agents with LangGraph and Supabase (a free, production-calibre database for this course; SQLite would also work).
- Put a **human in the loop** for the bigger decisions.
- **Recover from crashes** and keep the progress made so far.
- Guarantee you do not do something twice, such as paying a claim twice.

## What durable execution is

An autonomous agent in a loop calling tools feels like the wild west. If you press Ctrl-C in the middle of an agent loop, you have no idea what it was doing. Durable execution is the opposite: a workflow that can stop halfway and then continue from where it left off, **reliably**.

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 380, "nodeSpacing": 25, "rankSpacing": 30}}}%%
flowchart LR
    D["Durable execution<br/>a run that can stop part way<br/>and carry on from where it left off"]
    D --- A["Agents run for a long time<br/>a queue of claims can take hours"]
    D --- B["Things fail along the way<br/>rate limits, timeouts and restarts"]
    D --- C["People take time to reply<br/>a handler might approve tomorrow"]
    D --- E["Servers come and go<br/>cloud runtimes stop idle sessions"]
    classDef blue fill:#dbeafe,stroke:#3b82f6,color:#1e3a5f
    classDef green fill:#dcfce7,stroke:#22c55e,color:#14532d
    classDef yellow fill:#fef3c7,stroke:#f59e0b,color:#78350f
    classDef salmon fill:#fee2e2,stroke:#ef4444,color:#7f1d1d
    class D blue
    class A green
    class B yellow
    class C salmon
    class E grey
    classDef grey fill:#f1f5f9,stroke:#64748b,color:#1e293b
```

| Reason | Detail |
| --- | --- |
| **Agents run for a long time** | If the claims queue grows from 25 to 25,000, the run may go overnight, not minutes. |
| **Things fail along the way** | Technical failures (rate limits, timeouts, servers going down) and business-logic failures. |
| **People take time to reply** | A human approver may be slow, on vacation, or answer the next day. The workflow must wait asynchronously (not in the programming sense, but because a person may not be there). A simple loop handles this badly. |
| **Servers come and go** | They go down and you must recover gracefully. Cloud runtimes stop idle sessions. |

### Four no-brainers, now with unreliable agents

These four problems are true of all production batch software, so nothing here is new. The point is that they apply just as much to agentic AI, **if not more**, because agents are stochastic and probabilistic: they sample likely tokens, may give a different outcome each time, and are unreliable and unpredictable. So the question is how to do the four basics in a world where the workers are unreliable.

## LangGraph

LangChain's team saw this problem early, which led them to build **LangGraph**. It is a **low-level agent framework** (you build agents with it) and an **agent runtime** (you execute agents on it), designed for long-running, **stateful** agents (the state persists), running perhaps all night or for a week.

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 380, "nodeSpacing": 25, "rankSpacing": 30}}}%%
flowchart LR
    S(["START"]) --> M["model"]
    M --> E(["END"])
    M <--> T["tools"]
    classDef green fill:#dcfce7,stroke:#22c55e,color:#14532d
    classDef yellow fill:#fef3c7,stroke:#f59e0b,color:#78350f
    classDef grey fill:#f1f5f9,stroke:#64748b,color:#1e293b
    class M green
    class T yellow
    class S,E grey
```

### You already use it

Since Week 1, LangChain's `create_agent` has built a LangGraph graph behind the scenes, like a wizard: you give it a few settings and it sets up the graph. That is why Langfuse traces show "LangGraph" (see [Observability with Langfuse](observability-with-langfuse.md)). The graph above is what `create_agent` builds: START, a model node, a tools node it can loop through, and END.

### Dependency graphs

A graph here is a **dependency graph**, a very common structure in computer science. You describe a workflow as steps that depend on each other: what must run first, what runs after. LangGraph lets you design this yourself in detail, and `create_agent` is the simple, higher-level way to use it without the gory detail. Today you build graphs yourself.

### What is different

| Feature | Meaning |
| --- | --- |
| **Graphs you design yourself** | Lay out the workflow and its dependencies explicitly. |
| **Durable execution** | Runs so that steps do not run twice and you can pick up where you left off. State is persistent. |
| **Human in the loop** | The graph can pause for someone to approve. You can build this in any framework by hand, but it ends up hokey and you are never sure you track everything. LangGraph gives you that discipline out of the box. |
| **Streaming and memory** | These are common to other frameworks too, so they are not what is special. |

### Traction and alternatives

- **Traction (from the slide):** 43 million downloads last month, 42 thousand GitHub stars, used by Klarna, Uber and J.P. Morgan. It was the framework named most often in the FDE job postings the lecturer reviewed. People see durability as the Achilles heel of production agents, so choosing a framework whose core strength is durable workflows gives comfort.
- **Similar frameworks:** OpenAI Agents SDK, Google ADK, CrewAI, Pydantic AI.
- You can do anything in LangGraph in the others, and the reverse. Google ADK's latest version has some dependency-graph features, and CrewAI has **Flows**. You can also add a generic dependency-graph library to any framework. LangGraph simply builds this into its foundations.

Today's two focus features are **durable execution** and **human in the loop**.

## Common pitfalls

- **Treating agents like normal functions.** A long agent run will fail or pause. Plan for it before production.
- **Thinking `create_agent` and LangGraph are different things.** `create_agent` is a LangGraph graph with settings.
- **Building human approval by hand in a loop.** It is easy to lose track of state. Use a runtime that supports pausing.
- **Picking a framework for its popularity alone.** Choose it because its strength matches your problem (my addition).

## Vocabulary

| Term | Meaning |
| --- | --- |
| Durable execution | A run that can stop part way and resume reliably from where it left off. |
| LangGraph | LangChain's low-level framework and runtime for long-running, stateful agents. |
| Agent runtime | The thing that executes agents, as opposed to the framework you build them with. |
| Stateful | The agent keeps a state that persists. |
| Dependency graph | Steps and the dependencies between them (what must run before what). |
| Human in the loop | The workflow pauses for a person to approve or decide. |
| Supabase | A hosted database used in the course to store LangGraph state. |

## Related

- [Building an agent with LangChain create_agent](langchain-create-agent.md): the wizard on top of LangGraph.
- [The spectrum of agent frameworks](agent-frameworks.md): where LangGraph sits among frameworks.
- [Agent memory with agentic RAG over MCP](agent-memory-with-agentic-rag-over-mcp.md): the previous day.
- [What is an FDE? The role and the roadmap](fde-role-and-roadmap.md): LangGraph in the job postings.
