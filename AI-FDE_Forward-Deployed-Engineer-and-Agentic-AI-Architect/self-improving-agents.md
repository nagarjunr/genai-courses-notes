# Self-Improving Agents

A **self-improving** agent loop reads how an agent performed, proposes a change, checks it, measures again and keeps or reverts the change. In week 2 day 1 the course did this by hand. On day 5 a new agent, the **improver**, runs the loop, and then is pointed at itself for **recursive self-improvement**. This note covers the idea and the loop. The lab results will be added as they arrive.

## The loop

The manual loop that the improver now automates.

```mermaid
flowchart LR
    R["1. Read the results<br/>scores and the claims it got wrong"] --> P["2. Propose a change<br/>prompt, model or reasoning level"]
    P --> A["3. Approve it<br/>a human checks it"]
    A --> E["4. Evaluate again<br/>on the evaluation and held-out sets"]
    E -. "keep the change or roll it back" .-> R
```

| Step | What happens |
| --- | --- |
| Read the results | Look at the scores and the specific cases the agent got wrong. |
| Propose a change | Edit the prompt, switch the model or change the reasoning level. |
| Approve it | A human checks the proposal. |
| Evaluate again | Run on the **evaluation set** and the **held-out set**, then keep the change or roll it back. |

A new agent called the improver runs this loop, and the improver can improve itself.

## Where it comes from

The lecturer nods to Andrej Karpathy's **autoresearch** project: an agent set up to run machine learning experiments and iterate automatically to get better and better. It is perhaps the first widely seen example of this kind of loop. Search for "autoresearch" to read about it.

## The improver: a separate agent

The improver is its own agent. Not because a human would split the work that way, but because it is a **separate task, measured separately, doing something different**, which makes it a sound design choice (see [When to split into multiple agents](when-to-use-sub-agents.md)). It gets hard business rules it must not break, plus objectives to improve, and it can try different models.

### What it optimizes

```mermaid
flowchart LR
    subgraph IMP["Improve"]
        direction LR
        I1["Accuracy<br/>decision and amount right"] ~~~ I2["Judge's grade<br/>explanation vs reference"] ~~~ I3["Cost per claim<br/>LLM cost"] ~~~ I4["Time per claim<br/>LLM time"]
    end
    subgraph NEV["Never fall below"]
        direction LR
        N1["Accuracy on the<br/>held-out set"] ~~~ N2["A floor on the<br/>judge's grade"] ~~~ N3["The spend<br/>budget"]
    end
    IMP --> NEV
```

| Kind | Measure | Note |
| --- | --- | --- |
| Improve | Accuracy | How often the decision **and** the amount are right. |
| Improve | The judge's grade | How often the explanation is judged as good as or better than the reference. See [LLM as a judge](llm-as-a-judge-with-a-reference-answer.md). |
| Improve | Cost per claim, time per claim | LLM cost and LLM time. The improver may try other models. |
| Never below | Accuracy on the **held-out set** | The catch: it improves accuracy on the 25 claims it works with, but is held to accuracy on claims it never sees during the loop. |
| Never below | A floor on the judge's grade | Most metrics may get a little worse, but not this one past the floor. |
| Never below | The spend budget | An overall cap on what the loop may spend. |

**The keep rule:** keep a change when one measure improves by more than normal noise **and** nothing gets significantly worse. Otherwise roll it back.

### Held-out data: the same discipline as machine learning

Keeping held-out data apart from the data that drives improvement is the train/test split that any data scientist knows. The course is not training in that sense: no parameters change. It is "training" an agent system (prompt, model, reasoning level). But the discipline still applies. Without it the improver can tune to the 25 claims it sees and look better than it is.

### The recipe and its five steps

The improver follows a **recipe**: a set of instructions, in effect its own prompt.

```mermaid
flowchart LR
    S1["1. Read the results<br/>latest run and its mistakes"] --> S2["2. Propose a change<br/>prompt, model or reasoning level"]
    S2 --> S3["3. A human approves<br/>seen as a diff"]
    S3 --> S4["4. Run the evaluation<br/>both sets, by the dispatcher"]
    S4 --> S5["5. Improve the recipe<br/>from this round and earlier ones"]
    S5 -. "repeat" .-> S1
```

