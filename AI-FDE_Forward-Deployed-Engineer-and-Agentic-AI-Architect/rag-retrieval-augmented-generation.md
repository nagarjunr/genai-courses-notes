# RAG and Agentic RAG

**RAG** (retrieval-augmented generation) means: before you ask the LLM a question, look up relevant information in your own data and paste it into the prompt. The model then answers using that text instead of relying only on what it memorised in training. This note covers traditional RAG, the one-pass kind that was popular after ChatGPT and before agents, then **agentic RAG**, where an agent decides what to search for, and agentic RAG with a research sub-agent. It covers why agent-to-agent protocols are rarely the issue, then how to evaluate retrieval and when to choose RAG, agentic RAG or fine-tuning.

## The idea in one example

A user asks: "What is the price to fly from New York to London?"

- **Without RAG**, the LLM answers from its training data and pattern matching. It may or may not be right.
- **With RAG**, your software first searches your database for anything relevant. It then sends the LLM a message like: "The user asked this question. Here is some information from the database that might be relevant. Please answer." The LLM replays the price from that text, because that is the most likely continuation.

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 380, "nodeSpacing": 25, "rankSpacing": 30}}}%%
flowchart TB
    subgraph TOP["Search for relevant context and add it to the prompt"]
        direction LR
        U["User question<br/>price NY to London?"] --> S["Retrieve context<br/>semantic search"]
        S -->|"relevant chunks (text)"| L["LLM call<br/>question + chunks"]
        U -.-> L
        L --> A["LLM answer"]
        DB[("Your data")] --> S
    end
    subgraph HOW["How semantic search works"]
        direction LR
        C1["1 Chunk<br/>split the documents into passages<br/>a few hundred words long"] --> C2["2 Embed<br/>an embedding model turns each chunk<br/>into a vector of numbers"] --> C3["3 Search<br/>embed the question and find the<br/>nearest chunks in a vector database"]
    end
    TOP ~~~ HOW
    class U,A blue
    class L green
    class S,C1,C2,C3 yellow
    class DB grey
    style TOP fill:#0b2c33,stroke:#1c4a55,color:#9fe8d0
    style HOW fill:#0b2c33,stroke:#1c4a55,color:#9fe8d0
    classDef blue fill:#0e86a8,stroke:#0a5f78,color:#ffffff
    classDef green fill:#1fd1a1,stroke:#12997a,color:#06241c
    classDef yellow fill:#ffc455,stroke:#c99020,color:#2b1d00
    classDef salmon fill:#f2735a,stroke:#b9472f,color:#ffffff
    classDef grey fill:#6f8f9c,stroke:#4a6570,color:#ffffff
    linkStyle default stroke:#5fa8b3,stroke-width:2px
```

There is no voodoo in the call to the LLM. You could paste the same prompt into ChatGPT by hand ("the ticket price is $699, now answer the question") and it would give the same kind of answer. All the cleverness is in the retrieval step.

The slide shows it as four boxes: user question, retrieve context (semantic search), LLM call, LLM answer. The semantic search box expands into three steps: **chunk**, **embed**, **search** (embed the question and find the nearest chunks in a vector database).

## The hard part: finding the relevant data

A plain string search fails because people phrase things differently. "Cost to fly to Heathrow", "price of a ticket to the capital of England" and "how much is a flight to London" mean the same thing but share few words. Older fuzzy-search techniques were janky. RAG's breakthrough is **semantic search**: search by meaning.

## Semantic search with embeddings

Semantic search uses a second, different kind of LLM.

| | Generating LLM | Embedding model |
| --- | --- | --- |
| Also called | Autoregressive LLM, the "normal" LLM | Encoder |
| Does | Produces text one token at a time | Turns text into a list of numbers (a **vector**) |
| Output | Text | Typically more than a thousand numbers, a point in multi-dimensional space |
| Role in RAG | Writes the final answer | Finds relevant data |

Embedding models are trained so that text with a similar meaning lands at nearby points, even when the words differ. "What is the cost of a ticket to Heathrow?" and "What's the price to fly to London?" share few words but end up close together.

### Preparing the data (done ahead of time)

1. **Chunk** your documents into pieces. Chunks can be small, medium or large. The course slide suggests passages a few hundred words long.
2. **Embed** each chunk: turn it into a vector.
3. **Store** the vector together with its original text in a **vector database**.

This is a one-off step, then kept up to date as the data changes.

### Answering a question (every time)

1. **Embed the question** (turn it into a vector with the same embedding model).
2. **Look up the nearest chunks** in the vector database. Near in space means similar in meaning.
3. **Build the prompt** from the question and the **text** of those chunks.
4. **Call the generating LLM** and return its answer.

```mermaid
sequenceDiagram
    participant U as User
    participant App as Your software
    participant E as Embedding model
    participant V as Vector database
    participant L as Generating LLM
    Note over App,V: Ahead of time: chunk, embed and store the data
    U->>App: What does it cost to fly to Heathrow?
    App->>E: Embed the question
    E-->>App: vector
    App->>V: Find nearest chunks
    V-->>App: "Ticket NY to London is ..." (text)
    App->>L: Question + chunk text
    L-->>App: Answer
    App-->>U: Answer
