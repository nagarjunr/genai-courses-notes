# LangGraph State Management: Reducers, Checkpoints and Threads

This note goes deeper on how LangGraph manages state, the "secret sauce" that makes durable workflows possible. It covers reducers and super-steps, checkpoints, threads, checkpointers (in memory or Postgres), how to resume after a crash, and four ways to make sure an agent never pays twice. It builds on [LangGraph basics: state, nodes and edges](langgraph-state-nodes-edges.md). If you know React Redux, much of this will feel familiar.

## Combining updates: reducers

Nodes can run **in parallel**, each taking the same starting state and changing different parts of it.

- **State X** has several fields (the slide draws six boxes).
- **Node 1** takes X and returns **update Y**: it changes two fields and does not touch the rest.
- **Node 2** takes the same X and returns **update Z**: it changes two other fields.
- The **reducers** combine Y and Z with X into a **new state**: untouched fields stay as they were, node 1's fields come from Y, node 2's from Z.

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 380, "nodeSpacing": 25, "rankSpacing": 30}}}%%
flowchart LR
    X["State X<br/>(immutable)"] --> N1["node 1"] --> Y["Update Y<br/>2 fields changed"]
    X --> N2["node 2"] --> Z["Update Z<br/>2 other fields changed"]
    X --> R["Reducers combine<br/>Y and Z with State X"]
    Y --> R
    Z --> R
    R --> NS["New state<br/>saved as a checkpoint"]
    classDef n fill:#fef3c7,stroke:#f59e0b,color:#78350f
    classDef s fill:#dcfce7,stroke:#22c55e,color:#14532d
    classDef u fill:#dbeafe,stroke:#3b82f6,color:#1e3a5f
    classDef c fill:#fee2e2,stroke:#ef4444,color:#7f1d1d
    class N1,N2 n
    class X s
    class Y,Z u
    class R,NS c
```

- A **reducer** is a function you write, or a default LangGraph provides, that says how to combine updates. You declare it when you define the state.
- **State X stays immutable.** Node code may not reach into X and change a field. It can only return an update. The reducers produce a **new** state object, which becomes the official state.
- One round like this (a turn of the graph that produces a new state) is a **super-step**. In LangGraph's code it is often just called a **step**. If in doubt: a run through the graph to update things and arrive at a new state is a super-step.

### Why this matters

This is the secret sauce of LangGraph: snapshots plus reducers give a reliable way to combine updates from anywhere in the graph, and let you rewind and go forwards again. A familiar analogy is **Google Docs**: many people (think of them as nodes) edit at the same time, all changes are combined, and you can undo back to earlier states.

## Checkpoints

After every super-step, LangGraph **saves the state**. That save is a **checkpoint**. For an agent, tools, agent again, then a human approval, each of the four steps gets a checkpoint. You can go back in time: undo the approval or the tool call and start the clock again from that snapshot.

## Threads

The state is not quite "the whole universe". It is one level finer, per **thread**. A thread is like a conversation thread: its own state and its own set of checkpoints, identified by a **thread ID** you specify in code.

- A chatbot: each user is a thread. Another user's thread is completely separate. If the first user leaves for lunch and comes back, their state is still there and they carry on.
- In the UnderCover claims graph: **one thread per claim**, with the claim ID as the thread ID. Each claim is its own invocation with its own checkpoints and state, so a claim that needs repeating or a payment is handled in an organised, durable way.

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 380, "nodeSpacing": 25, "rankSpacing": 30}}}%%
flowchart LR
    A1["agent"] --> T["tools"] --> A2["agent"] --> AP["approval"]
    A1 -.-> C1(["checkpoint"])
    T -.-> C2(["checkpoint"])
    A2 -.-> C3(["checkpoint"])
    AP -.-> C4(["checkpoint"])
    C1 & C2 & C3 & C4 --> DB[("Postgres checkpointer<br/>thread_id CLM-1003")]
    classDef a fill:#dcfce7,stroke:#22c55e,color:#14532d
    classDef t fill:#fef3c7,stroke:#f59e0b,color:#78350f
    classDef p fill:#dbeafe,stroke:#3b82f6,color:#1e3a5f
    classDef d fill:#f1f5f9,stroke:#64748b,color:#1e293b
    class A1,A2 a
    class T t
    class AP p
    class C1,C2,C3,C4,DB d
```

### Checkpointers

The place where checkpoints are saved is a **checkpointer**. There are several:

| Checkpointer | Use |
| --- | --- |
| **In-memory** | The simplest. Checkpoints live in memory, so they are lost when the process ends. |
| **Postgres** | Production strength. Saves to a Postgres SQL database. The course uses it (with Supabase). |

### The whole thing in four lines

```python
checkpointer = PostgresSaver(connection)
graph = builder.compile(checkpointer=checkpointer)
config = {"configurable": {"thread_id": "CLM-1003"}}
graph.invoke(claim, config, durability="sync")

graph.invoke(None, config)    # carry on after a crash
```

