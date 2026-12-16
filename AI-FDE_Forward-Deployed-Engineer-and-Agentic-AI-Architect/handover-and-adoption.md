# Handover and Adoption

Once the system is in production, aligned with the business task and proven by evals, two things remain: **handover** and **adoption**. The goal of both is that **the client's team can run it without the FDE**.

```mermaid
flowchart LR
    subgraph H["Handover: you can walk away"]
        H1["<b>Ownership and escalation</b><br/>in place without you"]
        H2["<b>Knowledge transfer</b><br/>the team knows what you know"]
        H3["<b>Ongoing measurement</b><br/>evals, drift, usage, bias tests"]
    end
    subgraph A["Adoption: it is actually used"]
        A1["<b>Training and support</b>"]
        A2["<b>Sponsors and top-down change</b>"]
        A3["<b>Demonstrate output accuracy</b>"]
        A4["<b>Transparency on usage</b>"]
    end
    H --> A
    style H fill:#e3f0fa,stroke:#86b6dc
    style A fill:#fff4d6,stroke:#e0c26a
```

## Handover

Like a dating app whose goal is for you to delete it, the FDE's goal is to **manage themselves out of the project** and move on to the next, more important one. That means:

- **Ownership and escalation** in place without you involved.
- **Full knowledge transfer:** everything you know, the team knows.
- **A program that keeps measuring the product:**
  - the **evals**, to catch model drift;
  - **adoption**, to see that it is still used and usage is increasing;
  - **bias testing**, often a quarterly exercise;
  - anything else identified during delivery.

## Adoption

It is no good to build and deliver something that is not used.

- **Training and support.** Significant, not a one-off.
- **Sponsors and top-down change.** Change-management communication from the top: sponsors tell their teams why using it matters, and secure buy-in.
- **Handle the people side honestly.** An AI implementation can feel like an opportunity and a threat. Often it automates work, so jobs change, some go away and some are replaced by new ones. That needs comprehensive, transparent communication.
- **Demonstrate output accuracy.** People worry about quality and hallucinations. Have provable metrics for accuracy and impact.
- **Be transparent on usage and value.** Show how much it is used and the value it brings. Say so when there are problems, and when they will be fixed.
- **Avoid vanity metrics,** such as tokens consumed. They drive the wrong behaviour. (The lecturer's view.)
- **Find authentic champions.** Users in the trenches who get value and are happy to share it, not officially appointed champions.

Techniques vary by company, and the agreed way is the one to follow.

## Common pitfalls

- **Handover without ownership.** Nobody owns incidents or escalation.
- **No ongoing measurement.** Drift and falling usage go unnoticed.
- **Vanity metrics.** Token counts do not show value.
- **Ignoring job-change fears.** Silence breeds resistance.
- **One training session.** Plan continuing support.

## Related

- [The Agent Development Lifecycle](agent-development-lifecycle.md): implementation and maintenance phases
- [Responsible AI](responsible-ai.md)
- [Evaluating agents](evaluating-agents.md)
- [Best practices](best-practices.md)
