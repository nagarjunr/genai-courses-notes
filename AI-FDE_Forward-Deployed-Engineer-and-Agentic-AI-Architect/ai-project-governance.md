# Governance of an AI Project: Who Decides

Good governance means the right stakeholders are involved at every phase of the project. Whole courses exist on it; the lecturer compresses it to one idea: **agree it and put it in place at the very start of the project**. There is no one-size-fits-all answer. This note covers the three governance groups, the sign-off at the end of each phase, what is different for AI projects, and the lecturer's view on governing agents as a roster.

## Three levels of governance

```mermaid
flowchart LR
    L1["<b>Firm-wide leadership</b> (monthly or quarterly)<br/>Executives across the business: portfolio, policy and risk tolerance<br/>Sign off overall budget, course-correct, manage cross-department risk, keep things consistent"]
    L2["<b>Project committee</b> (monthly)<br/>Sponsor, owner, technology, business, information risk and cyber, audit, operations, product<br/>Scope, risk and releases for one project"]
    L3["<b>Working group</b> (weekly)<br/>Project manager, product manager, operations lead, engineering, the business and the FDE<br/>Build, evaluate and run the agent"]
    L3 -- "rolls up to" --> L2 -- "rolls up to" --> L1
    style L1 fill:#e3f0fa,stroke:#86b6dc
    style L2 fill:#e6f4ea,stroke:#7fbf93
    style L3 fill:#fff4d6,stroke:#e0c26a
```

- The FDE certainly attends the **working group**, probably the **project committee**, and possibly the **firm-wide group**, depending on seniority.
- Exact membership varies. These are common ingredients, not a prescription.

## A sponsor signs off at the end of each phase

A sponsor on the project committee signs off at a **tollgate** at the end of each of the five phases (see [The Agent Development Lifecycle](agent-development-lifecycle.md)).

```mermaid
flowchart LR
    D["<b>Discovery</b><br/>Agree scope and budget<br/><i>ratified by firm-wide leadership, to spot overlap with other projects</i>"]
    R["<b>R&D</b><br/>Approve the build<br/><i>based on R&D results, autonomy level and human in the loop</i>"]
    V["<b>Development</b><br/>Go / no-go"]
    I["<b>Implementation</b><br/>Program success<br/><i>success, adoption and eval targets met? ROI?</i>"]
    M["<b>Maintenance</b><br/>Change management<br/><i>decide which changes roll out</i>"]
    D --> R --> V --> I --> M
    style D fill:#e6f4ea,stroke:#7fbf93
    style R fill:#fff4d6,stroke:#e0c26a
    style V fill:#fde8e0,stroke:#e3a592
    style I fill:#e3f0fa,stroke:#86b6dc
    style M fill:#f6e5f0,stroke:#cf93b8
```

At the very start, agree **who the sponsors are, the roles and responsibilities, and the tollgates** expected at the end of each phase.

At the end of implementation, program success is declared by the sponsors: have the success criteria, adoption criteria and the evals set at the start hit their targets, and does the project return its investment (ROI)?

## What is different about AI projects

This looks like the governance of any large technology initiative, and largely it is. AI projects differ because they:

- **touch more areas** of the business;
- often come with **business change**: people do their jobs differently;
- raise unique issues in **risk management, education, training and adoption**, the **R&D phase**, and **human-in-the-loop decisions**.

## Governing agents: a roster or an asset list?

Some companies keep an **agent roster**, managed like an HR database of AI agents. The lecturer is sceptical, and notes this may not age well.

| Agents run like staff | UnderCover's agents (the course example) |
| --- | --- |
| Microsoft Agent 365 and Entra Agent ID: a registry of agents and their identities | Features of one product: dispatcher, claim agents and improver |
| Workday Agent System of Record: agents managed beside employees | An accountable owner: the owner of the claims product |
| AWS Agent Registry: a governed catalog of agents | Versions and permissions: a handler approves every change |
| OpenAI Frontier: "AI coworkers" with identities | Traces and spend recorded for every claim and run |

His position:

- **Technical identity and scoped permissions for agents make sense**, for example a limited payment account so an agent may spend up to a set amount. That is a software control with a spending limit.
- It becomes a **stretch** when identity creeps into a roster with HR thinking: retiring agents, agents reporting to each other in an org chart. It is easy to **anthropomorphize**.
- If distinct roles help solve a business problem, that is fine. Otherwise **treat agents as part of the technology solution**, like any other software application, with a portfolio, inventory or asset list, **not an HR list**.
- **Do track agents**, but against **the functionality they have and the measurable business problem they solve**, not the role and responsibility they take. Each product has an accountable business owner, as any product does.

Gently push back when a conversation drifts to rosters, retiring agents or org charts.

## Common pitfalls

- **Governance added late.** Agree sponsors, roles and tollgates at inception.
- **No tollgate at the end of R&D.** Autonomy and human-in-the-loop decisions need approval before building.
- **No overlap check.** The firm-wide group looks across projects for duplication.
- **Calling success at go-live.** Success is judged against the criteria, adoption and evals set in discovery.
- **Anthropomorphizing agents.** Track them as software assets, framed by the problem they solve.

## Related

- [How much autonomy to give an agent](how-much-autonomy-to-give-an-agent.md)
- [The Agent Development Lifecycle](agent-development-lifecycle.md)
- [Prioritising AI use cases](prioritising-ai-use-cases.md)
- [Agent teams, swarms and fleets](agent-teams-swarms-and-fleets.md)
- [Best practices](best-practices.md)
