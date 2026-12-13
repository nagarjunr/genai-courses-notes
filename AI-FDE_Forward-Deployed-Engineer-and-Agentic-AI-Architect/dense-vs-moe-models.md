# Dense and Mixture of Experts (MoE) Models

Two designs for the inside of an LLM. A **dense** model uses all of its weights to process every token. A **Mixture of Experts (MoE)** model holds many more weights, but a small router picks only a few of them to use for each token. The result is a trade: MoE models run faster for their size, but they need more memory and, in the course's example, score a little lower. This matters when you choose a model to run yourself, which is covered in [The LLM labs landscape](llm-labs-landscape.md).

The best mental model, in the instructor's words, is that MoE is a **performance optimization**: part of the internal plumbing of the model. It lets labs train a model faster and run it faster, at the cost of a bigger model that needs more memory and may be slightly less intelligent than if every parameter were used each time.

## Terms you need first

- **Parameters (weights):** the numbers a trained model is made of. "27B" means 27 billion of them.
- **Token:** a small piece of text (a word or part of a word). A model reads and writes one token at a time.
- **Tokens per second:** how fast the model writes. Higher is faster.
- **Active parameters:** the weights actually used to produce one token.

## Dense: every weight works on every token

In a dense model there is no choice involved. All parameters take part in every token. This is the original, "normal" kind of model: models were all dense to start with.

Each parameter is used in a matrix calculation. Running the model (this is called **inference**) means doing all of those calculations to work out the most likely next token. For Qwen 3.6 27B that is a calculation over 27 billion parameters, for every single token.

## Mixture of Experts: a router picks a few experts

An MoE model splits a large part of its weights into many separate groups called **experts**. A small component called the **router** looks at each token and picks which experts to use. The rest stay idle for that token.

One way to think of it is as a single model made of many smaller models. Only some of them are **activated** (actually run and calculated) for a given input. The final answer is a blend of the experts that ran, which is where the name "mixture of experts" comes from. A natural first picture is that one portion was trained for code and runs when you ask a coding question. That loose picture is useful, but the later sections refine it: the experts are small pieces of each layer, and there is a router in every layer.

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

**Bigger does not mean stronger.** You might expect the 35B model to beat the 27B one. It does not necessarily: on the Intelligence Index from Artificial Analysis (a site that benchmarks models) it scores 18 against 21 for the 27B dense model. The total size counts the whole model, but only the active part does the work for each token.

### Why 3 billion active and not about 1 billion?

A quick calculation seems to give a smaller number. If the 35 billion parameters were split evenly into 256 experts and 8 are picked, the active share would be 35B ÷ 256 × 8, which is about **1 billion**. The real figure is 3 billion because some parameters are used for every token no matter what: the shared expert, and a bunch of parameters in some of the initial layers of the network. Those always-on parameters make up the difference. So "active parameters" is a published number, and you cannot work it out from the expert count alone.

## How the router works

The router is part of the model, not a separate program. It is a small layer of weights that the model **learns during training**, together with everything else. Nobody writes rules such as "send maths to expert 12". The model finds its own routing by training.

An MoE model is built from many stacked **layers**. Each MoE layer has its own router and its own experts, and the whole routing step below repeats in every one of them:

```mermaid
flowchart LR
    T["Token"] --> R["Router"]
    R --> X["8 of 256 experts<br/>plus 1 shared"]
    X --> B["Blend by weight"]
    B --> N["Next layer"]
```

1. The token arrives at the layer.
2. The router scores all the experts and picks the best few (8 of 256 in Qwen 3.6 35B-A3B), and the shared expert always runs too.
3. Each picked expert processes the token. The outputs are **blended by weight**: an expert the router scored higher counts for more in the result.
4. The blended result goes on to the next layer, where a new router makes a new choice.

Qwen 3.6 35B-A3B has 40 layers, so one token goes through this choice 40 times. The experts picked in one layer need not match those picked in another.

A common misconception is that the model has **one router**. It has many, one in every MoE layer. So a loose phrase like "the router activates the coding part of the model" is not quite right: there is no single coding part and no single router.

What the course says about the parts:

