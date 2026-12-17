# Scaling with a LangGraph Dispatcher (No LLM Needed)

LangGraph is an **orchestration framework**, not an LLM framework. It can orchestrate anything, including plain Python functions. This note shows how the course uses it as a **dispatcher**: take a list of jobs, fan them out to workers, cap how many run at once, retry failures, and survive a crash. Then the same dispatcher runs a swarm of 25 claim agents, and the run is scored in Langfuse.

Builds on [LangGraph basics](langgraph-state-nodes-edges.md) and [checkpoints and threads](langgraph-checkpoints-and-threads.md). Context: [Agent teams, swarms and fleets](agent-teams-swarms-and-fleets.md).

## The dispatcher graph

Three pieces make it work.

| Piece | What it does |
| --- | --- |
| `Dispatch` state | Holds `claims` (the list of jobs) and `results` (what workers return). |
| `list_claims` node | Fills `claims` in the state, for example 25 claim IDs. |
| `fan_out` function | The "condition" on a conditional edge. It returns one `Send("work_claim", claim_id)` per claim, so LangGraph starts one `work_claim` run per job. |

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 380, "nodeSpacing": 25, "rankSpacing": 30}}}%%
flowchart LR
    START([START]) --> L["list_claims<br/>puts all claim IDs in state"]
    L -. "fan_out: one Send per claim" .-> W["work_claim x N<br/>each returns a result"]
    W --> E([END])
    classDef n fill:#dbeafe,stroke:#3b82f6,color:#1e3a8a
    classDef w fill:#fef3c7,stroke:#f59e0b,color:#78350f
    classDef t fill:#f1f5f9,stroke:#64748b,color:#1e293b
    class L n
    class W w
    class START,E t
    linkStyle default stroke:#64748b
```

The slide's code, trimmed:

```python
class Dispatch(TypedDict):
    claims: list[str]
    results: Annotated[list, operator.add]   # reducer: append results

def fan_out(state: Dispatch):
    return [Send("work_claim", claim_id) for claim_id in state["claims"]]

builder = StateGraph(Dispatch)
builder.add_node("list_claims", list_claims)
builder.add_node("work_claim", work_claim)
builder.add_edge(START, "list_claims")
builder.add_conditional_edges("list_claims", fan_out, ["work_claim"])
builder.add_edge("work_claim", END)
dispatcher = builder.compile()

dispatcher.invoke({}, {"max_concurrency": 5})
```

### Why the reducer matters

When many `work_claim` runs finish, each returns its own output from the same starting state. LangGraph needs a rule to combine them. `Annotated[list, operator.add]` is that rule: **add the new list onto the existing one**. Without it, parallel results would overwrite each other. See reducers in [LangGraph basics](langgraph-state-nodes-edges.md).

### It is not really "conditional"

`add_conditional_edges` is used here as a **scaling edge**. The function does not choose between paths. It makes as many copies of the next node as there are jobs.

### The fixed pool of workers

`max_concurrency` in the `invoke` config says how many nodes may run at the same time. Nothing else changes. Using the stub that sleeps one second per claim (25 claims):

| `max_concurrency` | Time | Why |
| --- | --- | --- |
| 1 | about 25 s | One after another. |
| 5 | about 5 s | Five batches of five. |
| 25 | about 1 s | All at once. |

The lecturer's chart showed 6.8 s for the five-worker run. The extra time is Python overhead (drawing the chart and so on), not the work. The engineering is changing one number.

## Why code, not an LLM, should dispatch

You could ask an LLM to "make five tool calls at a time". That relies on token prediction and autonomy to run a process. The lecturer's mantra: **if business logic belongs in code, do it in code**. The dispatcher is like the payout tool: deterministic business logic around the agent. With a checkpointer it also gives you recovery: after a crash, only the work that did not finish runs again.

## Limits, caps and retries

What goes wrong when 25 agents run at once, and the LangGraph or design answer to each (from the slide):

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 380, "nodeSpacing": 25, "rankSpacing": 30}}}%%
flowchart LR
    A["Rate limits<br/>too many calls at once get a 429"] --> A2["RetryPolicy<br/>waits with backoff and tries again"]
    B["Database connections<br/>the Supabase pooler has a small cap"] --> B2["max_concurrency<br/>caps how many agents run at once"]
    C["Retries<br/>a timed-out call may already have paid"] --> C2["The claim ID key<br/>the backend refuses to pay twice"]
    classDef p fill:#fee2e2,stroke:#ef4444,color:#7f1d1d
    classDef s fill:#dcfce7,stroke:#22c55e,color:#14532d
    class A,B,C p
    class A2,B2,C2 s
    linkStyle default stroke:#64748b
```

