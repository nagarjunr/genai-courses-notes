# Agent Teams, Swarms and Fleets

Three buzzwords that are everywhere. This note says what each usually means, how they differ from sub-agents, why you would use them, and what the lecturer thinks of the hype. The terms are **evolving and hype-y**: people use "swarm" to mean almost anything, so there is no single strict definition. What follows is the generally understood meaning.

Week 2 Day 4 aims to let you: distinguish teams, swarms and fleets, confidently run a swarm of agents with LangGraph (using its strengths to stay in control), handle rate limits, connection caps and retries at scale, and measure quality, cost and speed on an eval scoreboard.

## The three terms at a glance

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 380, "nodeSpacing": 25, "rankSpacing": 30}}}%%
flowchart TB
    T["Team<br/>a few agents coordinated on one task<br/>example: Claude Code agent teams, a lead and teammates share a task list"]
    S["Swarm<br/>many agents working in parallel<br/>example: Kimi Agent Swarm, up to 100 sub-agents at once"]
    F["Fleet<br/>every agent a business runs and governs<br/>example: LangSmith Fleet, one place to manage every agent"]
    T ~~~ S ~~~ F
    classDef t fill:#dcfce7,stroke:#22c55e,color:#14532d
    classDef s fill:#fef3c7,stroke:#f59e0b,color:#78350f
    classDef f fill:#fee2e2,stroke:#ef4444,color:#7f1d1d
    class T t
    class S s
    class F f
```

| | Team | Swarm | Fleet |
| --- | --- | --- | --- |
| **Size** | A few (three or four) | Very many (20, 30 or 100) | All the agents of an organisation |
| **Shape** | Different agents with different roles, collaborating on one bigger task | Often **the same agent** replicated, each on a different task in parallel | A roster or "org chart" of agents |
| **Example** | Claude Code agent teams | Kimi Agent Swarm (Moonshot AI, up to 100 agents, powered by Kimi K2.5) | LangSmith Fleet |
| **Main point** | Coordination | Parallel scale | Management and governance |

### Agent team

Several agents collaborate to solve a task, each with specific jobs. In Claude Code, for example, it might spawn a front-end developer, a back-end developer, a QA tester and a DevOps engineer.

- One agent is usually the **manager** or **lead**: it chooses who does what.
- They share a **central task list** that shows who works on what.
- They **communicate**, as simply as updating shared markdown files, or with tools to message another agent.
- There is **no magic**: it is just prompts and tools. Instead of one LLM with one prompt, several LLMs have different prompts and can coordinate.

**Not a sub-agent.** A sub-agent is a fixed, tightly scoped delegation ("search the web and summarise"), returning a result to the caller. In an agent team the teammates are separate LLM-in-a-loop processes. Claude's own diagram contrasts the two:

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 380, "nodeSpacing": 25, "rankSpacing": 30}}}%%
flowchart LR
    subgraph SA["Subagents: report results back"]
        direction TB
        M1["Main agent"] --> A1["Subagent"] --> R1(["Result"]) -.-> M1
        M1 --> A2["Subagent"] --> R2(["Result"]) -.-> M1
    end
    subgraph AT["Agent teams: share a task list and talk to each other"]
        direction TB
        M2["Main agent (team lead)"] -->|"spawn team, assign tasks"| TL["Shared task list"]
        TL <-->|"communicate and claim tasks"| T1["Teammate"]
        TL <-->|"communicate and claim tasks"| T2["Teammate"]
        T1 <-->|"communicate"| T2
    end
    SA ~~~ AT
    classDef m fill:#fee2e2,stroke:#ef4444,color:#7f1d1d
    classDef s fill:#fef3c7,stroke:#f59e0b,color:#78350f
    classDef l fill:#dbeafe,stroke:#3b82f6,color:#1e3a5f
    classDef t fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    classDef r fill:#f1f5f9,stroke:#64748b,color:#1e293b
    class M1,M2 m
    class A1,A2 s
    class TL l
    class T1,T2 t
    class R1,R2 r
```

### Agent swarm

"Swarm" usually means two things: **a very large number of agents**, and **mostly copies of the same agent** on different tasks in parallel. For example, replicating the claims agent 25 times so all 25 claims are processed at once. Kimi's version has agents that self-coordinate on different tasks rather than identical ones, but the idea of a large crowd is the same. Kimi's own text describes it as hiring a CEO who finds researchers, analysts and fact-checkers on the spot, which is heavily anthropomorphised.

### Agent fleet

Most often a fleet is **an organisation's roster of agents**: like HR records or an org chart for every agent that works for the company, and how they relate. **LangSmith Fleet** is LangChain's product for managing all of an organisation's agents in one place. It looks like a set of configurable co-pilots for teams, aimed at a business audience, with pre-built agents such as an executive assistant and a software engineer, plus security and control.

**Product naming.** LangChain has LangChain, LangGraph and LangSmith. LangSmith is their observability platform (the equivalent of Langfuse), and the brand now also covers running agents. Deploying a LangGraph graph on LangChain's infrastructure used to be the LangGraph platform and is now the **LangSmith platform**.

## Why use them

- **Speed (the most immediate goal):** doing a lot in parallel. 25 claim agents together can clear 25 claims in the time it takes to do one.
- **Complexity of task (the more interesting goal):** if many LLMs in loops with tools can collaborate effectively, you may solve **harder problems**.

## The lecturer's caution

He dislikes over-anthropomorphising agents: giving them human roles and responsibilities, rostering them, putting them on an org chart. His preference is to **start from the business problem** and split into agents because that solves the problem better, not because it mirrors a human team. The org-chart answer may sometimes be right, but it is not a good place to *start*. As an FDE, steer clients toward agents with focused tasks and for the right reasons. The fleet framing can still be useful to business people for explaining what agents can do. This matches [Three traps in designing agentic systems](three-traps-of-agentic-architecture.md) and [When to split into multiple agents](when-to-use-sub-agents.md).

## Common pitfalls

- **Taking the words literally.** "Team", "swarm" and "fleet" are loose, so ask what a vendor actually means.
- **Confusing sub-agents with teams.** Sub-agents report back. Teams share a task list and talk to each other.
- **Building an org chart first.** Start with the problem and add agents only when they improve the measured result.
- **Expecting magic from coordination.** It is prompts and tools, so it needs evaluation like any other agent (my addition).

## Vocabulary

| Term | Meaning |
| --- | --- |
| Agent team | A few agents with roles and a lead, collaborating on one task. |
| Shared task list | The central list of who works on what. |
| Agent swarm | A large number of (often identical) agents working in parallel. |
| Agent fleet | An organisation's roster of agents, managed in one place. |
| LangSmith | LangChain's platform for observability and running agents. |
| LangSmith Fleet | LangSmith's product for managing an organisation's agents. |
| Sub-agent | An agent called by another for a fixed task, which reports back. |

## Related

- [When to split into multiple agents](when-to-use-sub-agents.md): sub-agents and their reasons.
- [Three traps in designing agentic systems](three-traps-of-agentic-architecture.md): the "human-like agents" trap.
- [Scaling with a LangGraph dispatcher](scaling-with-a-langgraph-dispatcher.md): running a swarm of 25 agents with fan-out, caps and retries.
- [Durable execution and LangGraph](durable-execution-and-langgraph.md): how LangGraph helps control a swarm.
- [Coding agents: be the boss](coding-agents-be-the-boss.md): Claude Code agent teams.
- [Evaluating agents](evaluating-agents.md): measuring whether more agents help.
