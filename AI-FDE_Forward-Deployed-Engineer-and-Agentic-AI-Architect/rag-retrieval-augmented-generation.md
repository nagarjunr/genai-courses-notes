# RAG: Retrieval-Augmented Generation

**RAG** (retrieval-augmented generation) means: before you ask the LLM a question, look up relevant information in your own data and paste it into the prompt. The model then answers using that text instead of relying only on what it memorised in training. This note covers traditional RAG, the one-pass kind that was popular after ChatGPT and before agents. Agentic RAG builds on it and gets its own section when that lecture is added.

## The idea in one example

A user asks: "What is the price to fly from New York to London?"

- **Without RAG**, the LLM answers from its training data and pattern matching. It may or may not be right.
- **With RAG**, your software first searches your database for anything relevant. It then sends the LLM a message like: "The user asked this question. Here is some information from the database that might be relevant. Please answer." The LLM replays the price from that text, because that is the most likely continuation.

```mermaid
flowchart LR
    U["User question<br/>price NY to London?"] --> S["Retrieval step<br/>(semantic search)"]
    DB[("Your data")] --> S
    S -->|"relevant chunks (text)"| P["Prompt =<br/>question + chunks"]
    U --> P
    P --> L["LLM<br/>(autoregressive)"]
    L --> A["Answer"]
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

Traditional RAG is **one pass**: embed the question, look up, call the LLM once, return the answer. As the slide puts it, standard RAG searches once, with the user's question, before the model is called. There is no loop and no chance to look again if the first lookup was poor. Agentic RAG removes that limit (covered in the next lecture).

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

## Related

- [Tool calling](tool-calling.md): in agentic RAG, the search becomes a tool the agent chooses to call.
- [MCP and skills](mcp-and-skills.md): the course connects its vector store over MCP.
- [Evaluating agents](evaluating-agents.md): how to measure whether retrieval helps.