- **Connection cap number.** The slide says Supabase's free pooler allows 15. The lecturer said "five" aloud while talking through it. Check your own project's limit rather than trusting either (my addition).
- **A swarm needs all three.** `max_concurrency` alone does not fix a 429, and retries alone make double payment possible unless the backend is idempotent. See [Durable execution](durable-execution-and-langgraph.md) for the never-pay-twice defences.

### Automatic retries with `RetryPolicy`

Attach a policy to a node and LangGraph re-runs the node when it raises an exception:

```python
builder.add_node("work_claim", work_claim, retry_policy=RetryPolicy(max_attempts=3))
```

The lab's stand-in raised an exception the first time it saw claim `CLM-1207` and worked on the retry. The timeline showed that one claim running twice and every other claim once, with no extra code. Retries are meant for transient failures such as rate limits and timeouts, which is why the policy backs off between attempts.

## From stub to swarm

The stub `work_claim` is later replaced by a node that **runs the payout agent** (itself a LangGraph graph). The dispatcher does not know or care. With `max_concurrency` set to 25, all 25 harder claims run at once on the learner's own machine. The lecturer calls this a little anticlimactic: the swarm is just a fan-out.

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 380, "nodeSpacing": 25, "rankSpacing": 30}}}%%
flowchart LR
    D["Dispatcher<br/>list_claims, fan_out"] --> A["25 claim agents in parallel<br/>each a LangGraph agent with its own LLM calls"]
    A --> S["Score the run<br/>quality, cost, time"]
    S --> LF["Langfuse<br/>one run, scores attached"]
    classDef a fill:#dbeafe,stroke:#3b82f6,color:#1e3a8a
    classDef b fill:#fef3c7,stroke:#f59e0b,color:#78350f
    classDef c fill:#dcfce7,stroke:#22c55e,color:#14532d
    class D a
    class A b
    class S,LF c
    linkStyle default stroke:#64748b