1. Create a Postgres checkpointer.
2. **Compile** the graph (designed earlier) with that checkpointer.
3. Make a `config` with the thread ID, here the claim ID. All state and checkpoints are tied to it and kept apart from other IDs.
4. `invoke` with the starting state (the claim) and the config. Each super-step is saved in Postgres under that thread ID.

To carry on after a crash, call `invoke` with `None` as the input and the **same config**. LangGraph finds the thread's latest checkpoint and continues. (`durability="sync"` is explained next.)

## Never pay twice

After a crash, **the step that was running starts again**. So a step that has side effects, such as paying a claim, may run twice unless you guard it. The slide gives four defences:

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 380, "nodeSpacing": 25, "rankSpacing": 30}}}%%
flowchart TB
    C["After a crash, the running step starts again"]
    C ~~~ K["1 Idempotency key on every action<br/>the claim ID makes a second payment for the same claim do nothing"]
    K ~~~ R["2 Check the system of record<br/>ask the database whether the claim has already been paid"]
    R ~~~ S["3 Save state before moving on<br/>durability=sync writes each checkpoint before the next step"]
    S ~~~ T["4 Test by stopping the run<br/>kill it part way, run it again and count the payments"]
    classDef c fill:#fee2e2,stroke:#ef4444,color:#7f1d1d
    classDef g fill:#dcfce7,stroke:#22c55e,color:#14532d
    class C c
    class K,R,S,T g
```

| Defence | What it means |
| --- | --- |
| **Idempotency key** | Give every action a key (the claim ID) so repeating it for the same claim does nothing. |
| **Check the system of record** | Ask the database whether the claim has already been paid before paying. |
| **Save the state before moving on** | With `durability="sync"`, each checkpoint is written **before** the next step runs. |
| **Test it by stopping the run** | Kill the run part way, run it again and **count the payments**. |

## What the lab showed

Run on the UnderCover graph, with a Postgres checkpointer on Supabase:

| Scenario | Result |
| --- | --- |
| A small claim (a $243 payout) | Ran straight through to `pay`. The run was checkpointed in Postgres. |
| A $3,750 claim | Paused at the approval node with a message that a handler must approve. The interrupt payload shows why it paused. A second `invoke` with `Command(resume=...)` and the handler's name finished it and paid. |
| Payments table | Both payments recorded, and the approved one shows who approved it. |
| Calling `pay` again by hand | Said "already paid". The node checks the database first, so a repeat cannot pay twice. |
| **Crash**: a $2,240 claim waiting for approval, then the Python kernel is restarted | The new process knew nothing locally, but after reconnecting it still reported the claim as waiting. A handler approved, and it paid. |
| State history | Shows the checkpoints in order: start, agent, tools, agent, decide, approval, pay. You can rewind to any of them. |

Lessons:

- **Resume works across processes and machines.** The only link is the thread ID and the database URL, so another computer pointed at the same database could approve the claim. (The lecturer suggests trying it.)
- **The `pay` node protects itself.** It is a plain function that inserts a payment only if none exists for that claim, in a single query. Design every node on the assumption it may run again, so it checks the state and the database and never does something twice. This is the "check the system of record" defence from above.
- **Look at the checkpoints.** In the Supabase table editor, switch the schema to the one the lab uses, open the checkpoints table, and you see one row per checkpoint with its thread ID.
- **Read the interrupt result.** The invoke result shows the graph is paused, and the pause message carries the data the human needs.
- The lab only supports approval. As an exercise idea, add a way to reject.

## Common pitfalls

- **Editing the old state inside a node.** It mutates a snapshot and corrupts checkpoints. Return an update.
- **Using the in-memory checkpointer in production.** A crash loses everything. Use Postgres or similar.
- **One thread ID for everything.** All runs would share state. Use one per conversation or claim.
- **Assuming a crash resumes after the failed step.** The step that was running starts again, so side effects must be safe to repeat.
- **Trusting durability without testing.** Stop a run part way and count payments (the slide's fourth point).
- **Mixing up step and super-step.** They usually mean the same round of the graph.

## Vocabulary

| Term | Meaning |
| --- | --- |
| Reducer | A function that says how to combine a node's update with the existing state. |
| Super-step | One round of the graph that produces a new state (often just "step"). |
| Checkpoint | A saved snapshot of the state after a super-step. |
| Thread | One independent run, with its own state and checkpoints. |
| Thread ID | The identifier for a thread (here the claim ID). |
| Checkpointer | The storage for checkpoints: in-memory or Postgres. |
| Idempotency key | A key that makes repeating an action have no extra effect. |
| System of record | The authoritative database, such as the one that records payments. |
| `durability="sync"` | Write each checkpoint before the next step starts. |

## Related

- [LangGraph basics: state, nodes and edges](langgraph-state-nodes-edges.md)
- [Durable execution and LangGraph](durable-execution-and-langgraph.md): why runs must survive crashes and waits.
- [Agent memory with agentic RAG over MCP](agent-memory-with-agentic-rag-over-mcp.md): memory across conversations, a different idea from checkpoints.
