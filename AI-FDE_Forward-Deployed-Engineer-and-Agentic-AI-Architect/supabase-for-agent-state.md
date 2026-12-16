# Supabase: Hosted Postgres for Records and Agent State

**Supabase** is a managed Postgres database service with a free starter plan. The course uses it as the production-grade store for UnderCover's records and for the LangGraph agent's state (the checkpoints in [LangGraph state management](langgraph-checkpoints-and-threads.md)). This note covers what it is, the points worth knowing before you use it, and the plan for the Day 3 lab. The click-by-click setup is left out.

## What it gives you

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 380, "nodeSpacing": 25, "rankSpacing": 30}}}%%
flowchart LR
    G["LangGraph agent<br/>(Postgres checkpointer)"] -->|"session pooler,<br/>IPv4, DATABASE_URL"| S[("Supabase<br/>hosted Postgres")]
    CC["Claude Code"] -->|"Supabase MCP server<br/>read-only, one project"| S
    S --- R["UnderCover records<br/>and agent state"]
    classDef a fill:#dcfce7,stroke:#22c55e,color:#14532d
    classDef b fill:#dbeafe,stroke:#3b82f6,color:#1e3a5f
    classDef d fill:#fef3c7,stroke:#f59e0b,color:#78350f
    classDef g fill:#f1f5f9,stroke:#64748b,color:#1e293b
    class G a
    class CC b
    class S d
    class R g
```

| Point | Detail |
| --- | --- |
| **A Postgres database in the cloud** | A free project needs no card. It **pauses after a week without use**, so a project you leave alone must be woken up. |
| **Connect through the session pooler** | The "session pooler" connection string works with LangGraph over IPv4 and allows 15 connections at once. |
| **Claude Code can look inside** | The Supabase MCP server, set up **read-only** and **limited to one project**, lets Claude Code inspect the database while it builds the next phase of the product (a nod back to [MCP architecture](mcp-architecture.md)). |
| **More than a database** | Sign-in (authentication), file storage and realtime updates are there when you need them, which is a big reason it is popular. |

The free plan allows **two free projects** across all your organizations. Beyond that it is a paid plan, and the smallest "micro" instance is all this course needs.

## Setup tips that avoid problems

- **Make the database password letters and numbers only.** Even though it asks for a strong password, make it long but without symbols such as underscores or exclamation marks. Symbols break the connection string later, because the password is pasted into a URL. Keep the password somewhere safe: you need it again.
- **Pick the session pooler** under the direct connection options. It gives a URL with a placeholder (`[YOUR-PASSWORD]`). Replace the placeholder **including the square brackets** with your real password.
- **Put the URL in `.env` as `DATABASE_URL`, then save the file.** It is a secret like an API key, so keep it out of notebooks and git. Forgetting to save `.env` is the usual reason the connection fails. Some systems need quote marks around the value.
- **Choose a region** near you.
- **Give Claude Code its own scoped access:** register the MCP server for one project, read-only, and sign in to it later.

## Plan for the Day 3 lab

1. **Supabase:** create a project and connect from the notebook.
2. **From `create_agent` to a graph:** draw the agent we know to prove `create_agent` is a LangGraph graph, then build the same shape by hand.
3. **Pause for approval:** a claim over $1,000 waits until you approve it (see [Human in the loop](human-in-the-loop-with-langgraph.md)).
4. **Crash and carry on:** restart the kernel and resume the claim from Supabase. It would still work a week later.

## Common pitfalls

- **Symbols in the password.** They break the URL. Use letters and numbers only.
- **Leaving the `[YOUR-PASSWORD]` brackets in the URL.**
- **Not saving `.env`** after pasting `DATABASE_URL`.
- **Forgetting a free project pauses after a week.** Resume it, or resumed runs will fail to connect.
- **Using the direct connection instead of the session pooler.** The course uses the pooler because it works over IPv4.
- **Giving a coding agent write access to the database.** Keep the MCP server read-only and scoped to one project.

## Vocabulary

| Term | Meaning |
| --- | --- |
| Supabase | A hosted Postgres service with extras such as authentication. |
| Postgres | A widely used SQL database. |
| Session pooler | A connection route that shares a limited set of connections. Here it allows 15 at once. |
| `DATABASE_URL` | The connection string, kept in `.env`. |
| Supabase MCP server | Lets Claude Code inspect the Supabase project. |

## Related

- [LangGraph state management: reducers, checkpoints and threads](langgraph-checkpoints-and-threads.md): what gets stored in Postgres.
- [Human in the loop with LangGraph](human-in-the-loop-with-langgraph.md): the approval step of the lab.
- [MCP architecture](mcp-architecture.md): the MCP server Claude Code uses here.
- [Observability with Langfuse](observability-with-langfuse.md): key and `.env` safety.
