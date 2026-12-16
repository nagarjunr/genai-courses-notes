# Human in the Loop with LangGraph: interrupt and resume

Some decisions need a person. This note shows how LangGraph pauses a graph for human approval with `interrupt()` and continues with `Command(resume=...)`, what to watch for when the node runs again, and how to design the human's step. It builds on [LangGraph state management](langgraph-checkpoints-and-threads.md), because the pause only works with a checkpointer.

## Why use `interrupt`

You could code approval by hand: have the agent output "human approval needed", show a pop-up, then invoke the graph again with the answer. LangGraph makes this simple. You say `interrupt`, and later, when the human presses a button, you say `resume`. There is no loop of running the graph, inspecting the output and deciding whether to ask someone.

## The code

```python
def approval(state: ClaimState):
    answer = interrupt({"payout": state["payout"]})
    return {"approved_by": answer["handler"]}

# Later, in any process, when a handler approves
graph.invoke(Command(resume={"handler": "Dana Whitfield"}), config)
```

- `approval` is a **node**. Its first act is `interrupt(...)`: stop, human needed. The value passed in (the payout) is what you show the person.
- Later, even in another process, when a handler approves, you `invoke` the graph with `Command(resume=...)` and the same `config` (the thread ID). The answer comes back as the return value of `interrupt`, and the node carries on: here it returns who approved.

```mermaid
sequenceDiagram
    participant G as Graph (thread CLM-1003)
    participant C as Checkpointer
    participant H as Handler
    G->>G: approval node runs, calls interrupt(payout)
    G->>C: state saved, graph stops
    Note over G,H: hours, days or months may pass, nothing is running
    H->>G: invoke(Command(resume={handler: ...}), config)
    C-->>G: load state for the thread
    G->>G: approval node runs again, interrupt returns the answer
    G->>G: continue to the payment node
```

### What follows from this design

| Fact | Consequence |
| --- | --- |
| **The wait can last days.** Nothing is waiting: the state sits in the checkpointer, and you just call the graph again when you have the answer. | Approval can come hours, days or months later. |
| **The node runs again.** On resume the whole approval node runs a second time, from the top. | Code before `interrupt()` runs twice. Do not do side effects there (for example paying without checks). |
| **Pay in a node of its own.** | The payment runs once, after the approval. |

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 380, "nodeSpacing": 25, "rankSpacing": 30}}}%%
flowchart LR
    D["decide"] -.-> AP["approval<br/>interrupt(), no side effects"] --> P["pay<br/>runs once, after approval"] --> E(["END"])
    classDef n fill:#fef3c7,stroke:#f59e0b,color:#78350f
    classDef a fill:#dbeafe,stroke:#3b82f6,color:#1e3a5f
    class D,P n
    class AP a
```

### A side note on return values

The approval node takes a state but returns only `{"approved_by": ...}`, not a whole new state. That is allowed: whatever a node returns goes into the **reducer**, which combines it with the current state. It does not become the new state by itself (see [LangGraph basics](langgraph-state-nodes-edges.md)).

## Designing the human's step

The decision about which steps need approval is a conversation with your client or business sponsor, and a key FDE task: understand the risks, trade-offs and thresholds. Four things to decide:

| Decision | Options and examples |
| --- | --- |
| **When to ask** | Above a limit (for example a payment over a threshold), when the agent is unsure (an eval or output below a threshold), before anything irreversible. |
| **What the handler sees** | The decision, the amount, and the reasons with the policy section. Maybe also related history: a $10 claim looks different if the person made 10,000 of them last week. |
| **What they can do** | Approve, reject, or change the amount, with a note for the agent. It may be more than approve or reject. |
| **What gets recorded** | Who decided, when, and what they were shown. |

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 380, "nodeSpacing": 25, "rankSpacing": 30}}}%%
flowchart TB
    H["Designing the human's step"]
    H ~~~ A["When to ask<br/>above a limit, when the agent is unsure, before anything irreversible"]
    A ~~~ B["What the handler sees<br/>the decision, the amount and the reasons with the policy section"]
    B ~~~ C["What they can do<br/>approve, reject or change the amount, with a note for the agent"]
    C ~~~ D["What gets recorded<br/>who decided, when, and what they were shown"]
    classDef h fill:#f1f5f9,stroke:#64748b,color:#1e293b
    classDef a fill:#dcfce7,stroke:#22c55e,color:#14532d
    classDef b fill:#fef3c7,stroke:#f59e0b,color:#78350f
    classDef c fill:#fee2e2,stroke:#ef4444,color:#7f1d1d
    classDef d fill:#dbeafe,stroke:#3b82f6,color:#1e3a5f
    class H h
    class A a
    class B b
    class C c
    class D d
```

### Judging the risk

Do a risk assessment of the activities and set the human threshold from it. Examples from the lecture:

- A wire transfer cannot be reversed. Some other payments can be reversed in an emergency, so the kind of payment matters.
- A transfer between accounts inside your system is lower risk than one out of your platform.

### The cost of too much human review

Escalating is usually good, but trade it off against:

- **Cost:** involving a person is expensive (in the course's cost matrix a needless referral cost $50).
- **Speed:** a simple $100 refund is quicker to pay right away.
- **Decision fatigue:** if everything goes to a person, they click "yes, yes, yes" and may miss the one that matters. Use humans where human judgment is needed, so each decision that reaches them deserves their time.

## Common pitfalls

- **Side effects before `interrupt()`.** The node reruns on resume, so they run twice. Put payments in their own node after the approval.
- **Catching the interrupt by accident.** `interrupt()` works by raising an exception that LangGraph catches. If your node wraps code in a broad `try`/`except` that catches high-level exceptions, you can swallow LangGraph's own exception, and then interrupt silently stops working. If interrupt misbehaves, check your exception handling first.
- **Resuming with a different thread ID.** The graph needs the same `config` to find the saved state.
- **No checkpointer.** `interrupt` needs saved state to wait on (my addition, since the pause relies on the checkpointer from the previous note).
- **Sending everything for approval.** It causes decision fatigue and delay.
- **Showing too little.** A handler with only the claim cannot decide well. Decide what context they need.
- **Not recording the decision.** Keep who, when and what they saw.

## A framework trade-off

`interrupt` is a good example of what an opinionated framework gives you and what it costs. It makes something that could be complex very clean, but it works through framework "voodoo" (raising and catching exceptions). If you do something the framework does not expect, you get weird behaviour and puzzling stack traces: you are fighting the framework. That is the downside of a framework like LangGraph, against the upside of durable execution out of the box. See [The spectrum of agent frameworks](agent-frameworks.md).

## Vocabulary

| Term | Meaning |
| --- | --- |
| `interrupt()` | Pauses the graph until someone answers. |
| `Command(resume=...)` | What you pass to `invoke` to continue after a pause, carrying the answer. |
| Human in the loop | A person approves or decides at a point in the workflow. |
| Decision fatigue | A person approving too many things stops paying attention. |
| Irreversible action | Something that cannot be undone, such as a wire transfer. |

## Related

- [LangGraph state management: reducers, checkpoints and threads](langgraph-checkpoints-and-threads.md): the checkpointer that holds the paused state.
- [LangGraph basics: state, nodes and edges](langgraph-state-nodes-edges.md)
- [Durable execution and LangGraph](durable-execution-and-langgraph.md)
- [Evaluating agents](evaluating-agents.md): the $50 needless-referral cost and straight-through rate.
