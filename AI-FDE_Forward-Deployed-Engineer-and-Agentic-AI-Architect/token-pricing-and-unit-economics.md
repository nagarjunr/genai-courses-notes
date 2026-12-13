# Token Pricing and Unit Economics

You pay a model provider per token, and the four kinds of token are priced differently. But the number that matters to a business is not the price per token. It is the **cost of one real task**, such as processing one insurance claim, at a quality the business accepts. This note explains what you pay for, how to keep a coding agent's bill down, and how to think about cost the way an AI FDE or architect should.

## What you pay for

| Kind of token | What it is | Price |
| --- | --- | --- |
| **Input** | Everything you send to the model: the system prompt, the history, your question, tool results. | Base price |
| **Cached input** | A prefix of the input that you already sent recently, repeated. | Much lower |
| **Output** | Everything the model writes back. | Several times the input price |
| **Reasoning** | The model's hidden "thinking" before it answers. | Billed as output, even when you do not see it |

Why each one costs what it does:

- **Output costs more** because that is where the real calculation happens: the model generates one token at a time.
- **Reasoning is billed as output** because, for the computer, it is the same work. The model has to generate those tokens in the same way, with the same math. More reasoning usually gives more accurate answers and always costs more.
- **Cached input is cheaper** when the start of your prompt is the same as a recent request. Everything up to the first token that differs counts as the shared **prefix**. Most models give a discount if you repeat it within a time window: five minutes for some models, and an hour for Claude when used through Claude Code.

```mermaid
flowchart LR
    subgraph REQ["One request"]
        P["Shared prefix<br/>system prompt, instructions"] --> N["New part<br/>this question"]
    end
    REQ --> IN["Input tokens"]
    P -. "seen recently" .-> CA["Cached input<br/>cheap"]
    IN --> M["Model"]
    M --> R["Reasoning tokens<br/>billed as output"]
    M --> OUT["Output tokens<br/>most expensive"]
```

Keeping the unchanging part of a prompt at the **start** and the changing part at the end makes the prefix as long as possible, so more of it can be cached. This ordering tip follows from how prefix caching works. The lecture does not state it directly.

## Keeping a coding agent's bill down

In a coding agent such as Claude Code, every turn resends the whole context, so the bill grows with the length of the session. The course gives these habits:

| Habit | Why |
| --- | --- |
| Run `/compact` or `/clear` often | Each turn resends the whole context. `/compact` summarizes it, and `/clear` resets it. Use `/clear` when you change topic, since the agent does not need to remember what just happened. |
| Keep `AGENTS.md` short | It is part of every request, so every line costs on every turn. Load detail only when needed (progressive disclosure). |
| Avoid resuming a full session | Start fresh, or compact first. |
| Compact within the hour | The cache lasts about an hour on a Claude plan. |

**A good trick:** run `/compact` at the end of your session, **before you walk away**. If you leave it and compact an hour later, the cache has expired, so the whole context is billed as new input, and then it still has to be summarized. Compacting while the cache is warm costs less, and you come back to a fresh session.

```mermaid
flowchart TD
    A["Finish a piece of work"] --> B{"Leaving for a while?"}
    B -- "Yes" --> C["/compact now<br/>cache is still warm"]
    B -- "No" --> D{"Changing topic?"}
    D -- "Yes" --> E["/clear"]
    D -- "No" --> F["Carry on"]
    C --> G["Return to a short, fresh context"]
```

## Quality first, then tokens

The lecturer's own view is that people fixate too much on token cost. His order of priorities:

1. **First worry about the quality** of the output: accuracy, and prompts that give reliable results.
2. **Then consider a cheaper, smaller model.** If you can get good results reliably, you may be able to switch to a model that costs a fraction as much. That saves far more than trimming a few tokens here and there.
3. **Do not wordsmith the prompt** just to save input tokens. It is typically not a good use of time.
4. **Do rewrite it wholesale when it is bloated.** A large rewrite that keeps more signal and less noise is worth doing. In the course, one rewritten prompt went from about 2,900 tokens to about 1,200. That saves input cost and also time, because the model has less to read.
5. **Send only the relevant part.** Selecting just the portion of the prompt relevant to the task is similar to progressive disclosure.

