# Prioritising AI Use Cases: Discovery and Ideation

One of the first challenges for an FDE is deciding **which project the business should start first**. Often there is a spreadsheet of possible use cases, a budget for agent projects, and no clear way to choose. This note covers the AI-specific questions to ask before the usual prioritisation methods, and why the bar for ambition has risen.

## Start with the usual product-management ranking

Product managers have common methods, such as **RICE scoring**: **R**each, **I**mpact, **C**onfidence and **E**ffort, used to rank initiatives. The lecturer suggests going further, and raising some AI concerns **before** that step, so you pick the sweet spot of use cases worth investing in.

## The bar has risen

```mermaid
flowchart LR
    A["<b>Automation</b><br/>Do things cheaper<br/>'File my expenses'"]
    B["<b>Acceleration</b><br/>Do things faster<br/>'Get new clients'"]
    C["<b>Differentiation</b><br/>Do different things<br/>'Find a new product strategy'"]
    A -- "bar rises" --> B -- "bar rises" --> C
    style A fill:#e6f4ea,stroke:#7fbf93
    style B fill:#fff4d6,stroke:#e0c26a
    style C fill:#fde8e0,stroke:#e3a592
```

- **Automation.** A few years ago the common aim of AI was to be more efficient, for example replacing a manual expenses system. Still good, but the prize is bigger elsewhere.
- **Acceleration.** Next came doing things faster: more clients, more emails, more leads.
- **Differentiation.** Where people now look: do things **differently**, or do **different things**. Enter new markets, transform how the business works.

Example from sales: do not put at the top the use cases that make sales cheaper (automation) or faster, such as more cold calls (acceleration). Put at the top those that let the company **sell differently**: new markets, different types of customers, in different ways.

## Three questions for each use case

```mermaid
flowchart LR
    Q1["<b>1 Does it avoid the Week 2 traps?</b><br/>A real, measurable business problem,<br/>not 'an agent for X'<br/>or unmeasured content"]
    Q2["<b>2 Does it use your own data,<br/>connections and evals?</b><br/>Proprietary data, integrations,<br/>a concrete measurable impact"]
    Q3["<b>3 Automation, acceleration<br/>or differentiation?</b><br/>Rank differentiation first"]
    Q1 --> Q2 --> Q3
    style Q1 fill:#e3f0fa,stroke:#86b6dc
    style Q2 fill:#e3f0fa,stroke:#86b6dc
    style Q3 fill:#e3f0fa,stroke:#86b6dc
```

1. **Does it avoid the traps from Week 2?** (See [Three traps](three-traps-of-agentic-architecture.md).) Is it a real, measurable business problem, or just "I want an agent for X"? If the latter, bring it back to the business problem. Beware the insidious trap of generating content that is not measured: content alone does not achieve results.
2. **Does it use your own data, connections and evals?**
   - **Proprietary data** only the client has gives a competitive, data advantage.
   - **Integrations** across the client's site that provide that data and capability.
   - **Evals**: can you measure something concrete that shows a positive impact?
   Data, connections and evals together: can you tick all three?
3. **Is it automation, acceleration or differentiation?** Put differentiating, business-transforming use cases at the top.

This may sound like consultant speak, and it is: an FDE is part of being a **solutions consultant**. Driving these conversations so that people invest in AI projects that make a difference is part of the job.

## Common pitfalls

- **Starting from the technology.** "We need an agent for X" is not a business problem.
- **Counting content as impact.** Generated content with no measurement proves nothing.
- **Aiming only at cost saving.** Automation is fine, but the larger prize is differentiation.
- **Choosing a use case with no proprietary data or integrations.** There is no advantage, and no way to run evals.

## Related

- [The Agent Development Lifecycle](agent-development-lifecycle.md): where discovery sits among the five phases
- [Three traps in designing agentic systems](three-traps-of-agentic-architecture.md)
- [Evaluating agents](evaluating-agents.md)
- [Best practices](best-practices.md)
