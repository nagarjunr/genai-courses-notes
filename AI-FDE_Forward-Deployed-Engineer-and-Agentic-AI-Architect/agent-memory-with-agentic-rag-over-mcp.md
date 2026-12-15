# Agent Memory: Long-Term Memory with Agentic RAG over MCP

This note covers the two kinds of agent memory and how to give an agent **long-term memory** with the pieces from the same day: [agentic RAG](rag-retrieval-augmented-generation.md) and an [MCP server](mcp-architecture.md). It also records what the course lab found when the UnderCover claims agent got a memory. The lab steps are left out, only the design and results are here.

## Two kinds of memory

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 380, "nodeSpacing": 25, "rankSpacing": 30}}}%%
flowchart TB
    M["Agent memory"] --> S["Short-term memory<br/>the conversation history, sent to the model on every turn"]
    M --> L["Long-term memory<br/>saved across sessions in a store the agent searches with a tool"]
    L --> T["Techniques: RAG for semantic search, Markdown files, SQL, or custom tools"]
    classDef blue fill:#dbeafe,stroke:#3b82f6,color:#1e3a5f
    classDef green fill:#dcfce7,stroke:#22c55e,color:#14532d
    classDef yellow fill:#fef3c7,stroke:#f59e0b,color:#78350f
    class S blue
    class L green
    class T yellow
```

| | Short-term | Long-term |
| --- | --- | --- |
| What | The conversation history passed into the agent | Context that persists between different conversations |
| How | Part of the messages (see [The agent loop](agent-loop.md)) | The agent gets **tools** to look through its memories |

Typical ways to build the long-term store:

- Markdown files the agent can read.
- A SQL database it can query by writing statements.
- Custom tools with particular business queries.
- **RAG-style semantic search**: pass in a string and get back similar memories using vector embeddings. This is very common, and it is simply agentic RAG where the "documents" are memories.

### Four kinds of long-term memory (AWS AgentCore)

AWS Bedrock AgentCore (covered in Week 3) has a built-out memory system and suggests four kinds:

| Kind | What it holds |
| --- | --- |
| **Semantic** | Facts drawn from conversations |
| **Preference** | What each user prefers |
| **Summary** | A running summary of each session, so nothing is forgotten over time |
| **Episodic** | Past tasks and their outcomes |

The lecturer's advice: **start simple, with one type of long-term memory**, and add categories only if they help your business problem. Several stores risk duplicated information, and the agent may search the wrong one (treating something as episodic when it is really a preference or a fact).

## The lab design: memory over MCP

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 380, "nodeSpacing": 25, "rankSpacing": 30}}}%%
flowchart LR
    A["Claims agent<br/>(LangChain create_agent)"] <-->|"memory tools"| C["MCP client<br/>(MultiServerMCPClient)"]
    C <-->|"stdio"| S["Qdrant MCP server<br/>started with uvx"]
    S <--> D[("Local Qdrant database<br/>collection: memory")]
    classDef blue fill:#dbeafe,stroke:#3b82f6,color:#1e3a5f
    classDef green fill:#dcfce7,stroke:#22c55e,color:#14532d
    classDef yellow fill:#fef3c7,stroke:#f59e0b,color:#78350f
    classDef grey fill:#f1f5f9,stroke:#64748b,color:#1e293b
    class A green
    class C blue
    class S yellow
    class D grey
```

- **Server:** the official `mcp-server-qdrant`, run with `uvx` over stdio. Qdrant is an open-source vector database. The server stores text with a vector and finds similar items from a text query, turning the text into a vector itself.
- **Config:** the parameters give the stdio transport, the `uvx` command with the server name, and environment variables for the collection name (`memory`) and the local database folder.
- **Client:** LangChain's `MultiServerMCPClient` is created from those parameters. Its two operations are list tools and call tool.
- **Tools discovered:** just two. `qdrant-store` keeps a memory when told to remember something. `qdrant-find` looks up memories by content. Nobody installed a database or described a tool: it all came from the parameters. (The first run took about 22 seconds because it installed the server.)
- **Memory prompt:** "You have a long-term memory. When you are told a fact, store it word for word. When asked a question, search your memory and answer what you find. If your memory has nothing on it, say you don't know."
- **Semantic search in action:** a query like "a gadget for watching films on a wall" shares almost no words with the stored fact, yet returns the pocket projector (the Halden Arc), which a string search would miss.
- You can also call an MCP tool directly from code, without an agent.

