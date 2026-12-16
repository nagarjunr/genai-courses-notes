# The Agent Development Lifecycle: Five Phases of a Client Project

Week 3 turns an AI architect into an AI solutions architect and forward deployed engineer (FDE). This note sets the scene for the week, then covers the first big idea: the five phases that a client project to build and deploy an AI agent tends to pass through, and why the second phase (R&D) is the hardest one to sell.

The first day is the only theory day of Week 3. A lot of it is management material rather than code, and the lecturer's point is that this is exactly what comes up in FDE interviews. It is based on real conversations with companies putting agents into production.

## Where you stand at the start of Week 3

You can already:

- Deliver solutions that measurably solve business problems, and prove it with evals and observability.
- Build agents with memory using agentic RAG and MCP.
- Create durable, scalable agents in LangGraph with a human in the loop.
- Engineer an agent harness that can improve itself at a business task.
- Choose between frontier, open-weight and local models (Week 1).

By the end of Day 1 you should be able to:

- Detail the lifecycle for developing and deploying agents as an FDE (this note).
- Outline the major systems architecture decisions for an FDE.
- Understand governance models for AI projects and responsible AI concerns.
- Explain why handover, adoption and feedback matter for an FDE. Here "feedback" means taking what you learned at the client back to your own employer.

The last three are the topics of the next notes. These are the traits of an AI solutions architect: decisions and responsibilities that go beyond the technical build.

## Which ADLC? The second meaning

"ADLC" has two meanings (see [The ADLC and the project brief](adlc-and-the-project-brief.md)). Always ask which one someone means.

| | 1. Building agents with code | 2. Building code with agents |
| --- | --- | --- |
| About | The emerging process for building AI agents, including risks and controls, evaluations, adoption, observability and maintenance | The emerging process for writing software with agents like Claude Code while staying accountable for the results |
| In the course | **Today, and the whole of Week 3** | Week 1, Day 3 |
| Published examples | LangChain's Agent Development Lifecycle, Microsoft Foundry's agent lifecycle | AWS's AI-Driven Development Life Cycle, GitHub's Spec Kit |

Week 3 is about the first meaning: building and deploying agents at a client's site, and any generative AI application, with the focus on agents because that is where most attention is.

Both meanings are still evolving, and neither has a settled standard. What follows is the **common thread** across the published methodologies and the client projects the lecturer has seen. It is not gospel, and there are pros and cons to each way of doing it.

## The five phases

```mermaid
flowchart TB
    subgraph S[" "]
    direction LR
    P1["<b>1 Discovery</b><br/>Sponsors and an owner<br/>Business case<br/>Evals, baseline,<br/>success criteria<br/>Adoption plan"]
    P2["<b>2 R&D</b><br/>Data curation<br/>Experiments with evals<br/>How much autonomy<br/>Frameworks and<br/>architecture"]
    P3["<b>3 Development</b><br/>Agent engineering<br/>Harness engineering<br/>Integration and tests<br/>Observability"]
    P4["<b>4 Implementation</b><br/>Pilot and user acceptance<br/>Staged rollout<br/>Training and adoption<br/>Handover and<br/>release approval"]
    P5["<b>5 Maintenance</b><br/>Monitoring<br/>Improvement<br/>Human feedback<br/>Drift and bias tests<br/>Upgrade, merge or retire"]
    P1 --> P2 --> P3 --> P4 --> P5
    end
    BAR["Ownership, governance, evals and change management throughout all five phases"]
    S ~~~ BAR
    style S fill:none,stroke:none
    style P1 fill:#e6f4ea,stroke:#7fbf93
    style P2 fill:#fff4d6,stroke:#e0c26a
    style P3 fill:#fde8e0,stroke:#e3a592
    style P4 fill:#e3f0fa,stroke:#86b6dc
    style P5 fill:#f6e5f0,stroke:#cf93b8
    style BAR fill:#f1f1f1,stroke:#bbb
```

### 1. Discovery

Present in every big software initiative, with an AI flavour.

- Assign **sponsors and an owner**, and write the **business case**.
- Set up the **evals early**: how will success be measured in business terms? Measure a **baseline** (where are you today?) and agree the **success criteria** (where must you get to, to call it a success?).
- Agree the **adoption plan** up front: who has to use this, and how will you judge adoption?

### 2. R&D

The phase most particular to AI and data science projects.

- It starts with **data**. Proprietary data is one of the main ways an agent solution lets the client stand out from other solutions, so **curate** the data set you need.
- **Experiment with evals** on that data to learn what is achievable.
- Decide **how much autonomy** the solution gets. There is a dial (the next notes cover it).
- Choose the **frameworks and architecture**.

### 3. Development

- **Agent engineering** and **harness engineering** (Weeks 1 and 2).
- **Integrations and tests.** Testing is grouped here; some people show it as a separate phase.
- **Observability** with a tool such as Langfuse, perhaps surfaced directly inside the product.

### 4. Implementation

- **Pilot and user acceptance testing**, with user sign-off.
- **Staged rollout.**
- **Training, adoption and change management.** This matters a great deal for an AI project, which can open several threats and opportunities at once.
- **Handover to the client and release approval.**

### 5. Maintenance

Some think the FDE's job ends at handover. It does not.

- **Monitoring** in production and handling incidents.
- **Improvement**, including self-improvement and recursive self-improvement: how is the system adapting?
- **Human feedback**, such as thumbs up or down, used to keep evolving the system.
- **Drift and bias tests.**
- Looking across all your agent systems, **upgrade, merge or retire** them.

