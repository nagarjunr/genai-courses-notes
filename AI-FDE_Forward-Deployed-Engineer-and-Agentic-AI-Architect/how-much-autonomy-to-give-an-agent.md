# How Much Autonomy to Give an Agent

One of the hardest decisions for the project team is how much autonomy to give the agentic system. Systems with a statistical nature are not new in business: a system that decides whether a credit card transaction is fraudulent has false positives and false negatives, and the business has an appetite for each. That is one end of a continuum. At the other end is something like Claude Code, which can go in almost any direction. Your system sits somewhere between a fixed workflow with a couple of outcomes (fraud or not; yes, no or maybe, like the claims agent) and an open-ended agent, perhaps with a human in the loop and some self-improvement.

This is why the roadmap names it explicitly: the project team works it out together, the steering group agrees it, and the firm-wide group ratifies it (see [Governance of an AI project](ai-project-governance.md)).

## A risk-based decision

Assess **each action** against:

- **Risk appetite:** how much risk the company accepts.
- **Consequence:** what happens if it goes wrong.
- **Verifiability:** how easily you can check it.
- **Reversibility:** how easily you can undo it. A wire transfer outside the firm is not reversible; moving funds between two accounts of the same customer is lower risk and more reversible.
- **Security, privacy and IP:** how sensitive the data is, and what happens if it leaks.

## Three levels per action

```mermaid
flowchart LR
    A["<b>Automatic</b><br/>Read the claim<br/>Search the wording<br/>Calculate the payout<br/>Approve, decline or refer<br/>Pay up to $1,000"]
    B["<b>Approval first</b><br/>Pay over $1,000<br/>Edit the prompt or rules<br/>Change the model<br/>Edit the recipe"]
    C["<b>Prohibited</b><br/>Sign off its own payout<br/>Change the $1,000 limit<br/>See held-out answers<br/>Edit the evaluation sets"]
    A --> B --> C
    style A fill:#e6f4ea,stroke:#7fbf93
    style B fill:#fff4d6,stroke:#e0c26a
    style C fill:#fde8e0,stroke:#e3a592
```

The examples are from the course's claims agent (UnderCover). The spectrum runs from **fully automatic**, through **human approval above thresholds**, to **completely prohibited**, enforced by guardrails so it can never happen. Pick the level for each action by its risks.

So the work is: identify the risks, get the right stakeholders together, and manage the risk with appropriate approval.

## What it becomes in the product

For the human in the loop, a decision often turns into concrete product features:

| Feature | What it gives |
| --- | --- |
| **A review screen** | The evidence, with buttons to approve, edit or reject |
| **An audit trail** | Every step and who approved each payout (observability surfaced in the product) |
| **A plan for delays** | Timeouts, escalation and no double payments; for example, payments over a set amount go out after a delay, giving a control point |

See [Human in the loop with LangGraph](human-in-the-loop-with-langgraph.md) and [Making the product durable](durable-approvals-in-the-product.md) for how these were built.

## Common pitfalls

- **One autonomy level for the whole agent.** Decide per action.
- **Leaving it to the engineers.** It is a business risk decision, approved by the steering and firm-wide groups.
- **Letting the agent change its own limits or see held-out answers.** Keep those prohibited.
- **No audit trail.** You cannot show who approved what.
- **Ignoring reversibility.** Irreversible actions need stronger approval.

## Related

- [Governance of an AI project](ai-project-governance.md)
- [Human in the loop with LangGraph](human-in-the-loop-with-langgraph.md)
- [Self-improving agents](self-improving-agents.md)
- [The Agent Development Lifecycle](agent-development-lifecycle.md)
- [Best practices](best-practices.md)
