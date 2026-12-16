# Swarm Dispatch and Scoreboard in the Product

Day 4's product build puts the [dispatcher and swarm](scaling-with-a-langgraph-dispatcher.md) into the dashboard. A user picks **N**, starts a dispatch, watches claims flow through, and reads a **scoreboard** that compares runs. It follows the same method as [Making the product durable](durable-approvals-in-the-product.md): a written brief, a plan, then a phased build by a coding agent.

## What was added

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 380, "nodeSpacing": 25, "rankSpacing": 30}}}%%
flowchart LR
    D["Dashboard<br/>sets N and starts a run"] -- start --> B["Backend<br/>records every run"]
    B -- dispatch --> S["Agent swarm<br/>works N claims at once"]
    S -- results --> B
    B -.-> SB["Scoreboard<br/>accuracy, cost and time for every run"]
    classDef d fill:#dcfce7,stroke:#22c55e,color:#14532d
    classDef b fill:#fef3c7,stroke:#f59e0b,color:#78350f
    classDef s fill:#fee2e2,stroke:#ef4444,color:#7f1d1d
    classDef k fill:#dbeafe,stroke:#3b82f6,color:#1e3a8a
    class D d
    class B b
    class S s
    class SB k
    linkStyle default stroke:#64748b
```

- **Dispatch from the dashboard.** Choose "claims at once" (N), press Start dispatch. All 25 claims are queued and N are in progress at any moment. Statuses update live: in progress, decided, waiting for sign-off.
- **Headline stats** per run: for 25 agents at once, total model cost just under 3 cents and 41 seconds in total.
- **Human sign-off still works.** Claims that need approval wait. A handler picks one, signs off, and it becomes decided at once, exactly as in the Day 3 build.
- **A Scoreboard tab** runs an **evaluation** and shows the metrics side by side. Metrics are also in Langfuse, but surfacing them in the product is often more powerful for the business.
- **An eval runner** records cost and time for every claim.
- **Retries came free.** The coding agent's own tests saw some claims fail and get retried automatically, thanks to LangGraph (see `RetryPolicy`).

### Scoreboard inputs

| Choice | Options |
| --- | --- |
| Data set | The **evaluation set** used so far, or the **held-out set** (the other 25 data points, not touched yet; the lecturer returns to it on Day 5). |
| How many claims | For example all 25. |
| Agents at once | For example 5 or 25. |

Results update live while the run goes, and every run is stored in the database (the third run was "evaluation number three").

## How it was built

| Step | Detail |
| --- | --- |
| Brief | The business sponsor's requirements, `week2day4_product_SWARM.md`, copied to `docs/SWARM.md`. It asks for batches of agents, a scoreboard with evaluations, and everything visible in Langfuse. It also tells the coding agent to stay consistent with the lab's terminology. |
| Plan | "Please plan the swarm in docs/SWARM.md". About 20 to 30 minutes. The plan has phases with check-boxes and a list of things not in the plan. |
| Build | **Compact first**, then "implement the plan". The build took **2 hours 29 minutes** (Day 3 took 2 h 46 min). |
| Try | Set N, start a dispatch, then run an evaluation. Or `git checkout week2day4-start` or `week2day4-end`. |

Why compact first: on Day 3 the agent's context got very full, and a full context lowers quality. Clearing room before a long build is cheap insurance. See [best practices](best-practices.md).

## Results

Evaluation set, 25 claims:

| | 5 agents at once | 25 agents at once |
| --- | --- | --- |
| Total time | 1 min 33 s | Less, but **not 5 times less** |
| Model cost per claim | about 0.1 of a cent | very similar |
| Accuracy, decision accuracy, cost of mistakes, straight-through | cost of mistakes $456, 84% straight through | very similar |

- Quality and cost are about the same, as expected: more workers do not change the agent.
- The speed-up is **not linear**. The lecturer says the 25-agent run took roughly two-thirds of the time. His wording on per-claim time is unclear in the transcript, so check the scoreboard yourself.
- **Likely cause: database contention.** Every agent writes checkpoints at every step to Postgres on a small Supabase instance, on top of claim and policy reads. 25 writers make the database the bottleneck. This is his guess, not a measured result. Run more experiments, since your numbers may differ.
- Lesson: scaling out moves the bottleneck. Measure before assuming N agents means N times faster.

## Langfuse

Filter to **root observations** to see one trace per LangGraph run. In the product the **thread ID is the claim**, so each claim is its own trace with a timeline and its tool calls. See [One thread ID or one per claim](scaling-with-a-langgraph-dispatcher.md#one-thread-id-or-one-per-claim).

## A model mix-up worth remembering

The product had been left on DeepSeek V4.1 Flash while the labs used Luna. The lecturer only noticed from model names in Langfuse traces. The new brief says: default to Luna in the product, unless `MODEL_NAME` is set in `.env`, in which case use that. Check traces to confirm which model really ran.

## Where the product stands

The agent platform is now **multi-agent, durable, scalable and measurable**, largely thanks to LangGraph. Day 4 ended at 60% of the way through the program.

## Common pitfalls

- **Assuming linear speed-up.** Shared resources such as the database cap it.
- **Not recording which model ran.** A default in code can differ from the lab's. Verify in traces.
- **Judging from one run.** Repeat evaluations, since results vary with LLM randomness.
- **Evaluating only on data you tuned on.** Hence the held-out set (Day 5).

## Related

- [Scaling with a LangGraph dispatcher](scaling-with-a-langgraph-dispatcher.md): the lab behind this build.
- [Making the product durable](durable-approvals-in-the-product.md): the Day 3 build it extends.
- [Evaluating agents](evaluating-agents.md): the metrics on the scoreboard.
- [Observability with Langfuse](observability-with-langfuse.md): traces and scores.
- [Supabase for agent state](supabase-for-agent-state.md): the database under contention.