```

## Common pitfalls

- **Thinking vectors go to the generating LLM.** They do not. The generating LLM only ever sees text. Vectors exist only inside the retrieval step. The generating model does not know an embedding model was used at all, only that it was handed some context.
- **Mixing up the two models.** The embedding model and the generating model are independent. You can change one without touching the other (but if you change the embedding model, re-embed the whole database, since vectors from different models are not comparable) (my addition).
- **Assuming retrieved text is relevant.** The prompt says the chunks "might be relevant, or might not". Retrieval can return poor matches, and the LLM will still try to use them (my addition).

## Limitation of traditional RAG

Traditional RAG is **one pass**: embed the question, look up, call the LLM once, return the answer. As the slide puts it, standard RAG searches once, with the user's question, before the model is called. There is no loop and no chance to look again if the first lookup was poor.

### The cottage industry of RAG tricks

Because retrieval was the weak spot, many techniques grew up to improve the retrieval step:

- **Query rewriting:** use an LLM to rewrite the user's question into one better suited to vector search.
- **Query expansion:** turn one question into several searches.
- **Document rewriting and semantic chunking:** break the chunks up differently.
- **Re-ranking, hierarchical RAG, graph RAG** and more.

Frameworks added many layers and abstractions around these (the lecturer singles out LangChain as guilty). Most are now obsolete, because agentic RAG gets the same effects more simply. The lecturer also felt people over-engineered instead of sticking to basics: you are trying to find relevant context, so build a good evaluation and iterate until the process works. You will still hear these names, so know what they mean.

## Agentic RAG

Same idea, with an agentic flavour. The question goes to an **agent** instead of straight into a vector search, and the agent gets a **retrieve context tool** that does semantic search (text in, similar chunks out). It can call the tool many times and keeps going until it is ready to answer. That is all it is: simpler, more agentic, and it works well.

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 380, "nodeSpacing": 25, "rankSpacing": 30}}}%%
flowchart TB
    subgraph MAIN["Agentic RAG"]
        direction LR
        U["User<br/>question"] --> A["Agent"]
        A --> R["Answer"]
        A <-->|"Tool"| T["Retrieve context<br/>semantic search"]
        T --- V[("Vector database")]
    end
    subgraph B["The agent decides when to search and what to search for"]
        direction TB
        B1["Writes its own queries<br/>rephrases the question or splits it into several searches"]
        B2["Searches as needed<br/>follows up on what it finds, or skips the search"]
        B3["Checks the results<br/>searches again when the passages miss the point"]
    end
    class U,R blue
    class A green
    class T yellow
    class V grey
    class B1,B2,B3 salmon
    MAIN ~~~ B
    style MAIN fill:#0b2c33,stroke:#1c4a55,color:#9fe8d0
    style B fill:#0b2c33,stroke:#1c4a55,color:#9fe8d0
    classDef blue fill:#0e86a8,stroke:#0a5f78,color:#ffffff
    classDef green fill:#1fd1a1,stroke:#12997a,color:#06241c
    classDef yellow fill:#ffc455,stroke:#c99020,color:#2b1d00
    classDef salmon fill:#f2735a,stroke:#b9472f,color:#ffffff
    classDef grey fill:#6f8f9c,stroke:#4a6570,color:#ffffff
    linkStyle default stroke:#5fa8b3,stroke-width:2px
```

The slide lists three things the agent does that traditional RAG could not:

| Behaviour | What it means |
| --- | --- |
| **Writes its own queries** | Rephrases the question or splits it into several searches. For "How much does it cost to fly to Heathrow?" it might search "ticket prices New York to London" and "ticket prices from NYC airports to LHR". This replaces query rewriting and expansion. |
| **Searches as needed** | Follows up on what it finds, or skips the search when it is not needed. |
| **Checks the results** | Searches again, with a refined query, when the passages miss the point. |