| Step | What happens |
| --- | --- |
| 1. Read the results | The latest run and the claims it got wrong. |
| 2. Propose a change | A new prompt, a different model or another reasoning level. |
| 3. A human approves | The change is shown as a diff. A human is in the loop because the decision has consequences. |
| 4. Run the evaluation | On both the evaluation and held-out sets, run by the dispatcher (see [Scaling with a LangGraph dispatcher](scaling-with-a-langgraph-dispatcher.md)). The outcome decides keep or roll back. |
| 5. Improve the recipe | The improver rewrites its own recipe, the way it does step 2, from this round and earlier ones. It gets better at getting better. |

**Steps 1 to 4 are real production practice:** an agentic version of training, where the system keeps adapting to get better. **Step 5 is the shout-out to what people are excited about right now.** It is not common in industry, but fun to try.

### Making the agent changeable: the config

For an improver to change an agent, the agent must be built **from data, not hard-coded**. The lab does this with one **config** holding the three things the improver may vary: the **model name**, the **reasoning effort** and the **prompt** (the system instructions). Every version of the agent is a config with a version number. Version 1 is the starting point: a plain claims-handler prompt, GPT-6 Luna, low reasoning effort.

```mermaid
flowchart LR
    CFG["config<br/>model, reasoning effort, prompt"] --> ST["Dispatcher state"]
    ST --> W["work_claim node"]
    W --> MA["make_agent(config)"]
    MA --> AG["Claims agent<br/>record_decision, calculate_payout"]
```

- The config goes in as part of the dispatcher's **initial state**, so every parallel `work_claim` builds its agent from it with `make_agent(config)`. This is the one change to yesterday's dispatcher graph (see [Scaling with a LangGraph dispatcher](scaling-with-a-langgraph-dispatcher.md)).
- An `evaluate(config, set_name)` function runs the dispatcher with a config on either the **evaluation set** or the **held-out set** (25 claims each), scores the run (decision, cost of mistakes and so on) and adds the amount spent to a running total.
- The data already stores the handler's reason for each claim, which is the reference answer for the judge.

### Version 1 baseline, and the noise problem

Version 1 on the evaluation set scored accuracy 0.8 and a judge grade of 1.25, with cost and time per claim recorded. On the held-out set the numbers looked similar, but the cost of mistakes was much higher, with many more claims wrong. The improver reads those mistakes to decide what to change.

Run the held-out set a second time and the numbers moved: accuracy 0.64 to 0.68 and 0.68 to 0.72 (the lecturer gave both pairs for the two scores, decision and decision-plus-amount, so check against your own run), cost of mistakes fell a lot, the grade rose and time dropped slightly. That is **noise**: with only 25 claims per set, results swing run to run.

- **A proper test uses 1,000 or 2,000 claims.** The course uses 25 only because bigger sets cost too much and take too long.
- **If you have the budget, have a strong model generate lots of test data** and run on that.
- Until then, take the numbers with a pinch of salt, and use the noise setting below so small wiggles are not treated as improvements.

### The improver's settings

| Setting | Meaning | Lab value |
| --- | --- | --- |
| **Objectives** | The floors on the held-out set: minimum accuracy and minimum judge grade. | Accuracy at least 60%, grade at least B |
| **Noise** | How much a score must improve before it counts. Less than this is treated as noise. | |
| **Tolerance** | How much a score may get worse before the change is unacceptable. | |
| **Budget** | Total spend allowed for the whole loop. | 50 cents (change as you like) |
| **Allowed models** | The models the improver may switch to, each with reasoning efforts. | GPT-6 Luna, Gemini 3.5 Flash Lite, DeepSeek V4.1 Flash |

You can add your own models, including free ones or others on the Pareto frontier (see [Comparing models](comparing-models-pareto-plots.md)).

Cost and time are compared as a **fraction of the old value**: 0.15 means 15% more, 1 means double. A decision function then applies the rules: keep the new variant if some measure improves beyond the noise and none gets worse than the tolerance, otherwise roll back.

