# Comparing Models: Trade-offs, the Pareto Frontier and Plots

When you choose a model for a business task, no single score decides it. You compare candidates on **accuracy, cost and speed** at the same time, on the client's own task, and look for the ones that no other option beats. This note explains how to read that comparison and gives plotting code you can reuse. The tips behind it are collected in [Best practices for an AI FDE or architect](best-practices.md).

## Why this is an FDE's job

The lecturer calls this a go-to activity for an AI solutions architect or FDE: sit down with the customer, learn the business requirements and the **non-functional requirements** (budget, latency), and pick the trade-off that suits the task. Do not stop at public benchmarks. Apply the candidates to the real problem.

Sometimes the customer also needs models to run **on their own hardware** so the data never leaves it. That is the case where you use Ollama or vLLM, as in [Running LLMs on your own machine](running-llms-locally.md).

## Step 1: one row per experiment

Run each candidate (a model plus its settings, such as reasoning effort) on the same set of test cases. Record the totals, then divide by the number of cases so the numbers are per task:

| Column | Meaning |
| --- | --- |
| `model` | The model and settings, for example the reasoning effort. |
| `where` | Where it ran: through a router, directly at a provider, or locally. |
| `accuracy` | Share of cases correct. Use the strict score (the whole outcome) if there is one. |
| `cost_per_task` | Total cost divided by the number of cases. Local runs have no API cost, so they show zero. |
| `seconds_per_task` | Total time divided by the number of cases. |

Reading the table first is worthwhile. In the course, the winner on accuracy, the winner on speed and the winner on cost were three different experiments.

## Step 2: read the Pareto frontier

A model is on the **Pareto frontier** if no other model is both cheaper and more accurate. The frontier is the set of sensible choices. Everything below it is **dominated**: some other option is at least as good on every axis and better on one.

```mermaid
flowchart TD
    A["All experiments"] --> B["Remove dominated ones<br/>something else is cheaper and better"]
    B --> C["Pareto frontier<br/>the sensible choices"]
    C --> D{"What is the constraint?"}
    D -- "Budget per task" --> E["Pick the most accurate model<br/>within the budget"]
    D -- "Latency per task" --> F["Pick the most accurate model<br/>within the time limit"]
    D -- "Accuracy target" --> G["Pick the cheapest or fastest<br/>that reaches it"]
```

The lecture's reading of its own plot: above a budget of about a tenth of a cent per claim, one model sat at the top of the frontier and the others were not worth picking. The only reason to pick another model was a budget below that, where two cheaper models did well. The lecturer stresses that this came from **one run of 20 claims**, and that a real decision needs many more runs.

## Step 3: plot it

Three views were used in the course:

1. **Accuracy against cost.** Cost on the x axis and accuracy on the y axis. You want points high and to the left. The lecture used a linear x axis. Artificial Analysis uses a log scale where each step doubles, which suits a very wide range of prices.
2. **Accuracy against speed.** Seconds per task on the x axis. Points to the left are faster.
3. **A 3D plot** of cost, time and accuracy together. It is harder to read, but you can rotate and zoom it. In the lecture, one model stood out as fast, accurate and cheap.

Colour the points by **where the model ran** (router, direct provider, or local). It shows at a glance whether a good result needs a particular setup.

### Code you can reuse

The lecture describes these plots but does not show the code. The snippet below is my own version, and I ran it with made-up numbers to check that it works. It needs `pandas`, `matplotlib` and `plotly`. Replace the table with your own results.

