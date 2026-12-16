# Self-Improvement in the Product

The week 2 day 5 product build brings the improver, the judge and sign-in into the UnderCover claims dashboard. Configuration versions are stored in the database, the improver proposes changes, a handler approves them on a dashboard page, and each approved change is measured against the held-out set before it is kept. This note covers what was added, how it was built, and what three rounds of improvement produced. The lab version is in [Self-improving agents](self-improving-agents.md).

## What was added

```mermaid
flowchart LR
    DASH["Dashboard<br/>sign in, versions and diffs, approve"] <--> BE["Backend<br/>stores versions, runs rounds"]
    BE --> IMP["Improver agent<br/>proposes changes and recipes"]
    BE --> SW["Agent swarm<br/>evaluation and held-out runs"]
    SW --> JEV["Jev judge<br/>grades each explanation"]
    DB[("Database<br/>config and recipe versions")] <--> BE
```

| Piece | What it does |
| --- | --- |
| **Versioned config** | The prompt, rules, model and reasoning effort are stored as versions in the database. So is the **recipe**, the improver's own instructions. |
| **Improvement page** | Shows versions and their differences, a visual chart across rounds, the rounds so far and any recipe change. A handler approves or rejects here. |
| **Improver** | The agent from the lab, now running in the backend. It proposes changes to the config versions. |
| **Jev as judge** | Grades each explanation against the reference (see [LLM as a judge](llm-as-a-judge-with-a-reference-answer.md)). |
| **Spend budget** | A budget per round. |
| **Sign-in** | Supabase Auth (see [Supabase Auth for the dashboard](supabase-auth-for-the-dashboard.md)). |
| **Settings** | Under the avatar menu: approval limit, objectives, noise levels, tolerances, and a light or dark theme. |

A small knock-on change: the sign-off screen no longer has a handler drop-down, because it now knows who is signed in. The sign-off reads "signed off by Dana".

## How it was built

Same method as the earlier product days:

| Step | What |
| --- | --- |
| Spec | `week2day5_product_IMPROVE.md` from the labs folder, copied to `docs/IMPROVE.md`. It is written as a business requirement, with the experiment's steps and notes. |
| Plan | "Write a plan based on IMPROVE.md". It took about 20 minutes and produced **seven phases** (the lecturer had guessed five or six): the judge, the improver, the improvement page, then the dashboard, live runs and docs. It was the longest plan so far. |
| Implement | Compact the context, then "implement the plan". About 2 hours, a little less than last time. Half an hour of UI feedback followed. |
| Git tags | `week2day5-start` and `week2day5-end`. |

## Running the swarm in the new dashboard

The lecturer started with the claim agent on GPT-6 Luna with reasoning effort **none**, for speed. A dispatch of 25 agents finished with **21 decided and 4 awaiting sign-off**. After he signed off two of them the count was 23 decided and 2 awaiting. Each claim page also shows the full conversation, the same observability that is in Langfuse.

## Three rounds of improvement

First he set the improvement settings: target about **3% more accuracy** and **0.1 on the grade**, **tolerance** of 10 for accuracy, and cost and time allowed to rise a lot (time up to 5 times), with **50 cents per round**.

| Round | Proposal | Verdict |
| --- | --- | --- |
| 1 | Luna with no reasoning to **Luna at low reasoning**. | **Kept.** Held-out accuracy rose from 0.78 to 0.88 and latency fell. Held-out mistake cost rose but stayed within tolerance. |
| 2 | Luna low to **Luna at medium**. | **Rolled back.** No gain beyond the noise, slightly worse. |
| 3 | Switch to **DeepSeek V4.1 Flash at low reasoning**. | **Kept.** Accuracy about 100% on the evaluation set and 96% on held-out. Cost rose but within tolerance. |

After each round the improver also proposed a **new recipe**, which the lecturer approved. The first was a more detailed recipe: inspect the configuration, check whether all combinations were tried, group evaluation errors. Each round used one evaluation run and two held-out runs, with a verdict on whether the change beat the noise.

Things worth noticing:

- **Reasoning effort first, then model.** The improver climbed the reasoning ladder, hit no gain, then tried a different model and found the big win.
- **A failed round is information,** not a failure of the loop. The rule rolled back round 2 as designed.
- **Everything stays human-approved.** Every config change and every recipe change waited for a click.
- As in the lab, the sets are small and noisy, so treat these results as an illustration, not a benchmark.

## Where this leaves the course

This ends week 2 at 67% of the program. The lecturer's tally for AI Architect: observability, evals, design, MCP, agentic RAG, memory, durable state, human in the loop, teams, swarms, fleets and self-improvement. Week 3, "AI FDE", is next.

## Ideas to take further

- Run more rounds or change the tolerances and see if it does better, including improving the recipe.
- Apply the whole harness (claims agent, swarm, judge, improver) to another business area with a policy-based judgment call.

## Common pitfalls

- **Judging a version on the set the improver studied.** Use held-out results only.
- **Reading one round as a trend.** Check across rounds.
- **Approving a recipe change blindly.** It changes how every later round runs.
- **No budget per round or on the key.** Keep both (see [Supabase Auth for the dashboard](supabase-auth-for-the-dashboard.md)).

## Related

- [Self-improving agents](self-improving-agents.md)
- [Swarm dispatch and scoreboard in the product](swarm-dispatch-and-scoreboard-in-the-product.md)
- [Making the product durable: sign-off in the dashboard](durable-approvals-in-the-product.md)
- [LLM as a judge with a reference answer](llm-as-a-judge-with-a-reference-answer.md)
