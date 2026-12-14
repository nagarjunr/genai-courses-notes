# Reading AI Benchmarks: Artificial Analysis and METR

Benchmarks give you a first impression of how strong models are. They are a place to build a **shortlist**, not to make the final choice. This note covers the two the course uses: Artificial Analysis, which compares models on intelligence, speed and cost, and METR, which measures how long a task an agent can complete.

## Why use benchmarks, and how far to trust them

Benchmarks have real problems, and it is sensible to be skeptical. They are still useful as a first intuition for what makes models stronger or weaker. The lecturer's rule: **take them with a heavy pinch of salt, use them to pick candidates, then test the candidates on your own business task.** Speed and cost are then judged against your non-functional requirements. See [Comparing models](comparing-models-pareto-plots.md).

## Artificial Analysis

[artificialanalysis.ai](https://artificialanalysis.ai) is a company that benchmarks LLMs with many quizzes and publishes the results. The lecturer recommends bookmarking it. Models and rankings change fast, so check the site for the current state.

### The Intelligence Index

A single blended number for how smart a model is. A chart plots it over time, with a line for each lab, back to the release of ChatGPT (about four years earlier).

- **Moving goalposts, with back-testing.** Every few months models start scoring near 100% on the current tests, so the site builds a harder metric. Each time, it **re-tests old models on the new metric**. That is why models from 2022 and 2023 show as scoring about zero: they are being judged by today's harder tests.
- **The lecturer's reading of the curve:** not one smooth curve, but **two bumps (S-curves)**:
  1. **Pre-training scaling.** Bigger models trained on more data, peaking with GPT-4o in 2024. (He mentions the Chinchilla scaling laws: double the parameters and the data.)
  2. **Post-training and inference.** In particular reinforcement learning with verifiable rewards (RLVR), which gave models reasoning: thinking before answering.
- **His prediction (an opinion):** on these kinds of benchmarks, growth may plateau over the next six months or so unless there is another breakthrough. Check the site to see whether that held.

### Other views on the site

| View | What it shows |
| --- | --- |
| Intelligence ranking | The strongest models right now. |
| Intelligence, speed and cost summary | The top model for each: smartest, fastest, cheapest. |
| Intelligence against cost scatter | Where each model sits, with the Pareto frontier. |

A snapshot from the lecture (September 2026, so already dated):

| Category | Model named |
| --- | --- |
| Smartest | Claude Opus 5.5, then Claude Fable 5.1, then GPT-6 Astra, then Meta's Muse Spark, then Grok 4.7 |
| Open-weight models seen | GLM-5.3, Qwen 3.8, MiMo 2.6, Kimi K3 |
| Fastest | Gemini 3.8 Flash |
| Cheapest | GPT-6 Luna |

### Reading the intelligence against cost chart

The chart's horizontal axis is cost, on a logarithmic scale, so each step to the right multiplies the price. The vertical axis is intelligence. Each dot is a model.

```mermaid
flowchart LR
    A["Dot up and to the left<br/>smart and cheap"] --> B["Pareto frontier<br/>the dotted line"]
    B --> C["For a given budget,<br/>pick the model on the line<br/>at that cost"]
```

- Up and to the left is where you want to be: smarter and cheaper.
- The **Pareto frontier** (the dotted line) is the best trade-off: for any budget on the horizontal axis, the smartest model you can get is on that line. Labs compete for places on it. In the lecture, GPT-6 Luna, MiMo 2.6 and Claude Opus 5.5 all had spots on it.
- The frontier is only as good as the index behind it. It is indicative, not gospel. The business task decides.

### Open-weight models are not free to use

A cheap proprietary model (Luna) can cost less than many open-weight ones. Open weights cost nothing to download, but to run them you pay a provider for electricity and compute. See [OpenRouter and choosing your provider](openrouter-providers.md) and [Running LLMs on your own machine](running-llms-locally.md).

## METR: the time horizon of agents

[METR](https://metr.org) is an independent AI security organization. It asks a different question: how hard a task can an AI agent complete?

**How the test works**

1. Take a portfolio of **software engineering tasks**, such as scraping a website despite anti-bot protection, exploiting a vulnerability, or finding a complex bug.
2. Measure the **difficulty** of each task by how many hours human experts take to solve it.
3. Plot, for each model, the **hardest task it solves at least 50% of the time**, in human hours. A model that solves tasks taking humans 12 hours sits at about 12 hours on the chart.

```mermaid
flowchart LR
    T["Coding tasks"] --> H["Humans solve them<br/>average hours = difficulty"]
    T --> M["Model attempts them"]
    M --> R["Longest task it completes<br/>50% of the time"]
    H --> R
    R --> C["Chart: time horizon<br/>over release date"]
```

**Why 50% is meaningful.** It sounds weak, but these tasks are **verifiable**: you can check whether the answer is right. Then you can run several attempts and keep a good one. If one run succeeds half the time and you run ten, the chance at least one succeeds is about 99.9%. (This arithmetic assumes the runs are independent, which is my addition.)

**What it ignores.** METR is not interested in the cost of the run or how long the model takes. It asks only whether the task is solved.

**How it differs from Artificial Analysis.** METR's measure includes the **harness**: the scaffolding that lets a model explore and work independently, not only the raw model. See [Harness engineering](harness-engineering.md).

**What the chart shows**

- The time horizon keeps growing faster and faster.
- The strongest models have run off the chart: METR has run out of tasks it can measure that take days of human work.
- On a **log** plot, an exponential trend is a straight line. This one still curves upward, so it is growing **faster than exponentially**.
- The lecturer's view (opinion): it will probably not stay that way. The recent outsized gains come largely from better harnesses, which he expects to keep improving.

**Do not generalize too far.** The result is for coding tasks, which are easy to check: do the tests pass? Many real tasks are not, such as how good a slide deck is, whether a strategy is sound or whether a business idea will fly. Those do not suit agent harnesses in the same way, and he expects them to follow the flatter Artificial Analysis kind of curve.

## Common pitfalls

- **Choosing a model from a leaderboard.** Use it to shortlist, then test on your task.
- **Comparing models on dated charts.** Rankings change month to month.
- **Reading "open-weight" as "free".** Hosting costs money.
- **Mixing up the two benchmarks.** Artificial Analysis scores models on quizzes. METR scores agents (model plus harness) on long, verifiable tasks.
- **Extrapolating the METR curve to all work.** It covers coding-type tasks that can be checked.
- **Treating 50% as a failure rate you must live with.** For verifiable tasks, retries change the picture.

## Vocabulary

| Term | Meaning |
| --- | --- |
| Intelligence Index | Artificial Analysis's blended score of how smart a model is. |
| Pareto frontier | The set of models where none is both cheaper and smarter. |
| RLVR | Reinforcement learning with verifiable rewards: a post-training method behind reasoning models. |
| Time horizon | The length of task, in human hours, that an agent completes at a stated success rate. |
| Verifiable task | One where you can check whether the answer is correct. |
| Plateau | A curve flattening out. |

## Related

- [Comparing models: trade-offs, the Pareto frontier and plots](comparing-models-pareto-plots.md): doing your own comparison.
- [The LLM labs landscape](llm-labs-landscape.md): the labs and their models.
- [Dense and Mixture of Experts models](dense-vs-moe-models.md): another use of the Intelligence Index.
- [Harness engineering](harness-engineering.md): why the METR result depends on the harness.
- [Best practices for an AI FDE or architect](best-practices.md): section 3 on choosing a model.
