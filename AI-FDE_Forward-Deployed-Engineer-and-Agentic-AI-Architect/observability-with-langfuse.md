# Observability with Langfuse: Traces, Datasets, Experiments and Scores

**Observability** means recording what your agent does so you can understand it, debug it and measure it. The word is sometimes used as an umbrella that includes evaluations. This note covers what an observability platform gives you, the four features to know, the `run_experiment` function, and a point the lecturer thinks is under-discussed: showing the agent's log inside your own product. It follows [Evaluating agents](evaluating-agents.md).

## What Langfuse is

**Langfuse** is a popular open-source platform for **tracing** and evaluating LLM applications. Tracing means recording every interaction between your code, the LLMs and the tools, so you can dig in later. Evaluation is built in too. You write the evaluation logic, and the platform gathers the results in one place. Many platforms also let an LLM judge score results automatically.

Langfuse has nothing to do with LangChain, despite the similar name. Alternatives are very similar, for example **LangSmith** (from LangChain). The course uses Langfuse because it is common in industry. You can also ask a coding agent to rewrite the instrumentation for another platform.

## The four features

```mermaid
flowchart LR
    T["Traces<br/>what happened"] --> S["Scores<br/>how well"]
    D["Datasets<br/>what inputs"] --> E["Experiments<br/>a version of the agent<br/>run over a dataset"]
    E --> T
    E --> S
```

| Feature | What it holds |
| --- | --- |
| **Traces** | A log of every model call and tool call, here one trace per claim. Each includes token usage, cost, time and, most importantly, the actual input and output messages. |
| **Datasets** | The test inputs stored with the correct answers (here the harder claims with the handlers' decisions), so you can see which data produced which results. |
| **Experiments** | Trials: a version of the agent run over a dataset, lined up against other versions so you see the effect of each change. |
| **Scores** | Your evaluations: numbers recorded about how well it did, for each claim and for each run. |

In the course, a new dataset called **Harder** is built. The agent scored full marks on the earlier data once the policy manual was added (25 of 25 on the full set), so a harder set lets it do worse first and then improve again, which shows the effect of changes.

## Running an experiment

`langfuse.run_experiment(...)` records a set of trials and lets you compare them. Four parameters matter:

| Parameter | What you pass | Role |
| --- | --- | --- |
| `data` | A list of dataset items | Each item is one data point, a claim with the handler's answer. |
| `task` | A function | Called once for each item, with that item, and runs the agent on it. Langfuse loops for you. |
| `evaluators` | A list of functions | Each scores **one result**. In the course this is the cost-penalty matrix from [Evaluating agents](evaluating-agents.md). |
| `run_evaluators` | A list of functions | Each scores the **whole experiment**, for example the average penalty or straight-through rate. |

```mermaid
flowchart TD
    I["data: items"] --> L["Langfuse loops over items"]
    L --> TK["task(item): run the agent"]
    TK --> EV["evaluators: score each result"]
    EV --> RE["run_evaluators: score the whole run"]
    RE --> R["Experiment recorded and comparable<br/>with other runs"]
```

The slide's example call has a run name (`Baseline`), `data=items`, `task=baseline_task`, `evaluators=[score_claim]`, `run_evaluators=[score_run]` and `max_concurrency=1`. It then prints `result.format()`. The lecturer built something similar by hand in his Core Track for comparing models, but here it comes built in.

## Show the agent's log in your product

The lecturer calls this a controversial point that vendors rarely make, because most talk about observability comes from the vendors. Sometimes it is **more powerful to surface evaluations and observability directly in the end product** than to rely on the observability platform. This could be for power users, internal admins or an operations team, shown next to the business outcome.

In the course's UnderCover tool, opening a claim lets you expand details of what the agent did. That is an example.

- This is partly **explainability**: showing why the agent did what it did. Explainability is often a first-class business requirement.
- It goes beyond that. The agent's log can belong in the product much like an **audit trail** does. In a sales CRM you can often see what changed and when. The agent's log, including its evaluations, plays the same role.
- The reason is **not** to treat the agent as a human with a human-style log. It is that the agent acts on real business decisions with real impact, and the most effective place to troubleshoot is beside the business information.
- Business users should not have to open Langfuse and dig through traces to understand an outcome.

How much visibility users want is a business decision and a business requirement. It is worth raising the question early.

```mermaid
flowchart LR
    A["Agent decision"] --> P["Your product<br/>claim page with explanation,<br/>decision log and scores"]
    A --> LF["Langfuse<br/>full traces for engineers"]
    P --> U["Handlers, admins and<br/>operations teams"]
    LF --> EN["AI engineers"]
```

## Common pitfalls

- **Expecting business users to read traces.** Raw traces are for engineers. Give business users a view built into the product, if the requirement exists.
- **Skipping the explanation because it "looks technical".** If the agent makes real business decisions, the log is part of the audit trail, not an internal detail.
- **Mixing up the two evaluator kinds.** `evaluators` score one item. `run_evaluators` score the whole run. Metrics like average penalty or straight-through rate belong in `run_evaluators`.
- **Using a test set the agent already aces.** At 25 of 25 you cannot see improvements. Build a harder dataset.
- **Forgetting to save the `.env` after pasting keys.** The environment variables only load from disk. The lecturer says this causes a few angry messages every week.
- **Leaving API keys visible.** The lecturer deleted his demo project after showing the screen. Treat the secret key as private, and delete any key you exposed.

## Vocabulary

| Term | Meaning |
| --- | --- |
| **Observability** | Recording and inspecting what an AI system did, often including evaluation. |
| **Tracing** | Recording each model and tool call with inputs, outputs, tokens, cost and time. |
| **Trace** | The record of one unit of work, here one claim. |
| **Dataset** | Test inputs stored with the correct answers. |
| **Experiment** | A run of one agent version over a dataset. |
| **Score** | A recorded number evaluating a result or a run. |
| **Explainability** | Showing why an agent made a decision, inside the product. |
| **Audit trail** | A log of what changed and when, shown to users. |

## Related

- [Evaluating agents](evaluating-agents.md): the metrics the evaluators compute.
- [Three traps in designing agentic systems](three-traps-of-agentic-architecture.md): why to run experiments before adding agents.
- [When to split into multiple agents](when-to-use-sub-agents.md): evals and observability sit high in the priority list.
- [Best practices](best-practices.md): the observability checklist.
