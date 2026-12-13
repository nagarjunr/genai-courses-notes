# The LLM Labs Landscape

A "lab" is an organization that trains large language models (LLMs). Many labs release models, but a few dominate the news and are the ones the course keeps coming back to. This note lists them, splits them into two camps (frontier and proprietary, and open-weight), and explains what that split means for the choice of model. The model names come from a course slide and will go out of date quickly, so treat them as a snapshot of late 2026.

## Two camps

| | Frontier and proprietary | Open-weight |
| --- | --- | --- |
| What you get | Access through the lab's API or app. | The trained model files (the "weights"), which you can download. |
| Where it runs | On the lab's servers. | Anywhere: a hosted provider, your cloud, or your own machine. |
| Typical strength | The most capable models available. | Lower cost, more control, and data can stay on your side. |
| Typical limit | Your data goes to the provider, and you depend on their pricing and availability. | Usually a step behind the frontier, and you may have to run it yourself. |

```mermaid
flowchart TD
    L["LLM labs"] --> P["Frontier and proprietary<br/>closed weights, used through an API"]
    L --> O["Open-weight<br/>weights can be downloaded"]
    P --> P1["OpenAI"]
    P --> P2["Anthropic"]
    P --> P3["Google"]
    P --> P4["xAI"]
    O --> O1["Alibaba Cloud"]
    O --> O2["Moonshot AI"]
    O --> O3["Z.ai"]
    O --> O4["Xiaomi"]
```

## The labs and their models

These are the labs the course instructor calls "the most important labs for me now".

### Frontier and proprietary

| Lab | Model families on the slide |
| --- | --- |
| OpenAI | GPT Astra, Sol, Terra and Luna |
| Anthropic | Claude Fable, Opus, Sonnet and Haiku |
| Google | Gemini 3.x Pro, Flash and Flash-Lite |
| xAI | Grok 4.7 |

### Open-weight

| Lab | Model families on the slide |
| --- | --- |
| Alibaba Cloud | Qwen 3.8 and Qwen 3.6 |
| Moonshot AI | Kimi K3 |
| Z.ai | GLM 5.3 and GLM 5.3 Flash |
| Xiaomi | MiMo V2.6 Pro and Flash |

### Reading the names

Within a lab, the model names usually signal a size and speed tier. The slide shows the pattern:

- Names such as **Pro** or **Opus** mark the larger, more capable models. They cost more and answer more slowly.
- Names such as **Flash**, **Flash-Lite** and **Haiku** mark the smaller, faster and cheaper models.
- A lab often ships a family with several tiers so you can pick per task: a strong model for hard work and a small one for simple, high-volume work.

This tier idea is what makes the decision in the next section a real trade-off, and not just "pick the best model".

## Why the split matters

The course roadmap frames model choice around four things: **intelligence, speed, token cost and privacy**. The two camps tend to land differently on them:

```mermaid
flowchart LR
    N["Need"] --> Q1{"Hardest tasks,<br/>best quality?"}
    Q1 -- Yes --> F["Frontier and proprietary"]
    Q1 -- No --> Q2{"Data must stay<br/>in your control,<br/>or cost is the main limit?"}
    Q2 -- Yes --> O["Open-weight<br/>hosted or run yourself"]
    Q2 -- No --> M["Either: compare on your<br/>own task and pick the cheaper"]
```

This is a rule of thumb, not a rule. The right answer comes from testing candidates on your own task, which is what the course's evals in Week 2 are for.

## Common pitfalls

- **Names change fast.** New versions appear every few months. Check each lab's current model list before relying on a name from this note.
- **Open-weight is not the same as open-source.** Open-weight means you can download and run the model. The training data and code are often not released, and the license can limit how you use it. Read the license.
- **Open-weight does not mean free to run.** Someone pays for the hardware, either you or a hosting provider.
- **A bigger lab list is not a better choice.** Pick two or three candidates per task and measure them, instead of tracking every release.

## Vocabulary

| Term | Meaning |
| --- | --- |
| Lab | An organization that trains LLMs, for example OpenAI or Alibaba Cloud. |
| Frontier model | One of the most capable models available at the time. |
| Proprietary (closed) | The weights are private, and you use the model through the lab's API or app. |
| Open-weight | The trained weights are published, so you can download and run the model. |
| Weights | The numbers a trained model is made of. Having them is what lets you run the model yourself. |
| Tier | A size and speed level within a model family, such as Pro versus Flash. |

## Related

- [Quantization](quantization.md) and [Model file formats and how to read model names](model-formats-and-names.md): how open-weight models are shrunk and packaged so you can run them yourself.
- [The spectrum of agent frameworks](agent-frameworks.md): the other big choice when building an agent, after picking the model.
- [Decision models (Jev)](jev-decision-models.md): a small, fast model type, an example of picking a model for speed and cost.
- [Dense and Mixture of Experts models](dense-vs-moe-models.md): how the open-weight models are built inside, and what that means for speed and memory.