| Part | What it is |
| --- | --- |
| The router | A small learned layer in each MoE layer. It runs in the same pass as the rest of the model, with **no extra LLM calls**. |
| The experts | Pieces of a layer that pick up small jobs, such as punctuation, numbers, names, curly and square brackets, or closing brackets in LaTeX. Loosely, an expert may "know more" about one such thing than the others do. |

### The same idea in other models

Other MoE models pick a different number of experts out of a different total. The footer of the slide gives three:

| Model | Experts picked per token | Total experts | Share picked |
| --- | --- | --- | --- |
| Qwen 3.6 35B-A3B | 8 (plus 1 shared) | 256 | about 3% |
| Gemma 4 26B A4B | 8 | 128 | about 6% |
| DeepSeek V4.1 Flash | 6 | 384 | about 2% |
| Kimi K3 | 16 | 896 | about 2% |

The share is my own arithmetic from the slide's numbers, counting only the experts the router picks. The pattern is that a model uses only a few percent of its experts at a time.

### Not the same as other kinds of routing

"Router" is a common word, so keep this one apart from two other things:

| Thing | What it routes | Where it happens |
| --- | --- | --- |
| MoE router | One token to a few experts. | Inside one model, in one forward pass, with no extra LLM calls. |
| OpenRouter | A request to a provider or a different LLM. | Outside the model: it decides which provider or LLM serves your call. |
| Agentic workflows | Work between steps, and they may make separate LLM calls. | In your harness, around the model. See [The agent loop](agent-loop.md). |

The agentic version is where the output of one LLM call decides which LLM is called next. That is a real pattern (the instructor covers it as an agentic pattern in his other course), but it is routing *between* models. The MoE router is only about the internal arithmetic of one model: a few learned parameters that let it do a subset of the calculations.

## Why build MoE models at all?

If an MoE model is larger, takes more memory and can score lower, why use one? The lecture gives these reasons:

1. **Speed.** Only a small part is active, so each token is quicker to calculate. The lecture says "something like three times faster", and a later slide measures 3.7 times.
2. **Cheaper to train.** Labs can get a smarter model for the same investment. So you can get better results if the model's size is not your main constraint.
3. **Other reasons.** Serving cost and hardware fit are covered in the choosing section below, but speed is the most apparent.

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

A note on the sizes: 27 billion parameters would take about 54 GB at the usual 16 bits each. The 18 GB shown suggests the weights are compressed (quantized) to roughly 5 bits each, which matches Q4_K_M at 4.9 bits. This is my own inference from the numbers, and the slide does not say it. See [Quantization](quantization.md).

## Choosing: dense or MoE?

The course sums it up in one line: **an MoE model needs enough GPU memory to hold the full model, but then it runs fast.** Everything below follows from that. The reasons come from a comparison of the two Qwen 3.6 models.

```mermaid
flowchart TD
    Q{"What limits you most?"}
    Q -- "Quality for the memory you have" --> D["Choose dense"]
    Q -- "Memory is tight,<br/>for example a 24 GB GPU" --> D
    Q -- "You will fine-tune it" --> D
    Q -- "Speed" --> M["Choose MoE"]
    Q -- "Cost per output token<br/>when someone else serves it" --> M
    Q -- "Lots of memory,<br/>but modest memory bandwidth" --> M
```

If memory is your constraint and you must pick one, the lecture's rule of thumb is: the **dense** model is slightly smarter, and the **MoE** model is significantly faster. But the best answer is always to **try both on your own task**.

### Choose dense when

| Reason | What the course shows |
| --- | --- |
| **Quality per GB** | The 27B beats the 35B-A3B on every benchmark they share, and its file is smaller. |
| **Limited memory** | On a 24 GB GPU the 27B leaves room for the context, while the MoE barely fits. |
| **Fine-tuning** | A LoRA on Qwen 3.5 27B needs 56 GB, against 74 GB for the 35B-A3B. |

- **Context** is the text the model is working on (your prompt and the conversation so far). It takes memory on top of the model's weights, so a model that barely fits has no room left for long inputs.
- **Fine-tuning** means training an existing model a little more on your own data. **LoRA** is a cheaper way to do it: you train a small set of added weights and leave the original ones alone. Even so, the memory needed grows with the model's total size, which is why the bigger MoE costs more here.
- The slide's fine-tuning figures are for **Qwen 3.5**, an earlier generation than the 3.6 models used elsewhere. The same pattern is assumed to hold, but the slide does not show it for 3.6.

