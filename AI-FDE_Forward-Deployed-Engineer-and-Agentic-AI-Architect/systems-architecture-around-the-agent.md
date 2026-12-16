# Systems Architecture Around the Agent

Agent architecture is often discussed as org charts of boxes and lines between agents. The lecturer prefers a different, more useful view: the **bigger technical building blocks that sit around your agent harness**. This note covers three shared layers an FDE should get right, and the advice to keep them as simple as possible for now.

## Three layers around the agents

Your agents, each with its own harness, reach the outside world through three shared layers:

```mermaid
flowchart LR
    G["<b>LLM and MCP gateways</b><br/>One place to route model calls<br/>and control each agent's tools<br/><i>Week 3, Day 2</i>"]
    I["<b>Common integrations</b><br/>Systems of record: CRM, claims, ERP,<br/>plus documents, email and tickets<br/><i>Week 3, Day 3</i>"]
    C["<b>Context and data layer</b><br/>What the data means, which sources<br/>to trust, what the agent may see,<br/>and its memory<br/><i>Week 3, Day 3</i>"]
    G ~~~ I ~~~ C
    style G fill:#e6f4ea,stroke:#7fbf93
    style I fill:#fff4d6,stroke:#e0c26a
    style C fill:#fde8e0,stroke:#e3a592
```

### 1. LLM and MCP gateways

A gateway is a **portal you configure once**. All of a company's (or a client's) agents reach the outside world through it.

- It specifies the **models and versions** to use.
- It specifies the **MCP tools** and the permissions: which agent may use which tool, for which purpose.
- It lets you both **control** that access and **monitor** it.

### 2. Common integrations

Shared connections to internal systems: CRM, ERP, documents, email, Confluence, Jira, GitHub. A common layer can **manage, monitor and control** them in one place, instead of each agent wiring its own.

### 3. The enterprise context layer

An evolving, forward-looking idea: one layer responsible for **gathering the data agents need from official sources of truth** across the company, and making sure it is:

- high quality, consistent and normalized;
- ready for agents to use;
- wrapped in the right **permissions**.

It is taking hold in many enterprises, and a client may need to invest in it up front to be positioned for the future. Behind it sits a broader priority than AI: a framework for **data quality and data governance**, so the data given to agents is good and the right agent reaches the right data.

## Start as simple as possible

This is the lecturer's own opinion, not necessarily the prevailing one.

- **No major internal build.**
- **No heavyweight, opinionated product.**
- **Keep prompts with the applications.**
- **Expect a redesign within a year.**

Reason: the world is changing very fast, and a heavy layer built now may feel obsolete in a year when new best practices arrive. It may make sense for a few months, then feel outdated.

Classic example: companies once built **central prompt-template repositories** to store all their prompts. That now feels like old hat. Prompts change quickly, so keep them with the product or application that uses them. A central prompt store is not a good use of time.

What he **does** recommend, and sees in many of the most successful companies: investing in common **LLM and MCP gateways**, **common integrations** and an **enterprise context layer**, while keeping each lightweight.

## Common pitfalls

- **Org-chart thinking.** Boxes and lines between agents matter less than these shared layers.
- **Each agent wires its own tools and keys.** There is then no one place to control or monitor access.
- **Building a heavyweight platform now.** It risks being obsolete within a year.
- **A central prompt store.** Keep prompts with the application.
- **Feeding agents unvetted data.** Quality and governance come before the context layer is useful.

## Related

- [Where the agent runs](where-the-agent-runs.md): the other half of the production picture
- [The Agent Development Lifecycle](agent-development-lifecycle.md)
- [Three traps in designing agentic systems](three-traps-of-agentic-architecture.md)
- [MCP architecture](mcp-architecture.md)
- [Agent memory with agentic RAG over MCP](agent-memory-with-agentic-rag-over-mcp.md)
- [Best practices](best-practices.md)