Before memories were stored, the agent searched the empty database and honestly answered "I don't know". After storing 33 facts about events, products and places (the kind of knowledge built up from handler conversations), it answered correctly from memory.

## Does memory help? The experiment

Setup: the "even harder claims" dataset of 25 claims, many needing outside knowledge (a product's type, when a storm was named). Both agents had the payout tool. The second also got a memory-search tool over the 33 memories. Each ran once (`N_TIMES` = 1) with the cheap Luna model at low reasoning effort, scored in Langfuse as in [Observability with Langfuse](observability-with-langfuse.md).

| Metric | Payout agent, no memory | With long-term memory |
| --- | --- | --- |
| Decision accuracy | 60% | 100% |
| Accuracy (decision and amount) | 56% | 100% |
| Precision | 86% | 100% |
| Recall | 71% | 100% |
| Cohen's kappa | 0.3 | 1.0 |
| Cost of mistakes | not zero (the lecturer did not give the figure; it wrongly approved some claims for the first time) | $0 |
| Straight-through rate | not stated | 92% (the best possible: some claims should be referred) |
| `found_fact` | not applicable | perfect |
| LLM cost per run | about 1 cent | about 1.4 cents |
| Latency | lower | higher (seen in Langfuse) |

Without memory 11 of the 25 items were wrong. With memory the confusion matrix was perfect along the diagonal, the amounts were right too, and there was not even a needless referral.

**How to read it**

- The harder data was made on purpose so the agent needs the memory. The no-memory result is the baseline, not a failure.
- Cost went up about 50% (extra tool calls) and latency rose, but the mistake cost fell to zero. That is the trade-off to weigh.
- `found_fact` is the extra metric added for this lab. For a claim that needs a fact from the knowledge base, it records whether the searches found it. See retrieval evals in [RAG and agentic RAG](rag-retrieval-augmented-generation.md).
- The lecturer warns you may not get as perfect a result. It is one run on 25 claims, so treat it as illustrative (my addition).
- Commercially: persistent memory that lasts between conversations is how you give your agent business knowledge.

## Design lessons

- **Evaluate with a read-only memory.** The experiment agent used a second MCP client exposing only `qdrant-find`, not `qdrant-store`. If it could write memories while processing claims, rerunning the same data would let it "cheat" with answers it had already stored.
- **One MCP server, filtered tools.** Giving the claims agent only the tools it needs (here, search) is a way to restrict what it can do.
- **Keep the old agent as the baseline.** The best agent from the previous day became experiment one. Change one thing, memory, and compare on the same data.
- **Do not use MCP for your own tools.** The same agent keeps `record_decision` and `calculate_payout` as plain `@tool` functions. MCP is for the memory server written by someone else.

## Common pitfalls

- **Many memory stores.** Duplicates and a confused agent, so start with one.
- **Letting the agent write during evaluation.** It leaks answers between runs. Use a read-only client for scoring.
- **Expecting memory to be free.** Each lookup adds tool calls, cost and latency.
- **Seeding a stale or wrong memory.** The agent will repeat it word for word, so store only facts you trust (my addition).
- **Doubting an empty search.** An agent with an empty store should say "I don't know". Check that it does, rather than guessing (as the first test in the lab showed).

## Vocabulary

| Term | Meaning |
| --- | --- |
| Short-term memory | The conversation history sent to the model each turn. |
| Long-term memory | Information stored across sessions and found with a tool. |
| Semantic memory | Facts drawn from conversations. |
| Preference memory | What each user prefers. |
| Summary memory | A running summary of each session. |
| Episodic memory | Past tasks and their outcomes. |
| Qdrant | An open-source vector database, with an official MCP server. |
| `qdrant-store` / `qdrant-find` | The two tools that server exposes: save a memory, search memories. |
| `found_fact` | A metric: did the agent's searches find the fact a claim needed. |

## Related

- [RAG and agentic RAG](rag-retrieval-augmented-generation.md): the retrieval pattern behind this memory.
- [MCP architecture](mcp-architecture.md): host, client, server and the stdio parameters used here.
- [Observability with Langfuse](observability-with-langfuse.md): the experiment setup and the earlier payout-tool result.
- [Evaluating agents](evaluating-agents.md): accuracy, precision, recall, kappa and the cost of mistakes.
- [Harness engineering](harness-engineering.md): agents that update their own memory files.