### Choose MoE when

| Reason | What the course shows |
| --- | --- |
| **Speed** | 3.7 times faster on a Mac, and 4.6 times faster on a 16 GB NVIDIA card. |
| **Serving cost** | Alibaba charges 38% less per output token for the 35B-A3B. |
| **Big unified memory** | Suits a Mac Studio or a DGX Spark, which have lots of memory but modest bandwidth. |

- The slide's 3.7 times is the course's own figure. My earlier 3.6 came from dividing the two rounded speeds on the previous slide (61 by 17).
- **Serving cost** is what a provider charges you when you use the model through an API instead of running it. The MoE does less work per token, so it is cheaper to serve. In the lecture's words, it costs Alibaba less to activate that compute and they can pack everything efficiently into memory. Your results may vary with your setup.
- **Unified memory** means the processor and the graphics chip share one large pool of memory, as on Apple Silicon Macs. **Bandwidth** is how fast the chip can read from that memory. Writing each token means reading the active weights once, so a model that reads only 3B of them per token suffers less from slow reads. This explanation is mine, and the slide only lists the benefit.
- The 23 GB MoE does not fit in a 16 GB card on its own. The slide does not say how the 4.6 times result was run, so treat that number as specific to that setup.

## Common pitfalls

- **Total and active are different sizes.** "35B" tells you how much memory you need. "A3B" tells you roughly how fast it will run. Do not compare an MoE's total with a dense model's size as if they were the same measure.
- **One comparison is not a law.** The numbers are for one pair of models on one laptop. Other pairs and other hardware give other ratios, so measure the models you are considering.
- **Fast is not always better.** For hard tasks, the small quality drop may matter more than the speed. Test on your own task.
- **Experts are not neat topic specialists.** Do not picture a "maths expert" and a "law expert". The course describes small, low-level jobs such as punctuation, numbers, names or brackets. Saying "the coding part of the model" is only a loose way of speaking.
- **There is no single router.** Every MoE layer has its own.
- **A bigger MoE is not a smarter one.** Compare on a quality score, not on the total parameter count.
- **Serving and fine-tuning still cost more memory.** MoE is cheaper to train and faster to run, but every expert must be loaded, so the memory bill follows the total size.

## Vocabulary

| Term | Meaning |
| --- | --- |
| Dense model | A model where every parameter is used for every token. |
| Mixture of Experts (MoE) | A model made of many expert groups, where a router picks a few per token. |
| Expert | One of the separate groups of weights in an MoE model. |
| Router | The small learned component that decides which experts handle each token. It is part of the model. |
| Layer | One stage of the model. An MoE model has a router and a set of experts in each layer, and a token passes through all the layers in turn. |
| Blend by weight | Combining the picked experts' outputs, with higher-scored experts counting for more. |
| Shared expert | An expert used for every token, in addition to the ones the router picks. |
| Total parameters | All the weights in the model. This sets the memory needed. |
| Active parameters | The weights used for one token. This sets the speed. |
| Context | The text the model is working on, such as the prompt and conversation so far. It uses memory on top of the weights. |
| Fine-tuning | Training an existing model further on your own data. |
| LoRA | A cheaper fine-tuning method that trains a small set of added weights and leaves the original ones unchanged. |
| Unified memory | One memory pool shared by the CPU and the GPU, as on Apple Silicon Macs. |
| Memory bandwidth | How fast a chip can read from memory. |
| Inference | Running a trained model to produce output, as opposed to training it. |
| Activated | The word for an expert or parameter that is actually run for a given token (the "A" in A3B). |
| Intelligence Index | A benchmark score from Artificial Analysis, used on the course slide to compare model quality. |

## Related

- [Quantization](quantization.md): the other way to make a model smaller and faster, by using fewer bits per weight.
- [Model file formats and how to read model names](model-formats-and-names.md): what `a4b`, `a55b` and similar labels in model names mean.
- [The LLM labs landscape](llm-labs-landscape.md): the labs that release these models, including open-weight ones you can run yourself.
