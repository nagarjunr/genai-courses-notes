# LangGraph Basics: State, Nodes and Edges

Every LangGraph graph is built from three parts: **state**, **nodes** and **edges**. This note defines each, shows how a graph is built by hand, and explains what "state is immutable" really means. It builds on [Durable execution and LangGraph](durable-execution-and-langgraph.md). Until now `create_agent` built these graphs for you, like a wizard. From here you build them line by line, which is more work at first but gives granular control.

## The three parts

| Part | What it is | In practice |
| --- | --- | --- |
| **State** | A snapshot of everything LangGraph needs to know about the run: all the information needed to recreate exactly what is going on. | A Python object with fields. **Saved at every step.** |
| **Node** | A unit of work, an operation in the workflow. | A **Python function** that takes the state and returns what it changed. |
| **Edge** | The relationship between nodes, which node runs next. | **Fixed** (always) or **conditional** (chosen by a function). |

### State

If the state was X, then Y, then Z, all three are saved and can be recalled at any point. You can **rewind** to Y or X. This is what makes durable execution and replay possible (see [Durable execution and LangGraph](durable-execution-and-langgraph.md)).

The state is modelled as a Python class that you write, with one field for each piece of information. In the course the claim workflow uses a class called `ClaimState`. Running the graph means moving from one `ClaimState` instance to a new one.

### Nodes

A node starts with some state and returns the new state after its operation. (The exact return rule involves a **reducer**, covered in the next lecture, see below.) In the claim example the nodes are (roles inferred from their names, since the lab defines them later):

| Node | Role |
| --- | --- |
| `agent` | Calls the LLM. |
| `tools` | Runs tools such as `calculate_payout` (a ready-made `ToolNode`). |
| `decide` | Turns the agent's output into a decision. |
| `approval` | A human approval step. |
| `pay` | Pays the claim. |

### Edges

If node B depends on node A, and C on B, you draw an edge A to B and B to C. `START` and `END` are special nodes for the beginning and end of the journey.

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 380, "nodeSpacing": 25, "rankSpacing": 30}}}%%
flowchart LR
    S(["START"]) --> N1["node 1"]
    N1 -.-> N2["node 2"]
    N1 -.-> N3["node 3"]
    N2 --> E(["END"])
    N3 --> E
    classDef node fill:#fef3c7,stroke:#f59e0b,color:#78350f
    classDef sp fill:#f1f5f9,stroke:#64748b,color:#1e293b
    class N1,N2,N3 node
    class S,E sp
```

Solid arrows are **fixed edges** (`START` to `node 1` always happens). Dashed arrows are **conditional edges**: depending on the circumstances you go to node 2 or node 3. If you have used an automation tool such as n8n or Zapier, this is the same idea: nodes are the boxes and edges are the lines.

## Building the graph by hand

This is the slide's code. It builds the claim graph below it.

```python
builder = StateGraph(ClaimState)
builder.add_node("agent", agent)
builder.add_node("tools", ToolNode([calculate_payout]))
builder.add_node("decide", decide)
builder.add_node("approval", approval)
builder.add_node("pay", pay)
builder.add_edge(START, "agent")
builder.add_conditional_edges("agent", after_agent)
builder.add_edge("tools", "agent")
builder.add_conditional_edges("decide", after_decide)
builder.add_edge("approval", "pay")
builder.add_edge("pay", END)
```

- `StateGraph(ClaimState)` starts the graph and names the state class.
- Five `add_node` calls give each node a name and the function to call (state in, state out).
- Six edge calls: four fixed (`add_edge`) and two conditional (`add_conditional_edges`). The conditional ones take a **routing function** (`after_agent`, `after_decide`) that picks the next node. LangGraph turns the description into a dependency graph.

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 380, "nodeSpacing": 25, "rankSpacing": 30}}}%%
flowchart TB
    S(["START"]) --> A["agent"]
    A -.-> T["tools"]
    T --> A
    A -.-> D["decide"]
    D -.-> AP["approval"]
    D -.-> P["pay"]
    D -.-> E(["END"])
    AP --> P
    P --> E
    classDef node fill:#fef3c7,stroke:#f59e0b,color:#78350f
    classDef sp fill:#f1f5f9,stroke:#64748b,color:#1e293b
    class A,T,D,AP,P node
    class S,E sp
```

The agent loops through `tools` until it is ready, then `decide` routes to an approval step, straight to payment, or to the end (for example a decline or a referral). The conditional edges come from `after_agent` and `after_decide`, which the lab defines.

## Practical points from building the claim graph

