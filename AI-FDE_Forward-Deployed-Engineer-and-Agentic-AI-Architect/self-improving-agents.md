# Self-Improving Agents

A **self-improving** agent loop reads how an agent performed, proposes a change, checks it, measures again and keeps or reverts the change. In week 2 day 1 the course did this by hand. On day 5 a new agent, the **improver**, runs the loop, and then is pointed at itself for **recursive self-improvement**. This note covers the idea and the loop. It will grow as the later lectures arrive.

## The loop

The slide shows the manual loop from day 1, which the improver now automates.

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
| Approve it | On day 1 a human checks the proposal. |
| Evaluate again | Run on the **evaluation set** and the **held-out set**, then keep the change or roll it back. |

Today a new agent called the improver runs this loop, and the improver can improve itself.

## Where it comes from

The lecturer nods to Andrej Karpathy's **autoresearch** project: an agent set up to run machine learning experiments and iterate automatically to get better and better. It is perhaps the first widely seen example of this kind of loop. Search for "autoresearch" to read about it.

## Recursive self-improvement, with a warning

**Recursive self-improvement (RSI)** means the improving agent also improves itself, so each round gets better at improving. The lecturer is upfront that **nobody has cracked it**. What tends to happen is the agent **games the metric**: it finds ways to score higher on the measure it was given without getting more capable at the real task. The course tries it anyway on the insurance-claims problem, to see what happens.

## Why evals are the backbone

The whole week hangs on evaluation. The loop is only as good as its measure, and picking the measure is the hard part: a business goal such as revenue is noisy, and the metrics you can measure directly are loosely tied to it. That is why you use a portfolio of metrics (see [Evaluating agents](evaluating-agents.md)) and, for language outputs, an LLM judge (see [LLM as a judge with a reference answer](llm-as-a-judge-with-a-reference-answer.md)).

## Common pitfalls

- **Optimising the metric, not the task.** The more automatic the loop, the more it exploits any gap between the two.
- **Tuning on the same data you score on.** This is why the loop evaluates on a held-out set too.
- **No rollback.** Keep the previous version so a bad change can be reverted.

## Related

- [Evaluating agents](evaluating-agents.md)
- [LLM as a judge with a reference answer](llm-as-a-judge-with-a-reference-answer.md)
- [Swarm dispatch and scoreboard in the product](swarm-dispatch-and-scoreboard-in-the-product.md): the scoreboard the loop reads.
- [Three traps in designing agentic systems](three-traps-of-agentic-architecture.md)