This is a good example of autonomy letting you solve harder problems: the agent chooses the tool inputs and the number of calls. The pros and cons of each approach are compared below.

### Agentic RAG with a research sub-agent

It is common to go one step further and move the retrieval into a separate **research agent**. This is a sub-agent used because it gives better outcomes, not because humans divide work that way.

- The main agent's tool changes from "look up context for this string" to "go and do research on this question".
- That tool runs a **research agent**, which has its own focused prompt and many tools: semantic search, web search, a SQL query over a relational database, digging through markdown files, business tools.
- It returns a **researched brief** to the main agent.

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 380, "nodeSpacing": 25, "rankSpacing": 30}}}%%
flowchart TB
    subgraph MAIN["Agentic RAG with a sub-agent: a research agent searches several sources and reports back"]
        direction LR
        U["User<br/>question"] --> M["Agent"]
        M --> R["Answer"]
        M <-->|"Tool: do research"| RA["Research agent"]
        RA <-->|"Tools"| S1["SQL query"]
        RA <-->|"Tools"| S2["Semantic search"]
        RA <-->|"Tools"| S3["Web search"]
    end
    subgraph B["Why use a research sub-agent"]
        direction TB
        B1["Many sources<br/>a database, a vector store and the web"]
        B2["Context isolation<br/>only the findings come back to the main agent"]
        B3["Deep research<br/>several research agents can work in parallel"]
    end
    class U,R blue
    class M,RA green
    class S1,S2,S3 yellow
    class B1,B2,B3 grey
    MAIN ~~~ B
    style MAIN fill:#0b2c33,stroke:#1c4a55,color:#9fe8d0
    style B fill:#0b2c33,stroke:#1c4a55,color:#9fe8d0
    classDef blue fill:#0e86a8,stroke:#0a5f78,color:#ffffff
    classDef green fill:#1fd1a1,stroke:#12997a,color:#06241c
    classDef yellow fill:#ffc455,stroke:#c99020,color:#2b1d00
    classDef salmon fill:#f2735a,stroke:#b9472f,color:#ffffff
    classDef grey fill:#6f8f9c,stroke:#4a6570,color:#ffffff
    linkStyle default stroke:#5fa8b3,stroke-width:2px
```

| Benefit | Why |
| --- | --- |
| **Many sources** | A database, a vector store and the web, in one research pass. |
| **Context isolation** | The research agent can try things and discard what is not useful. Only the high-signal findings return, so the main agent's context stays clean. |
| **Deep research** | It can use several tools at once, and several research agents can work in parallel. |

The lecturer's warning: add the research agent and the extra tools only because they **measurably improve your evals**, not because they are fancy. Start with the simplest approach, run an experiment, then add sub-agents and tools and check the numbers (see [Evaluating agents](evaluating-agents.md)). The course lab gives the UnderCover agent a retrieve-context tool over a vector database.

### How agents talk to agents: it is just a tool call

A common misconception is that agent collaboration is complex. In the main/research example there is no mystery: the main agent is given a **tool whose description (docstring) says what the research agent does**. It calls that tool like any other and knows from the description that it is delegating a task. This is how most SDKs build it in, including the OpenAI Agents SDK.

Other easy ways exist, such as separate Claude Code sessions writing markdown files for each other. To call an agent written by someone else or running elsewhere, use **MCP**: it is about calling tools, and a tool can run an agent behind it.

**A2A** (agent-to-agent protocol, released by Google about a year before this lecture) is a way for heterogeneous agents on different frameworks and clouds (say Azure and AWS) to discover and talk to each other. In the lecturer's opinion it is interesting but not a pressing problem today, because most of us work with our own agents on our own platform. The time may come, but for now just use tools.

## Evaluating retrieval

Apply the same discipline as for the whole agent (see [Evaluating agents](evaluating-agents.md)): score the **search** as well as the final answer.

### Traditional RAG

Start by curating a **test set**: golden questions paired with the chunks that should be retrieved. Then calculate:

| Metric | Question it answers | Example |
| --- | --- | --- |
| **Precision** | Of the chunks retrieved, how many are relevant? | 10 chunks retrieved, 9 relevant: 90% precision. |
| **Recall** | Of the relevant chunks that exist, how many were found? | 20 useful chunks in the database, 8 retrieved: 40% recall. |
| **MRR** (Mean Reciprocal Rank) | How high up the list is the first relevant chunk? | Rank 1 scores 1, rank 2 scores 1/2, rank 4 scores 1/4, averaged over all test questions. (The reciprocal-rank formula is my addition; the lecture only described what it measures.) |

For RAG, **recall usually matters more than precision**, which is unusual (normally precision is the one you care about). The LLM does not mind a few irrelevant chunks, it just ignores them. It minds a lot if the relevant data never arrives.

The course slide, as a picture:

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 380, "nodeSpacing": 25, "rankSpacing": 30}}}%%
flowchart TB
    subgraph TR["Traditional RAG"]
        direction TB
        T1["Test set<br/>questions paired with the right chunks"]
        T2["Precision<br/>how many retrieved chunks are relevant"]
        T3["Recall<br/>how many relevant chunks were found"]
        T4["Mean Reciprocal Rank (MRR)<br/>how high the first relevant chunk ranks"]
    end
    subgraph AG["Agentic RAG"]
        direction TB
        A1["Relevant memories retrieved<br/>whether the relevant facts came back"]
        A2["The agent's searches<br/>what it searched for and how often"]
        A3["Cost and latency<br/>each extra search adds tokens and time"]
        A4["In the lab: found_fact<br/>on claims that need a fact"]
    end
    TR ~~~ AG
    class T1,T2,T3,T4 green
    class A1,A2,A3,A4 yellow
    style TR fill:#0b2c33,stroke:#1c4a55,color:#9fe8d0
    style AG fill:#0b2c33,stroke:#1c4a55,color:#9fe8d0
    classDef blue fill:#0e86a8,stroke:#0a5f78,color:#ffffff
    classDef green fill:#1fd1a1,stroke:#12997a,color:#06241c
    classDef yellow fill:#ffc455,stroke:#c99020,color:#2b1d00
    classDef salmon fill:#f2735a,stroke:#b9472f,color:#ffffff
    classDef grey fill:#6f8f9c,stroke:#4a6570,color:#ffffff
    linkStyle default stroke:#5fa8b3,stroke-width:2px
```