This is the holistic plan to keep the system going long after delivery. When you are confident that it was delivered well **and** will keep succeeding, the FDE can step out and move to the next project.

### Throughout

Across all five phases there is ongoing **ownership, governance, change management and evaluation**.

## The hard phase: R&D

Of the five, R&D is the hardest to get buy-in for. It is the one that is unusual to AI and data science projects, and it carries risk.

- At the start, the team often does not know **how** the problem will be solved: how much autonomy to allow, how much human in the loop, how strong the models will be.
- So the team cannot say **how long** it will take until R&D completes.
- That is awkward to explain to executives, and awkward when other company milestones depend on the delivery date.

What helps: strong business leadership, governance, change management, communication and risk management. You can still align everyone on a **target milestone date**, as long as you also name the **major risks** attached to it and the **R&D proof points** needed before you can commit to it. Those conversations, and the buy-in that follows, are what make a project with built-in uncertainty succeed.

## The FDE through the lifecycle

In all five phases the FDE is the **bridge between the business and the technical teams**.

```mermaid
flowchart LR
    A["<b>Discovery</b><br/>Flesh out use cases,<br/>set a baseline and<br/>success criteria"]
    B["<b>R&D</b><br/>Curate data, prototype,<br/>experiment, plan B and C"]
    C["<b>Development</b><br/>Build with the client's<br/>engineers: integrations,<br/>guardrails, evals,<br/>observability"]
    D["<b>Implementation</b><br/>Deploy, hand over<br/>(runbook, service owner),<br/>drive adoption"]
    E["<b>Maintenance</b><br/>Feedback to your<br/>employer: what the<br/>product lacked"]
    A --> B --> C --> D --> E
    E -. "more ideation: next project" .-> A
    style A fill:#e6f4ea,stroke:#7fbf93
    style B fill:#fff4d6,stroke:#e0c26a
    style C fill:#fde8e0,stroke:#e3a592
    style D fill:#e3f0fa,stroke:#86b6dc
    style E fill:#f6e5f0,stroke:#cf93b8
```

- **Discovery.** Help flesh out use cases, make sure there is a baseline, and identify success criteria tied to the evals. See [Prioritising AI use cases](prioritising-ai-use-cases.md).
- **R&D.** Sleeves rolled up: curate data, make sure there is a **proprietary data advantage**, prototype and experiment to learn what is possible. Also work on a **plan B and plan C**. If experiments show plan A cannot meet the business goal or the timeline, you already have alternatives that still deliver value in time, perhaps by approaching the problem differently.
- **Development.** Build with the client's engineers and make sure there is **knowledge transfer**. Handle integrations, guardrails (covered in the next days), evals and observability, and implement the framework decisions made in R&D.
- **Across discovery, R&D and development.** Help with **talent**: that the client has the right people in the right seats to support the build.
- **Implementation.** Deployment, and handover: how will operations keep it running? And **adoption**: how do you make sure it is actually used?
- **Maintenance.** The client's team often takes over here, but there is a part that matters to the FDE (below).

### Adoption is part of your job, indirectly

Big AI initiatives are often delivered with a declaration of victory, then not used as envisioned after go-live. Making sure the product is used after implementation is a big task for an FDE. It is the business sponsor's job to get people using it, but your role is to **influence**: make sure the right questions are asked, the right communication is in place and the right people are talking. If nobody uses it, the project was not a success, whoever's job that was. Think beyond your direct remit.

### Feedback to your employer

This applies when you are assigned to a client from an AI lab or a consulting house. At the end of the project, take your learnings back to your own employer:

- to run future lifecycles better, and so your employer can run future implementations better for all its clients;
- to propose **common components** (as far as the client contract allows) that can be reused across implementations.

It applies to internal FDEs too: your internal teams are your customers. Take what you learned to management, for example a **common data layer** that other areas of the company could use later.

A senior FDE also uses this moment to **suggest the next thing the client could work on**. That feeds the discovery phase of the next project (the "more ideation" arrow above).

Why know this now: you will be involved throughout the lifecycle, and interviews ask things like "what matters early in a project?" and "how do you deal with uncertainty in an AI implementation?"

## Common pitfalls

- **Skipping evals in discovery.** Without a baseline and success criteria, you cannot show the project worked.
- **Leaving adoption to the end.** Plan who must use it, and how success is judged, in phase 1.
- **Promising a date before R&D.** Commit only once the proof points are met, or state the risks with the date.
- **Declaring victory at go-live.** A delivered system nobody uses is not a success; follow adoption through.
- **Having only plan A.** Prepare plan B and C during R&D.
- **Walking away at handover.** Maintenance (monitoring, drift, retiring) is part of the job.
- **Treating the phases as a fixed standard.** They are common themes, not a rule book.

## Vocabulary

| Term | Meaning |
| --- | --- |
| ADLC | Agent Development Lifecycle: here, the process for building and deploying AI agents. |
| FDE | Forward deployed engineer. |
| Baseline | Today's measured performance, before the project. |
| Success criteria | The agreed target at which the project counts as a success. |
| UAT | User acceptance testing: users confirm the solution works for them before release. |
| Drift | Behaviour or data changing over time so that results degrade. |

## Related

- [The ADLC and the project brief](adlc-and-the-project-brief.md): the two meanings and the other (coding-agent) ADLC
- [What is an FDE?](fde-role-and-roadmap.md)
- [Prioritising AI use cases](prioritising-ai-use-cases.md): the discovery-phase step of choosing what to build first
- [Evaluating agents](evaluating-agents.md)
- [Observability with Langfuse](observability-with-langfuse.md)
- [Best practices](best-practices.md)