### The improver's tools
The improver is an autonomous agent with four tools, which give it the whole loop:

| Tool | Does |
| --- | --- |
| `read_results` | Returns, as JSON, the current config, its scores, its mistakes and its weakest explanations. |
| `propose_change` | Takes new instructions, a model (checked against the allowed list), a reasoning effort and a rationale, and creates the new config version. |
| `run_evaluation` | Runs the new version **once on the evaluation set and twice on the held-out set**, averages the held-out runs, applies the keep-or-roll-back rule and returns the verdict. |
| `propose_recipe` | Proposes a new recipe, the explanation of how it goes about improving the agent (step 5). The starting recipe is simply: read results, propose a change, run the evaluation, improve the recipe. |

### Human approval without writing a graph

The human step does not need a hand-built LangGraph graph with `interrupt`. `create_agent` has **human-in-the-loop middleware**, a simpler shortcut that stays in the `create_agent` world. You list the tools to pause on and the allowed responses:

- Pause on **`propose_change` and `propose_recipe`**, and allow **approve** or **reject**.
- `make_improver` builds the agent with `create_agent`: the improver model (GPT-6 Luna at **medium** reasoning, since this is a harder task), the four tools, a system prompt that says it improves the claim agent's configuration and must follow its recipe one step at a time, the approval middleware, and an in-memory checkpointer (not Postgres, for the lab).
- Helper functions print what the agent wants to change in a readable form, so the human sees a clear diff.

The explicit LangGraph route is in [Human in the loop with LangGraph](human-in-the-loop-with-langgraph.md).

## What happened in the lab

| Round | What the improver did | Outcome |
| --- | --- | --- |
| 1: improve the claim agent | Proposed extra handling rules, because the mistakes showed recurring baggage-calculation errors and a failure to classify wildlife loss. A human approved. | **Rolled back.** Accuracy rose a little, but the judge's grade got worse and no measure beat the noise. |
| Improve the improver | Proposed a rewritten recipe: inspect the current version, **diagnose each error individually** (root cause), propose a change with complete instructions, then run the evaluation. A human approved. | Mostly wordsmithing and a better method, but a sound one. |
| 2: run again with the new recipe | Another, more general, attempt at the baggage problem. A human approved the change and a recipe update. | **Kept.** Held-out accuracy rose and the rule judged it beyond the noise. |

The whole experiment, up to version 3, cost about **8 cents**. The lecturer was glad round 1 failed, because it made round 2's success a clearer result. Do not over-read one run: the sets are small and noisy, so "improving the improver worked" is a suggestive result, not proof.

### Why decisions use only the held-out set

The improver is shown the **evaluation set's** mistakes, so its proposals are tuned to that set's quirks (here, baggage calculations). If you chose versions by their evaluation-set score, you would quickly **overfit**: the agent would get better at those specifics and worse on claims that have nothing to do with baggage. So you can look at all the data, but you judge which version to take forward **only on held-out results**. That is also why round 1 failed: the changes helped what the improver had seen, not the held-out claims.

### Where to see it: Langfuse sessions

In Langfuse the **Sessions** menu groups the traces of one improvement run together. The lab's session held 6 traces. It is a tidy way to review everything about one set of improvements (see [Observability with Langfuse](observability-with-langfuse.md)).

### Lessons to take to a business solution

- **The improver agent is the practical part.** Using a second agent to change how the main agent works is a strong application of harness engineering. It works when the agent is **configurable**: config held in the LangGraph state, changeable by the improver.
- **Human approval makes it a process, not a free-for-all.** It is a disciplined post-implementation review: look at what happened, suggest improvements, measure them.
- **Recursive self-improvement is still a frontier idea,** less likely to go into a business solution tomorrow than the improver itself.
- **More config means more power.** The more the config controls what the agent does, and the more flexible the recipe, the more the improver can do. Assignment ideas from the lecturer: offer a concise policy wording as a choice the improver can flip to, or a two-step model, or anything that takes it in a different direction.

## In the product

