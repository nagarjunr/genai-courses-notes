# Making the Product Durable: Sign-off in the Dashboard

After the LangGraph experiments, the course upgrades the UnderCover product so claims over $1,000 wait for a handler to sign off in the dashboard, then the agent carries on and pays. This note records the design, how the build was run with Claude Code, what the result showed, and the lessons. It follows [Building your own harness, and reviewing it](building-your-own-harness.md), the earlier product build, and uses [Human in the loop with LangGraph](human-in-the-loop-with-langgraph.md), [LangGraph checkpoints](langgraph-checkpoints-and-threads.md) and [Supabase](supabase-for-agent-state.md). The build commands are left out.

## The design

When a handler signs off in the dashboard, the backend records it and tells the agent to carry on. The agent resumes the claim from its interrupt and pays through the backend.

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 380, "nodeSpacing": 25, "rankSpacing": 30}}}%%
flowchart LR
    D["Dashboard<br/>a handler signs off"] -->|"sign-off"| B["Backend<br/>records it and calls the agent"]
    B -->|"resume"| A["Agent<br/>resumes the claim and pays"]
    A -->|"pay"| B
    B -.-> S[("Supabase<br/>records and checkpoints")]
    A -.-> S
    classDef d fill:#dcfce7,stroke:#22c55e,color:#14532d
    classDef b fill:#fef3c7,stroke:#f59e0b,color:#78350f
    classDef a fill:#fee2e2,stroke:#ef4444,color:#7f1d1d
    classDef s fill:#f1f5f9,stroke:#64748b,color:#1e293b
    class D d
    class B b
    class A a
    class S s
```

Both the backend and the agent write to Supabase: the backend its records, the agent its LangGraph checkpoints. The build also adds a **payout tool** (the agent can ask the backend to pay) and **Langfuse tracing**. The backend **refuses** a payment that is not allowed, so the safety rule lives in code, not in the prompt (see [Three traps in designing agentic systems](three-traps-of-agentic-architecture.md)).

## How the build was run

The lecturer ran the same process as the earlier build, with Claude Code under his guidance (he is "the boss", see [Working with coding agents](coding-agents-be-the-boss.md)).

1. **A business-style brief.** A markdown file of requirements (`DURABLE.md`, copied into the project's `docs` folder), written as if from the business, semi-technical, with a few technical hints. It asks for a durable workflow, sign-off above the $1,000 limit, Supabase and the durable workflow. It also says to follow the lab just done, which is a shortcut for consistency with the course and not realistic for a real client.
2. **Give the coding agent read-only database access** through the Supabase MCP server (see below).
3. **Ask for a plan first.** About 20 minutes. A second Claude Code instance reviewed the plan. The plan had six phases, each with success criteria. The lecture names five of them: Phase 2 the records in Supabase, Phase 3 the claim agent as a graph that saves its progress, Phase 4 a sign-off picks the claim back up, Phase 5 work survives a restart, and Phase 6 a trial on all five claims. (Phase 1 was not named.) The plan also listed what is **out of scope**: real payments, messages to clients, and running it in the cloud.
4. **Implement phase by phase.** It took about 2 hours 46 minutes, with checks at each phase and code reviews built into the process, following the improved process from the earlier lesson.
5. **Review the result.** A human read the code (short, sharp functions, sensible abstractions, neither over- nor under-engineered), and a separate Claude Code instance reviewed code quality too. Both rated it well. While testing, Claude Code killed its own Python processes to prove the agent could recover from a crash.

### Authenticating the MCP server (what it demonstrates)

The Supabase MCP server is a **remote Streamable HTTP server with sign-in**, exactly as described in [MCP architecture](mcp-architecture.md). Claude Code reports that it needs authentication, a browser window opens, you sign in to Supabase and authorise Claude Code. **The credentials go between you and Supabase, never to Claude Code**, which only receives an authenticated connection. The access is **read-only**. So the same MCP ideas apply to a coding agent as to an agent you write.

## What the run showed

Five claims were put in the queue.

| Outcome | Count | Detail |
| --- | --- | --- |
| Decided by the agent | 3 | one approved and paid ($420), one referred, one declined |
| Waiting for sign-off | 2 | payouts of $2,240 and $1,150, both over the $1,000 limit |

A handler chose their own name in the dashboard and pressed sign-off for each waiting claim. The status changed to decided almost immediately. In the end:

- **Three payments** were made: $420, $2,240 and $1,150, one each for the three approved claims. The declined and referred claims paid nothing. The `payments` table in Supabase shows exactly three rows.
- The traces in the product show an **interrupt**, then the resume command with the decision, then the payout approved. That is human in the loop in action.
- The lecturer expected the run to be somewhat slower than before, because everything is now checkpointed to Postgres.

### What changed under the hood

- Supabase now holds everything, not files or SQLite: settings (the $1,000 approval limit lives in the database), the to-do list, claims, decisions, documents (claims manual and policy wording) and the LangGraph checkpoints in their own schema.
- The product surfaces the agent's log for each claim: the decision, the rationale, the policy sections read and every message (see [Observability with Langfuse](observability-with-langfuse.md)). Langfuse also keeps the fuller trace tree of each claim's steps: work claim, wait for sign-off, then pay.

## Lessons

- **Surface the agent's work in the product,** not only in Langfuse. Handlers and operations staff can dig in without engineers.
- **Prove durability by killing the process.** The lecturer's stretch assignment: kill the agent mid-run, bring it back, and check it recovers.
- **Check the system of record.** The way to confirm no double payment is to count rows in the payments table.
- **Keep scope explicit.** The plan stated what was out of scope (real payments, client messages, cloud hosting).
- **Review plan and code with a second instance,** and read the code yourself.
- **Use `git checkout` shortcuts** (`week2day3-start`, `week2day3-end`) to skip the expensive build. `git stash` local changes first.

## Common pitfalls

- **Skipping the review because it works.** See the earlier product build.
- **Putting the payment rule only in the prompt.** The backend must refuse unauthorised payments.
- **Giving the coding agent write access to the database.** Keep it read-only.
- **Forgetting to authenticate MCP after adding it,** or not restarting Claude Code after adding the server.
- **Treating a long build as free.** This one took nearly three hours and real usage credits (my addition).

## Related

- [Building your own harness, and reviewing it](building-your-own-harness.md): the previous product build and its lessons.
- [Human in the loop with LangGraph](human-in-the-loop-with-langgraph.md): the interrupt and resume pattern used here.
- [LangGraph state management: reducers, checkpoints and threads](langgraph-checkpoints-and-threads.md): the checkpoints and the never-pay-twice defences.
- [Supabase for agent state](supabase-for-agent-state.md)
- [MCP architecture](mcp-architecture.md): remote servers and sign-in.
- [The ADLC and the project brief](adlc-and-the-project-brief.md)
