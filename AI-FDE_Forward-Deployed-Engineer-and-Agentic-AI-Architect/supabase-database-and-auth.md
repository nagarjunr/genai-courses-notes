# Supabase: Postgres, Agent State and Sign-in

**Supabase** is a managed Postgres database service with a free starter plan. The course uses it for three things: the production-grade store for UnderCover's records, the store for the LangGraph agent's state (the checkpoints in [LangGraph state management](langgraph-checkpoints-and-threads.md)), and sign-in (authentication) for the claims dashboard. The click-by-click setup is left out.

## What it gives you

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 380, "nodeSpacing": 25, "rankSpacing": 30}}}%%
flowchart LR
    G["LangGraph agent<br/>(Postgres checkpointer)"] -->|"session pooler,<br/>IPv4, DATABASE_URL"| S[("Supabase<br/>hosted Postgres")]
    CC["Claude Code"] -->|"Supabase MCP server<br/>read-only, one project"| S
    H["Handler (browser)"] -->|"email + password"| A["Supabase Auth"]
    S --- R["Records and<br/>agent state"]
    classDef a fill:#dcfce7,stroke:#22c55e,color:#14532d
    classDef b fill:#dbeafe,stroke:#3b82f6,color:#1e3a5f
    classDef d fill:#fef3c7,stroke:#f59e0b,color:#78350f
    classDef g fill:#f1f5f9,stroke:#64748b,color:#1e293b
    class G a
    class CC,H b
    class S,A d
    class R g
```

| Point | Detail |
| --- | --- |
| **A Postgres database in the cloud** | A free project needs no card. It **pauses after a week without use**, so a project you leave alone must be woken up. |
| **Connect through the session pooler** | The "session pooler" connection string works with LangGraph over IPv4 and allows 15 connections at once. |
| **Claude Code can look inside** | The Supabase MCP server, set up **read-only** and **limited to one project**, lets Claude Code inspect the database while it builds (see [MCP architecture](mcp-architecture.md)). |
| **More than a database** | Sign-in, file storage and realtime updates are there when you need them. |

The free plan allows **two free projects** across all your organizations. Beyond that it is a paid plan, and the smallest "micro" instance is all this course needs.

## Setup tips that avoid problems

- **Make the database password letters and numbers only.** Long, but without symbols such as underscores or exclamation marks. Symbols break the connection string, because the password is pasted into a URL. Keep the password somewhere safe: you need it again.
- **Pick the session pooler** under the direct connection options. It gives a URL with a placeholder (`[YOUR-PASSWORD]`). Replace the placeholder **including the square brackets** with your real password.
- **Put the URL in `.env` as `DATABASE_URL`, then save the file.** It is a secret like an API key, so keep it out of notebooks and git. Forgetting to save `.env` is the usual reason the connection fails.
- **Choose a region** near you.
- **Give Claude Code its own scoped access:** register the MCP server for one project, read-only.

## Sign-in for the dashboard

Handlers must sign in before they sign off a claim or start a dispatch. It has nothing to do with AI, but the product needs it before it goes on the internet. Supabase already holds the database, so it handles sign-in too.

```mermaid
flowchart LR
    H["Handler"] -->|"email + password"| SB["Supabase Auth"]
    SB -->|"signed-in session"| D["Dashboard in the browser"]
    D -->|"sign off, start dispatch"| B["Backend"]
    B -->|"checks the sign-in with<br/>Supabase's public key"| SB
```

| Where | Setting | Why |
| --- | --- | --- |
| Supabase | **Handlers added by hand**, one shared password (or different ones). | A fixed set of users is enough. |
| Supabase | **Email auto-confirmed**, so nothing is sent. | The addresses are fake. |
| Supabase | **Sign-ups turned off.** | Only the fixed handlers can sign in. |
| `.env` | **Supabase URL and publishable key.** | Public, and sent to the browser. They only tell the frontend which system to sign in to. |
| `.env` | **Handler password.** | So Claude Code can test sign-in with browser checks. |
| `.env` | **No Supabase secret.** | The backend verifies sign-ins with Supabase's public key. |

The publishable key is safe to expose. A secret key is not, and this design needs none.

Email and password is the simplest option. Supabase also supports social sign-on such as Google and passwordless passkeys. Clerk is a comparable alternative, but since the product already uses Supabase, it makes sense to use it for auth too.

## Common pitfalls

- **Symbols in the database password.** They break the URL.
- **Leaving the `[YOUR-PASSWORD]` brackets in the URL.**
- **Not saving `.env`** after pasting `DATABASE_URL`.
- **Forgetting a free project pauses after a week.** Resume it, or resumed runs will fail to connect.
- **Using the direct connection instead of the session pooler.** The pooler works over IPv4.
- **Giving a coding agent write access to the database.** Keep the MCP server read-only and scoped to one project.
- **Leaving sign-ups on.** Anyone could create an account.
- **Putting a secret in the frontend.** Only the URL and publishable key go to the browser.
- **Real passwords in notes or the repo.** Keep them in `.env`. (my addition)

## Vocabulary

| Term | Meaning |
| --- | --- |
| Supabase | A hosted Postgres service with extras such as authentication. |
| Postgres | A widely used SQL database. |
| Session pooler | A connection route that shares a limited set of connections. Here it allows 15 at once. |
| `DATABASE_URL` | The connection string, kept in `.env`. |
| Publishable key | A public key that identifies the project to the browser. |
| Supabase MCP server | Lets Claude Code inspect the Supabase project. |

## Related

- [LangGraph state management](langgraph-checkpoints-and-threads.md): what gets stored in Postgres.
- [Human in the loop with LangGraph](human-in-the-loop-with-langgraph.md)
- [Human in the loop with LangGraph](human-in-the-loop-with-langgraph.md): the dashboard sign-off in the product.
- [MCP architecture](mcp-architecture.md)
- [Observability with Langfuse](observability-with-langfuse.md): key and `.env` safety.