```python
import pandas as pd
import matplotlib.pyplot as plt
import plotly.express as px

# One row per experiment. These numbers are made up, for illustration only.
results = pd.DataFrame([
    {"model": "model-a", "where": "router", "accuracy": 0.85, "cost_per_task": 0.0008, "seconds_per_task": 5.0},
    {"model": "model-b", "where": "router", "accuracy": 0.70, "cost_per_task": 0.0020, "seconds_per_task": 4.0},
    {"model": "model-c", "where": "router", "accuracy": 0.75, "cost_per_task": 0.0002, "seconds_per_task": 9.0},
    {"model": "model-d", "where": "direct", "accuracy": 0.65, "cost_per_task": 0.0000, "seconds_per_task": 0.4},
    {"model": "model-e", "where": "local",  "accuracy": 0.70, "cost_per_task": 0.0,    "seconds_per_task": 12.0},
])


def pareto_front(df, cost, score):
    """Keep the rows that nothing beats. Lower cost is better and higher score is better.
    A row is dominated if another row is as good on both and strictly better on one."""
    def dominated(row):
        as_good = (df[cost] <= row[cost]) & (df[score] >= row[score])
        strictly_better = (df[cost] < row[cost]) | (df[score] > row[score])
        return (as_good & strictly_better).any()
    return df[~df.apply(dominated, axis=1)].sort_values(cost)


def plot_tradeoff(df, cost, score, xlabel, path, log_x=False):
    fig, ax = plt.subplots(figsize=(8, 5))
    for where, group in df.groupby("where"):          # colour by where it ran
        ax.scatter(group[cost], group[score], label=where, s=70)
    for _, r in df.iterrows():                        # label each point
        ax.annotate(r["model"], (r[cost], r[score]), textcoords="offset points", xytext=(5, 5))
    front = pareto_front(df, cost, score)
    ax.step(front[cost], front[score], where="post", color="gray", linestyle="--", label="Pareto front")
    if log_x:
        ax.set_xscale("symlog", linthresh=1e-4)       # symlog, because a local run costs exactly 0
    ax.set_xlabel(xlabel)
    ax.set_ylabel("Accuracy")
    ax.legend()
    fig.tight_layout()
    fig.savefig(path, dpi=120)


plot_tradeoff(results, "cost_per_task", "accuracy", "Cost per task (USD)", "cost.png")
plot_tradeoff(results, "seconds_per_task", "accuracy", "Seconds per task", "speed.png")
print(pareto_front(results, "cost_per_task", "accuracy"))

# Interactive 3D view. Cost and time are "lower is better", so reverse those axes.
fig = px.scatter_3d(results, x="cost_per_task", y="seconds_per_task", z="accuracy",
                    color="where", text="model")
fig.update_scenes(xaxis_autorange="reversed", yaxis_autorange="reversed")
fig.write_html("tradeoff_3d.html")
```

Notes on the code:

- `pareto_front` works on any pair of columns where one is "lower is better" and one is "higher is better". Use `seconds_per_task` as the first column to get the speed frontier.
- With the sample data it keeps `model-e`, `model-c` and `model-a`. `model-d` is dominated by `model-e` (same cost, lower accuracy) and `model-b` by `model-a` (more expensive and less accurate).
- The dashed step line reads left to right: moving up the frontier means spending more to gain accuracy.
- Zero cost cannot be plotted on a plain log axis, so use `symlog` if you switch to a log scale.
- In a notebook, show the 3D figure with `fig.show()` instead of writing a file.

## Common pitfalls

- **Treating one run as the answer.** With 20 cases, a different run can reorder the models. Repeat the runs (the lecture suggests around 20 sets for a final result).
- **Comparing totals, not per-task numbers.** Divide by the number of cases first, so runs of different sizes compare fairly.
- **Calling local models free.** There is no API cost, but there are electricity and hardware costs, and the machine is busy while it runs.
- **Reading an outlier as a trend.** In the course, a high-reasoning run scored slightly lower than a low-reasoning run of the same model. That was probably noise, which is why you repeat runs.
- **Picking from benchmarks alone.** A public leaderboard does not know your task, your budget or your latency limit.

## Vocabulary

| Term | Meaning |
| --- | --- |
| Pareto frontier | The set of options that no other option beats on every axis. |
| Dominated | Beaten by another option that is at least as good on every axis and better on one. |
| Non-functional requirements | Needs such as budget, latency and where data may go, as opposed to what the system does. |
| Strict score | A score that counts a case as right only if the whole outcome is right. |
| `symlog` | A plot scale that is logarithmic for large values but linear near zero, so zero can be shown. |

## Related

- [Best practices for an AI FDE or architect](best-practices.md): the rules, including section 7 on evaluating models.
- [Token pricing and unit economics](token-pricing-and-unit-economics.md): where cost per task comes from.
- [OpenRouter and choosing your provider](openrouter-providers.md): why the same model can show different cost and speed.
- [Running LLMs on your own machine](running-llms-locally.md): the local runs that show zero API cost.