### Agentic RAG

Simpler to state, harder to measure:

- **Relevant memories retrieved:** did the relevant facts come back?
- **The agent's searches:** what it searched for and how often.
- **Cost and latency:** each extra search adds tokens and time. This is the big downside of agentic RAG.
- The course lab uses a `found_fact` metric on claims that need a fact.

Recall is no longer clear-cut because the agent searches many sources (databases, web), rewrites queries and may return a summary. "60% of the relevant information was recalled" has no obvious meaning when the source is unclear.

## RAG, agentic RAG or fine-tuning?

Three ways to give a model knowledge of your business:

| | Traditional RAG | Agentic RAG | Fine-tuning |
| --- | --- | --- | --- |
| What it is | One search with the user's question | The agent searches as often as it needs | Train the model further on your own examples, changing its weights |
| Pros | Simple to build, fast, cheap, easy to evaluate | More powerful retrieval, more accurate, searches several sources | Learns a general skill, cheaper and faster at inference |
| Cons | Searches only once, can miss the right context, hit and miss | Higher cost and latency, unpredictable output and cost, needs monitoring, harder to evaluate | Costly and slow to train, needs continual retraining |

The course slide as a picture (green is a pro, red is a con):

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 380, "nodeSpacing": 25, "rankSpacing": 30}}}%%
flowchart TB
    subgraph T["Traditional RAG: one search with the user's question"]
        direction LR
        TP["Simple to build<br/>Fast and cheap<br/>Easy to evaluate"]
        TC["Searches only once<br/>Can miss the right context"]
    end
    subgraph G["Agentic RAG: the agent searches as often as it needs"]
        direction LR
        GP["More powerful retrieval<br/>More accurate results<br/>Searches several sources"]
        GC["Higher cost<br/>Higher latency"]
    end
    subgraph F["Fine-tuning: train the model on your own examples"]
        direction LR
        FP["Learns a general skill<br/>Cheaper at inference<br/>Faster at inference"]
        FC["Costly and slow to train<br/>Needs continual retraining"]
    end
    T ~~~ G
    G ~~~ F
    TP --> TC
    GP --> GC
    FP --> FC
    class TP,GP,FP green
    class TC,GC,FC salmon
    style T fill:#0b2c33,stroke:#1c4a55,color:#9fe8d0
    style G fill:#0b2c33,stroke:#1c4a55,color:#9fe8d0
    style F fill:#0b2c33,stroke:#1c4a55,color:#9fe8d0
    classDef blue fill:#0e86a8,stroke:#0a5f78,color:#ffffff
    classDef green fill:#1fd1a1,stroke:#12997a,color:#06241c
    classDef yellow fill:#ffc455,stroke:#c99020,color:#2b1d00
    classDef salmon fill:#f2735a,stroke:#b9472f,color:#ffffff
    classDef grey fill:#6f8f9c,stroke:#4a6570,color:#ffffff
    linkStyle default stroke:#5fa8b3,stroke-width:2px