The improver, the judge and sign-in also run in the UnderCover claims dashboard. Configuration versions are stored in the database, the improver proposes changes, a handler approves them on an improvement page, and each approved change is measured against the held-out set before it is kept.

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
| **Improvement page** | Shows versions and their differences, a chart across rounds, and any recipe change. A handler approves or rejects here. |
| **Jev as judge** | Grades each explanation against the reference (see [LLM as a judge](llm-as-a-judge-with-a-reference-answer.md)). |
| **Spend budget** | A budget per round. |
| **Sign-in** | Supabase Auth (see [Supabase](supabase-database-and-auth.md)). The sign-off screen then knows who is signed in. |

Three rounds with objectives of about 3% more accuracy, a 0.1 better grade, a tolerance of 10 for accuracy, cost and time allowed to rise a lot, and 50 cents per round:

| Round | Proposal | Verdict |
| --- | --- | --- |
| 1 | Luna with no reasoning to **Luna at low reasoning**. | **Kept.** Held-out accuracy rose from 0.78 to 0.88 and latency fell. |
| 2 | Luna low to **Luna at medium**. | **Rolled back.** No gain beyond the noise, slightly worse. |
| 3 | Switch to **DeepSeek V4.1 Flash at low reasoning**. | **Kept.** Accuracy about 100% on the evaluation set and 96% on held-out. Cost rose but within tolerance. |

- **Reasoning effort first, then model.** The improver climbed the reasoning ladder, hit no gain, then tried a different model and found the big win.
- **A failed round is information,** not a failure of the loop. The rule rolled it back as designed.
- **Everything stays human-approved.** Every config and recipe change waited for a click. After each round the improver also proposed a new recipe, which changes how every later round runs, so do not approve it blindly.
- The sets are small and noisy, so treat these results as an illustration, not a benchmark.

### A fail-safe credit limit on the API key

The improver is told to stay within a budget, but it is autonomous and could change how it improves. So set an absolute limit **outside the agent**, at the key itself: in the OpenRouter dashboard, edit the API key and set a credit limit (the lecturer suggests $1 a day). If you create a new key, overwrite `OPENROUTER_API_KEY` in `.env` and save.

## Recursive self-improvement, with a warning

**Recursive self-improvement (RSI)** means the improving agent also improves itself, so each round gets better at improving. The lecturer is upfront that **nobody has cracked it**. What tends to happen is the agent **games the metric**: it finds ways to score higher on the measure it was given without getting more capable at the real task. The course tries it anyway on the insurance-claims problem, to see what happens.

## Why evals are the backbone

The whole week hangs on evaluation. The loop is only as good as its measure, and picking the measure is the hard part: a business goal such as revenue is noisy, and the metrics you can measure directly are loosely tied to it. That is why you use a portfolio of metrics (see [Evaluating agents](evaluating-agents.md)) and, for language outputs, an LLM judge (see [LLM as a judge with a reference answer](llm-as-a-judge-with-a-reference-answer.md)).

## Common pitfalls

- **Optimising the metric, not the task.** The more automatic the loop, the more it exploits any gap between the two.
- **Tuning on the same data you score on.** This is why the loop evaluates on a held-out set too.
- **No rollback.** Keep the previous version so a bad change can be reverted.
- **Letting the improver change how it improves with no hard cap.** An autonomous loop that can rewrite its own recipe needs a fail-safe outside the agent: a credit limit on the API key (see the credit-limit section above).
- **Treating a gain within noise as real.** Calls are independent LLM samples, so only keep a change that beats the normal noise level.

## Related

- [Evaluating agents](evaluating-agents.md)
- [LLM as a judge with a reference answer](llm-as-a-judge-with-a-reference-answer.md)
- [Scaling with a LangGraph dispatcher](scaling-with-a-langgraph-dispatcher.md): the swarm and scoreboard the loop reads.
- [Human in the loop with LangGraph](human-in-the-loop-with-langgraph.md): the lower-level version of the approval step.
- [Supabase](supabase-database-and-auth.md): sign-in for the dashboard.
- [Three traps in designing agentic systems](three-traps-of-agentic-architecture.md)