## Think in cost per task

The right unit is **the cost of one business task**, not the price per token. Work it out from a real test:

```text
cost per task = input tokens x input price
              + cached tokens x cached price
              + (output + reasoning tokens) x output price
```

The course's example uses a cheap model (GLM 5.3 Flash) on an insurance claim:

| Quantity | Value |
| --- | --- |
| Cost of one claim | about $0.00024 (two hundredths of a cent) |
| Claims per month | 10,000 |
| Monthly API bill | about $2.40 |

The levers that made it cheap are the ones above:

- A much shorter prompt.
- Careful control of how much the model reasons, since reasoning tokens cost as output.
- A cheap model that does well on this task.

The model to pick is the cheapest one that performs well enough for your task, or in other words the **Pareto frontier** for the task: no other model is both cheaper and better.

```mermaid
flowchart LR
    T["Real business task<br/>for example one claim"] --> M["Measure on real tests<br/>quality, cost, speed"]
    M --> C["Cost per task<br/>and accuracy"]
    C --> D{"Meets the business<br/>requirement?"}
    D -- "Yes, with room to spare" --> S["Try a cheaper model<br/>or shorter prompt"]
    D -- "No" --> U["Improve the prompt<br/>or use a stronger model"]
    S --> M
    U --> M
```

## Best practices for an AI FDE or architect

- **Report cost per business task.** Tell the client "one claim costs about $0.00024, 10,000 claims is about $2.40 a month", not "$0.05 per million tokens". Get the number from real-world tests.
- **Compare models on quality, cost and speed together,** on the client's own task. This is how you pick a model with a customer.
- **Set quality bars before cost goals.** Cost per task only matters at an acceptable quality.
- **Budget the output side.** Output and reasoning tokens cost the most, so cap output length and choose how much reasoning to allow.
- **Design prompts for caching.** Keep the stable part first. Avoid changing the start of a prompt between calls.
- **Rewrite bloated prompts as a whole.** Cut noise, and send only what is relevant for each task.
- **Recheck the model choice as prices and models change.** A smaller model that now passes the quality bar can save a lot.
- **Coach the team's coding-agent habits:** short `AGENTS.md`, regular `/compact` or `/clear`, and compact before leaving.
- **Account for provider variance** when you use a router. See [OpenRouter and choosing your provider](openrouter-providers.md).

## Common pitfalls

- **Optimizing the wrong thing.** Saving a few input tokens while accuracy is poor loses money on wrong answers.
- **Ignoring hidden tokens.** Reasoning tokens are billed even when you never see them.
- **Letting the cache expire.** Compacting after an hour away makes you pay for the whole context again.
- **Quoting list prices as the real cost.** Cost depends on what your task actually sends and generates, and on which provider serves it.
- **Long, always-loaded instructions.** A big `AGENTS.md` is charged on every request.

## Vocabulary

| Term | Meaning |
| --- | --- |
| Input / output tokens | Tokens sent to the model, and tokens it writes back. |
| Cached input | A repeated prefix billed at a lower price. |
| Prefix | The start of a prompt that is identical to an earlier request, up to the first difference. |
| Reasoning tokens | The model's hidden thinking, billed like output. |
| `/compact` | A coding-agent command that summarizes the session to shrink the context. |
| `/clear` | A coding-agent command that resets the context. |
| `AGENTS.md` | A file of standing instructions that a coding agent reads into every request. |
| Unit economics | The cost and value of one unit of work, here one task. |
| Pareto frontier | The set of options where nothing else is both cheaper and better. |

## Related

- [OpenRouter and choosing your provider](openrouter-providers.md): why the same model can cost different amounts.
- [The agent loop](agent-loop.md): why every step resends the whole history.
- [Quantization](quantization.md): another way to cut cost and speed up a model.
- [Running LLMs on your own machine](running-llms-locally.md): running a model yourself instead of paying per token.
