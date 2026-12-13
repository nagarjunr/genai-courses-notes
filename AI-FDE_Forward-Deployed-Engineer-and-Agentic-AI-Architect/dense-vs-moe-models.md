# Dense and Mixture of Experts (MoE) Models

Two designs for the inside of an LLM. A **dense** model uses all of its weights to process every token. A **Mixture of Experts (MoE)** model holds many more weights, but a small router picks only a few of them to use for each token. The result is a trade: MoE models run faster for their size, but they need more memory and, in the course's example, score a little lower. This matters when you choose a model to run yourself, which is covered in [The LLM labs landscape](llm-labs-landscape.md).

## Terms you need first

- **Parameters (weights):** the numbers a trained model is made of. "27B" means 27 billion of them.
- **Token:** a small piece of text (a word or part of a word). A model reads and writes one token at a time.
- **Tokens per second:** how fast the model writes. Higher is faster.
- **Active parameters:** the weights actually used to produce one token.

## Dense: every weight works on every token

In a dense model there is no choice involved. All parameters take part in every token.

## Mixture of Experts: a router picks a few experts

An MoE model splits a large part of its weights into many separate groups called **experts**. A small component called the **router** looks at each token and picks which experts to use. The rest stay idle for that token.

```mermaid
flowchart LR
    T["Token"] --> R["Router"]
    R --> E1["Expert 1<br/>picked"]
    R --> E2["Expert 2<br/>picked"]
    R -.-> E3["Expert 3<br/>idle"]
    R -.-> E4["Expert 4<br/>idle"]
    R -.-> E5["... more experts<br/>idle"]
    E1 --> O["Output for this token"]
    E2 --> O
```

The picture is simplified: the slide shows 8 experts and the real model has 256. The router chooses again for every token, so different tokens can use different experts.

Reading an MoE name such as **35B-A3B**:

| Part | Meaning |
| --- | --- |
| 35B | 35 billion parameters in total. This is the size of the whole model. |
| A3B | **A**ctivated 3 billion parameters per token. This is the part that does the work for each token. |

## Side by side: the course's example

The course compares two models from the same family, both from Alibaba Cloud's Qwen 3.6. Speeds were measured on an Apple M1 Max laptop.

| | Dense: Qwen 3.6 27B | MoE: Qwen 3.6 35B-A3B |
| --- | --- | --- |
| Total parameters | 27B | 35B |
| Active per token | 27B (all) | 3B |
| Experts | none | 256 experts: 8 picked, plus 1 shared |
| Memory needed | 18 GB | 23 GB |
| Speed on an M1 Max | 17 tokens/s | 61 tokens/s |
| Intelligence Index | 21 | 18 |

"Plus 1 shared" means one expert is used for every token, in addition to the 8 the router picks.

```mermaid
flowchart TD
    subgraph D["Dense: Qwen 3.6 27B"]
        D1["27B total = 27B active"] --> D2["18 GB, 17 tokens/s, Index 21"]
    end
    subgraph M["MoE: Qwen 3.6 35B-A3B"]
        M1["35B total, 3B active"] --> M2["23 GB, 61 tokens/s, Index 18"]
    end
```

## What the numbers tell you

- **Speed follows the active parameters.** The MoE model does about a ninth of the work per token (3B against 27B), and it ran about 3.6 times faster (61 against 17 tokens/s). It is not a full ninth faster, because other costs, such as moving data around, do not shrink.
- **Memory follows the total parameters.** Every expert must be loaded, even the ones idle for a given token, because the router can pick any of them next. So the MoE model needs more memory (23 GB against 18 GB) despite doing less work.
- **Quality can lag a little.** The MoE model scored 18 against 21 on the Intelligence Index, a benchmark score from the course slide. Here the dense model is smarter and the MoE model is faster.
- **Both are small enough for a laptop.** Both fit in the memory of a high-end laptop, which is what makes running a model locally possible.

A note on the sizes: 27 billion parameters would take about 54 GB at the usual 16 bits each. The 18 GB shown suggests the weights are compressed (quantized) to roughly 5 bits each. This is my own inference from the numbers, and the slide does not say it.

```mermaid
flowchart LR
    Q{"What limits you?"} -- "Memory is tight" --> A["Dense is smaller for the same quality"]
    Q -- "Speed matters most" --> B["MoE generates faster"]
    Q -- "Best quality at this size" --> C["Dense scored higher here"]
```

## Gotchas

- **Total and active are different sizes.** "35B" tells you how much memory you need. "A3B" tells you roughly how fast it will run. Do not compare an MoE's total with a dense model's size as if they were the same measure.
- **One comparison is not a law.** The numbers are for one pair of models on one laptop. Other pairs and other hardware give other ratios, so measure the models you are considering.
- **Fast is not always better.** For hard tasks, the small quality drop may matter more than the speed. Test on your own task.
- **The router adds complexity.** MoE models are harder to train and to serve, which is one reason you will see them mostly in larger models.

## Vocabulary

| Term | Meaning |
| --- | --- |
| Dense model | A model where every parameter is used for every token. |
| Mixture of Experts (MoE) | A model made of many expert groups, where a router picks a few per token. |
| Expert | One of the separate groups of weights in an MoE model. |
| Router | The small component that decides which experts handle each token. |
| Shared expert | An expert used for every token, in addition to the ones the router picks. |
| Total parameters | All the weights in the model. This sets the memory needed. |
| Active parameters | The weights used for one token. This sets the speed. |
| Intelligence Index | A benchmark score used on the course slide to compare model quality. |

## Related

- [The LLM labs landscape](llm-labs-landscape.md): the labs that release these models, including open-weight ones you can run yourself.
