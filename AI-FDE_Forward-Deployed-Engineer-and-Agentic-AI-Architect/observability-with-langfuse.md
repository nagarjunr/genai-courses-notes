# Observability with Langfuse: Traces, Datasets, Experiments and Scores

**Observability** means recording what your agent does so you can understand it, debug it and measure it. The word is sometimes used as an umbrella that includes evaluations. This note covers what an observability platform gives you, the four features to know, the `run_experiment` function, and a point the lecturer thinks is under-discussed: showing the agent's log inside your own product. It follows [Evaluating agents](evaluating-agents.md).

## What Langfuse is

**Langfuse** is a popular open-source platform for **tracing** and evaluating LLM applications. Tracing means recording every interaction between your code, the LLMs and the tools, so you can dig in later. Evaluation is built in too. You write the evaluation logic, and the platform gathers the results in one place. Many platforms also let an LLM judge score results automatically.

Langfuse has nothing to do with LangChain, despite the similar name. Alternatives are very similar, for example **LangSmith** (from LangChain). The course uses Langfuse because it is common in industry. You can also ask a coding agent to rewrite the instrumentation for another platform.

## The four features

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 380, "nodeSpacing": 25, "rankSpacing": 30}}}%%
flowchart LR
    T["Traces<br/>what happened"] --> S["Scores<br/>how well"]
    D["Datasets<br/>what inputs"] --> E["Experiments<br/>a version of the agent<br/>run over a dataset"]
    E --> T
    E --> S
    class T blue
    class D green
    class E yellow
    class S salmon
    classDef blue fill:#dbeafe,stroke:#3b82f6,color:#1e3a5f
    classDef green fill:#dcfce7,stroke:#22c55e,color:#14532d
    classDef yellow fill:#fef3c7,stroke:#f59e0b,color:#78350f
    classDef salmon fill:#fee2e2,stroke:#ef4444,color:#7f1d1d
    linkStyle default stroke:#64748b,stroke-width:1.5px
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
%%{init: {"flowchart": {"wrappingWidth": 380, "nodeSpacing": 25, "rankSpacing": 30}}}%%
flowchart LR
    I["data<br/>the items"] --> L["Langfuse<br/>loops over items"]
    L --> TK["task(item)<br/>run the agent"]
    TK --> EV["evaluators<br/>score each result"]
    EV --> RE["run_evaluators<br/>score the whole run"]
    RE --> R["Experiment recorded,<br/>comparable with other runs"]
    class I blue
    class L,TK green
    class EV,RE yellow
    class R salmon
    classDef blue fill:#dbeafe,stroke:#3b82f6,color:#1e3a5f
    classDef green fill:#dcfce7,stroke:#22c55e,color:#14532d
    classDef yellow fill:#fef3c7,stroke:#f59e0b,color:#78350f
    classDef salmon fill:#fee2e2,stroke:#ef4444,color:#7f1d1d
    linkStyle default stroke:#64748b,stroke-width:1.5px
```

The slide's example call has a run name (`Baseline`), `data=items`, `task=baseline_task`, `evaluators=[score_claim]`, `run_evaluators=[score_run]` and `max_concurrency=1`. It then prints `result.format()`. The lecturer built something similar by hand in his Core Track for comparing models, but here it comes built in.

## Worked example: does a payout tool help?

The course lab uses this loop to settle a design question with data instead of opinion. The harder dataset has 25 claims: 14 approve, 6 refer and 5 decline. They include deductibles, receipts, and amounts already paid by another insurer, so the payout figure is hard to get right.

- **Baseline:** one agent does everything, including the payout arithmetic, in its own reasoning. The policy record is placed directly in the prompt (not behind a tool), so it is easy to read in the trace.
- **Hypothesis:** payout arithmetic is business logic and belongs in code (see [When to split into multiple agents](when-to-use-sub-agents.md)).
- **Change:** one extra tool, `calculate_payout`, backed by plain Python business rules. The prompt gains one line telling the agent to use it. Everything else stays the same.
- **Run:** the same experiment for both versions, three repeats of 25 claims each, because there is noise between runs.

Results as the lecturer reported them:

| Metric | Baseline | With payout tool |
| --- | --- | --- |
| Decision accuracy | 84% | 96% |
| Accuracy (decision and amount) | 52% | 89% |
| Precision on approvals | 1.0 | 1.0 |
| Recall on approvals | lower | higher |
| Cohen's kappa | lower | higher |
| Cost of mistakes (penalty) | $5,300 | $640 |
| Straight-through rate | 65% | 73% |
| LLM cost per run | about 0.6 cent | about 1 cent |
| Cases with the decision or amount wrong | 36 | 8 |

How to read it:

- **Precision stayed at 1.0 in both.** The agent never approved a claim that should not have been approved. The errors were missed approvals, which is why recall is what moved.
- **The baseline's problem was the numbers.** Many of its errors were a wrong payout amount, not a wrong decision. The payout version never wrongly approved or declined, and only sometimes referred too much.
- **Only LLM cost got worse,** nearly doubling because of extra tool calls. The lecturer calls this a clear business decision: a slightly higher LLM cost for better results across the board, especially on the core penalty metric.
- **Exact numbers are from his run.** I could not tell whether the penalty totals are summed over the three repeats, and he noted that some figures he read aloud earlier were from the third run only, so treat them as illustrative.

In Langfuse you see each run as a row under the dataset's Experiments tab, with latency, cost and mistake cost. You can select a baseline run and a payout run and **compare** them item by item. That matters more as runs multiply: imagine 50 experiments left running overnight.

### Experiments the lecturer suggests next

- Shorten the policy wording and watch the business metrics.
- Change the wrongful-decline penalty from $1,500 and see whether it changes how you steer the model.
- Add a different tool, or try a different model.
- Aim for the lowest cost of mistakes, ideally zero.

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

- **Skipping the Langfuse callback.** In LangChain you pass a Langfuse handler in the `config` callbacks of `invoke`. LangChain then sends its events to Langfuse. Without it, nothing is traced.
- **Reading the trace top-down.** Langfuse's table lists newest first, so read from the bottom. A single `invoke` shows as several steps: the agent graph, a model call, the tool call and a second model call for the final answer. `create_agent` runs on LangGraph underneath, which is why you see "LangGraph" in the trace.
- **Changing more than one thing per experiment.** The payout-tool test is clean because only the tool and one prompt line changed.
- **Trusting a single run.** Runs are noisy, so repeat them (the lecturer used three).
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
- [Building an Agent with LangChain create_agent](langchain-create-agent.md): tools, `parse_docstring` and the agent loop.
- [Best practices](best-practices.md): the observability checklist.