```

## Scoring the run

The earlier metrics carry over (see [Evaluating agents](evaluating-agents.md)): **decision accuracy**, **cost of mistakes**, **straight-through rate** and cost. Two new time measures:

| Metric | Meaning |
| --- | --- |
| Slowest claim | The weakest link. In a swarm it sets the clock for the whole run. |
| Seconds per claim | The average time per claim. |

Each metric is computed per row and for the whole table, as before. To keep scores next to the run, upload them with `langfuse.create_score(...)`. In Langfuse they appear as columns on the Traces screen (Columns, then Scores) and on a dedicated Scores screen, where each run (named for example "Swarm of 5") lists its values.

The first five-agent run took about 28 seconds and got three claims wrong, two with a high cost of mistake. Details of the metrics are in [Evaluating agents](evaluating-agents.md), and the tracing set-up is in [Observability with Langfuse](observability-with-langfuse.md).

## Five agents or 25?

| Measure | 5 agents | 25 agents | Meaning |
| --- | --- | --- | --- |
| Decision accuracy, cost of mistakes | similar | similar | The slight differences are **noise**. Each claim is an independent LLM call. Parallelism does not change quality. |
| LLM cost | about the same | about the same | Same calls, just made sooner. |
| Total seconds | much longer | much shorter | The real gain. |
| Slowest claim | the same | the same | The weakest link sets the clock for the 25-wide run. |

The 25-agent run looked better on accuracy, which is tempting to explain. It is a coincidence: run it a few more times to convince yourself. In Langfuse, filtering to root observations shows the two runs, and the **timeline view** makes the weakest link obvious: all claims start together and the run ends when the slowest one does.

**Lesson:** a swarm buys **speed**, not quality. If quality is the goal, change the agent, not the worker count.

## One thread ID or one per claim?

| Approach | Used in | Trade-off |
| --- | --- | --- |
| One thread ID for the whole swarm | The lab | Simple. Everything is one run. |
| One thread ID per claim | The product | Each claim is on its own. A claim waiting for a human can pause without holding up the rest. |

If any claim may need a **human in the loop**, use a thread per claim. See [Human in the loop with LangGraph](human-in-the-loop-with-langgraph.md).

## Commercial angle

Engineers spend a lot of effort on scalability: splitting work into batches, handling dependencies, retries, fan-out and a fixed worker count. Often this needs heavy frameworks or a lot of hand-written code. LangGraph does it in a few lines, even with no LLM involved. Think of any workload that fans out over a list, such as documents, tickets or sensor files, as a candidate.

## In the product: swarm and scoreboard

The dispatcher and swarm also run inside the dashboard. A user picks **N** (claims at once), starts a dispatch, watches claims flow through with live statuses (in progress, decided, waiting for sign-off), and reads a **scoreboard** comparing runs.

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

- **Scoreboard inputs:** the data set (the evaluation set, or the held-out set not yet touched), how many claims, and how many agents at once. Results update live and every run is stored. Surfacing metrics in the product is often more powerful for the business than leaving them in Langfuse.
- **Human sign-off still works:** claims that need approval wait, a handler signs off, and the claim becomes decided at once.
- **Retries came free** thanks to `RetryPolicy`.
- **In Langfuse,** filter to root observations to see one trace per LangGraph run. The thread ID is the claim, so each claim is its own trace (see [One thread ID or one per claim](#one-thread-id-or-one-per-claim)).

Results on the 25-claim evaluation set:

| | 5 agents at once | 25 agents at once |
| --- | --- | --- |
| Total time | 1 min 33 s | Less, but **not 5 times less** (about two-thirds of the time) |
| Model cost per claim | about 0.1 of a cent | very similar |
| Quality | cost of mistakes $456, 84% straight through | very similar |

- Quality and cost stay the same, as expected: more workers do not change the agent.
- **Likely cause of the sub-linear speed-up: database contention.** Every agent writes checkpoints at every step to Postgres on a small instance, on top of claim and policy reads. This is a guess, not a measurement. Scaling out moves the bottleneck, so measure before assuming N agents means N times faster.
- **Record which model ran.** A product left on a different default model from the labs was only noticed from model names in Langfuse traces. Set a default in code, allow an override in `.env`, and check traces.

## Common pitfalls

- **Forgetting the reducer.** Parallel results overwrite each other unless `results` has one such as `operator.add`.
- **Unbounded fan-out.** With no `max_concurrency` you can hit 429 errors and the database connection cap.
- **Retrying a side effect.** A retry after a timeout may repeat a payment. Make the action idempotent with the claim ID.
- **Expecting a swarm to improve accuracy.** It improves time, not quality. Treat small score differences between runs as noise until repeated (my addition: repeat runs before drawing a conclusion).
- **Assuming linear speed-up.** Shared resources such as the database cap it.
- **Not recording which model ran.** A default in code can differ from the lab's. Verify in traces.
- **Sharing one thread ID when claims need a human.** One paused claim then holds up the whole graph.

## Vocabulary

| Term | Meaning |
| --- | --- |
| Dispatcher | A graph that lists jobs, fans them out and collects results. |
| `Send` | LangGraph object that starts a node with its own input. |
| Fan-out / fan-in | Splitting one job into many, then combining the results. |
| `max_concurrency` | Cap on how many nodes run at the same time. |
| `RetryPolicy` | Per-node rule for re-running after an exception. |
| 429 | HTTP "too many requests" rate-limit error. |
| Weakest link | The slowest claim, which decides total time. |

## Related

- [LangGraph basics: state, nodes, edges](langgraph-state-nodes-edges.md): reducers and conditional edges.
- [Checkpoints and threads](langgraph-checkpoints-and-threads.md): why a crashed run only repeats unfinished work.
- [Agent teams, swarms and fleets](agent-teams-swarms-and-fleets.md): the buzzwords behind a swarm.
- [Evaluating agents](evaluating-agents.md) and [Observability with Langfuse](observability-with-langfuse.md): metrics and scores.
- [Supabase](supabase-database-and-auth.md): the connection limits.