- **`create_agent` returns a graph, not an agent object.** Its type is `langgraph.graph.state.CompiledStateGraph`. You can draw it (the compiled graph has a Mermaid drawing method, and in a Jupyter notebook just typing the variable displays the picture). The drawing is a simple model-and-tools graph. Do not read the dotted line from tools back to the model too literally: the lecturer suspects it is a quirk of how the diagram is generated.
- **State as a `TypedDict`.** List the fields as keys. `ClaimState` holds `messages` (the chat messages), `claim_id`, `decision`, `payout`, `rationale` and `approved_by`. Pydantic objects also work and are common, and almost any type is allowed.
- **Any function that takes a state and returns a piece of state is a node.** A reducer merges what it returns into the current state.
- **Bind tools and structured output before using a model in a node.** Unlike `create_agent`, you must call the model's `bind_tools(...)` for the agent node, and `with_structured_output(...)` for a node that must return a structured decision.
- **Routing functions hold the decision logic.** `after_agent` returns `tools` if the model called tools, otherwise `decide`. `after_decide` returns `end` if the decision is not approve, `approval` if the payout is above the approval limit ($1,000 here), and otherwise `pay`.
- **`compile` with the checkpointer** turns the builder into the runnable graph.
- **Trace the graph on paper.** Match each node to its function and each edge to its code. Nothing is magic. If it is a lot at first, remember `create_agent` does it all too, and a simpler graph first is fine.

## State is immutable, which does not mean it never changes

The state of the system obviously changes as the workflow runs. What "immutable" means is that **a given state object cannot be modified**. It is a snapshot of the universe. A node does not dig into the object and change its fields. It takes one snapshot and produces a **new** one. So state X is immutable, state Y is immutable, but you move from X to Y. The same idea is used in other graph and state frameworks such as React Redux.

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 380, "nodeSpacing": 25, "rankSpacing": 30}}}%%
flowchart LR
    X["State X<br/>(never edited)"] -->|"node runs"| Y["State Y<br/>(new snapshot)"] -->|"next node"| Z["State Z<br/>(new snapshot)"]
    classDef s fill:#dbeafe,stroke:#3b82f6,color:#1e3a5f
    class X,Y,Z s
```

Because every snapshot is kept, you can rewind to any earlier one and replay from there.

## Not only for AI

Nothing here is specific to LLMs. LangGraph is a framework for running **any workflow** in a bulletproof way, using a dependency graph. The nodes could do anything, and in this course they happen to call LLMs. Dependency-graph platforms are older than LLMs. The LangChain team saw durable, repeatable execution as the Achilles heel of agentic AI, so they applied the discipline of dependency management to that field.

## A small correction: reducers

"A node takes the old state and returns a new state" is not quite exact. When you define a state class you also tell LangGraph about a **reducer**: the rule for combining the changes a node returns with the current state. It is what applies one node's updates to the overall state. The slide puts it as: a reducer is a function that tells LangGraph how to combine a new state with the existing state (the end of the line is cut off in the image, so the last words are my reading). See [LangGraph state management: reducers, checkpoints and threads](langgraph-checkpoints-and-threads.md) for the full explanation.

## Common pitfalls

- **Editing the state object inside a node.** Return the changes instead. State is a snapshot.
- **Thinking a graph must be an agent.** A node is any function.
- **Forgetting the routing function on a conditional edge.** Conditional edges need a function that returns the next node.
- **Treating `START` and `END` as ordinary nodes.** They only mark the beginning and end.

## Vocabulary

| Term | Meaning |
| --- | --- |
| State | A snapshot of everything about the run, saved at every step. |
| Node | A function that takes the state and returns what it changes. |
| Edge | The connection that decides which node runs next. |
| Fixed edge | An edge that is always followed. |
| Conditional edge | An edge where a function chooses the next node. |
| `StateGraph` | The builder class, created with your state class. |
| `START` / `END` | Special nodes for the beginning and end. |
| Immutable state | A state object cannot be changed, you create a new one. |
| Reducer | The rule that merges a node's changes into the current state. |

## Related

- [Scaling with a LangGraph dispatcher](scaling-with-a-langgraph-dispatcher.md): reducers and conditional edges used for fan-out, with no LLM.

- [LangGraph state management: reducers, checkpoints and threads](langgraph-checkpoints-and-threads.md): the next step.
- [Durable execution and LangGraph](durable-execution-and-langgraph.md): why graphs and durable state matter.
- [Building an agent with LangChain create_agent](langchain-create-agent.md): the wizard that builds a similar graph for you.
- [The agent loop](agent-loop.md): the agent and tools loop that the `agent` and `tools` nodes implement.
- [Evaluating agents](evaluating-agents.md): the UnderCover claim decisions the graph produces.