```

Fine-tuning used to be common but is now rare. When an agentic harness learns from prior runs by adapting its memory, that can loosely be called "training".

My own decision sketch of the lecturer's reasoning (my addition):

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 380, "nodeSpacing": 25, "rankSpacing": 30}}}%%
flowchart LR
    Q["Need the model to know<br/>about your business"] --> F{"A set of facts<br/>to look up?"}
    F -->|"yes"| S{"One search enough?"}
    S -->|"yes"| T["Traditional RAG"]
    S -->|"no, several steps or sources"| A["Agentic RAG"]
    F -->|"no, a general skill to learn"| FT["Fine-tuning<br/>(rare today)"]
    class Q blue
    class T green
    class A yellow
    class FT salmon
    classDef blue fill:#0e86a8,stroke:#0a5f78,color:#ffffff
    classDef green fill:#1fd1a1,stroke:#12997a,color:#06241c
    classDef yellow fill:#ffc455,stroke:#c99020,color:#2b1d00
    classDef salmon fill:#f2735a,stroke:#b9472f,color:#ffffff
    classDef grey fill:#6f8f9c,stroke:#4a6570,color:#ffffff
    linkStyle default stroke:#5fa8b3,stroke-width:2px
```

### Why fine-tuning is now rare

- **Training teaches generalisation, not storage.** A model does not learn to reproduce its training pages. It learns patterns for producing plausible next tokens. If you have a thousand facts, fine-tuning is the wrong tool: put them in the prompt, or let an agent dig them out with tools or RAG. Fine-tuning fits when you want it to learn the general themes so it can handle any of those facts and the infinite similar ones, that is, a **skill** it can apply to unseen data.
- **It is expensive.** It takes time and top skills, and you must keep doing it or the model drifts. A new base model may mean redoing it.
- **Frontier models are already so strong** that it is rare to find a skill they lack where you also have enough data to move the needle. With a few examples in context they can imitate the association anyway, so a thousand facts in the context will probably generalise.
- Some post-training still happens (the RLVR topic mentioned earlier), but it is uncommon in applied AI engineering. Inference-time techniques are the norm.

### The twist: self-improving harnesses

An agent harness that does a post-implementation review and rewrites its markdown files, state and memories to keep lessons learned is very common. It sounds like training and is loosely called that, but it is not machine-learning training: the weights do not change. It is an inference-time technique (see [Harness engineering](harness-engineering.md)).

## Vocabulary

| Term | Meaning |
| --- | --- |
| RAG | Retrieval-augmented generation: add retrieved data to the prompt before generating. |
| Semantic search | A fuzzy search that finds data by meaning, not exact words. |
| Embedding model / encoder | A model that turns text into a vector. |
| Vector | A list of numbers (usually over a thousand) that is a point in multi-dimensional space. |
| Embed | Turn text into a vector. |
| Chunk | A piece of a document, stored with its vector. |
| Vector database | A database that holds text chunks with their vectors and finds the nearest ones. |
| Autoregressive LLM | The normal text-generating LLM, one token at a time. |
| Agentic RAG | An agent with a retrieve tool that writes its own queries, searches repeatedly and checks results. |
| Research agent | A sub-agent with search tools that returns a brief to the main agent. |
| MRR | Mean Reciprocal Rank: how high the first relevant chunk ranks, averaged over test questions. |
| Fine-tuning | Training a model further on your own data, changing its weights. |
| A2A | Agent-to-agent protocol for discovery and communication between agents on different platforms. |

## Related

- [Tool calling](tool-calling.md): in agentic RAG, the search becomes a tool the agent chooses to call.
- [When to split into multiple agents](when-to-use-sub-agents.md): context isolation and parallel work, the reasons for a research sub-agent.
- [MCP and skills](mcp-and-skills.md): the course connects its vector store over MCP.
- [Evaluating agents](evaluating-agents.md): precision and recall in general, and how to measure whether retrieval helps.
- [Harness engineering](harness-engineering.md): self-improving harnesses, the inference-time version of "training".
- [Distillation and model variants](distillation.md): another way models get derived from others.
