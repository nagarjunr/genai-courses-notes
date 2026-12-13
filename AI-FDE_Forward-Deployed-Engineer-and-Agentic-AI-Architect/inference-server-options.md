# Choosing Hardware for an Inference Server

An inference server is a machine that runs a model for you or your users. This note compares four ways to get one, from the course: a Mac Studio, an NVIDIA DGX Spark, a PC tower with an NVIDIA RTX 5090, and a rented cloud GPU on Runpod. It also covers cheaper options for individuals. This is the kind of question a Forward Deployed Engineer (FDE) may be asked by a client. How the software side works is in [Running LLMs on your own machine](running-llms-locally.md).

**The prices are a snapshot.** The course slide gives US dollar prices from September 2026, raised by a memory shortage, and the instructor says they change all the time. Check each current price before you decide. Sources the slide gives: apple.com/mac-studio, nvidia.com/dgx-spark, pcpartpicker.com and runpod.io/pricing.

## Four recipes

| Option | Price | Memory | Bandwidth | Biggest model | Speed |
| --- | --- | --- | --- | --- | --- |
| **Mac Studio, M5 Ultra** (most memory in one box) | $9,499 (from $5,499) | 256 GB unified | 1.2 TB/s | 400B (Qwen 3.5 397B) | 48 tok/s, measured |
| **NVIDIA DGX Spark** (suited to MoE models) | $4,699 list price | 128 GB unified | 273 GB/s | 200B (NVIDIA's figure) | 12 tok/s, measured |
| **RTX 5090 PC tower** (700 to 900 W at the wall) | $8,500 to $9,500 built | 32 GB VRAM | 1.8 TB/s | 35B (Qwen 3.6 35B) | 75 tok/s, measured |
| **Runpod** (rent an RTX PRO 6000) | $2.09/hour ($1,526/month) | 96 GB VRAM | 1.8 TB/s | 120B (Qwen 3.5 122B) | 75 tok/s, estimate |

The slide notes that sizes and speeds are at 4 bits, and that the Qwen 3.8 27B speeds come from Hardware Corner (llama.cpp) and MacStories (MLX). The slide does not say which model each speed was measured on, so compare the speeds as rough guides.

```mermaid
quadrantChart
    title Memory against price
    x-axis Lower price --> Higher price
    y-axis Less memory --> More memory
    quadrant-1 Pricey, big models
    quadrant-2 Cheap, big models
    quadrant-3 Cheap, small models
    quadrant-4 Pricey, small models
    Runpod rental: [0.05, 0.62]
    DGX Spark: [0.45, 0.45]
    RTX 5090 tower: [0.85, 0.12]
    Mac Studio: [0.95, 0.92]
```

The positions are drawn roughly from the table: the 5090 tower has the least memory for its price, and Runpod gives the most memory for the money if you only need it for hours.

### What the table shows

- **Memory sets the biggest model.** The Mac Studio's 256 GB takes a 400B-class model. The 5090's 32 GB tops out around 35B.
- **Bandwidth shapes speed.** The DGX Spark has the lowest bandwidth (273 GB/s) and the lowest speed (12 tok/s), even with 128 GB. The Mac Studio and the 5090 have far more bandwidth and are much faster.
- **The 5090 is fast but small.** It reaches 75 tok/s, but only on models that fit in 32 GB. Its flexibility is that you choose how much memory to put in the tower.
- **The DGX Spark suits MoE models.** It has a lot of memory but modest bandwidth, and a mixture of experts model reads only a few active parameters per token. See [Dense and Mixture of Experts models](dense-vs-moe-models.md).
- **Running costs differ.** The tower draws 700 to 900 W at the wall. Runpod has no hardware to buy, but you pay while it runs.

## Cheaper options

| Option | Rough cost | What you get |
| --- | --- | --- |
| **Mac mini** | about $2,500 (about the price of a high-end laptop) | Runs a model like Qwen 27B as a coding assistant. Competent, not frontier level, but not a million miles away. |
| **Mac mini alternative** (for example a Beelink mini PC) | about $2,000 | Also serves Qwen 27B fine, with similar results. |
| **Runpod rental** | about $2 an hour | Rent a strong GPU, such as an RTX PRO 6000, for the time you need. |
| **Google Colab** | free | A T4 GPU, but only through a notebook interface. You cannot run your own server on it. |

The lecture suggests that if you are working through the course on a small budget, you rent a cheap Runpod GPU for a short time and set up your own vLLM server on it. That should only cost a dollar or two.

## Choosing

```mermaid
flowchart TD
    Q{"How will you use it?"}
    Q -- "Just trying models,<br/>short bursts" --> R["Rent: Runpod or Colab"]
    Q -- "Personal coding assistant,<br/>about a 27B model" --> M["Mac mini or similar mini PC"]
    Q -- "A team, big models,<br/>everything in one box" --> S["Mac Studio"]
    Q -- "MoE models,<br/>NVIDIA software stack" --> D["DGX Spark"]
    Q -- "Speed, flexible memory,<br/>production" --> P["GPU tower with vLLM"]
```

The mapping is my reading of the table and the lecture's comments, not a rule from the course. The real answer depends on the business requirements: how many users, which models, how fast, and how much it may cost.

## Common pitfalls

- **Prices go stale.** These are September 2026 figures during a memory shortage. Check them first.
- **Biggest model is not the whole story.** Bandwidth and compute decide the speed.
- **Rental has no upfront cost, but the bill runs while the machine is on.** Shut it down when you are finished.
- **Measured and estimated are different.** The Runpod speed is an estimate and the others are measured.
- **Colab is not a server.** It is only a notebook.

## Vocabulary

| Term | Meaning |
| --- | --- |
| Inference server | A machine that runs a model to answer requests. |
| Unified memory | One memory pool shared by the CPU and GPU. |
| VRAM | The memory on a graphics card. |
| Bandwidth | How fast the chip can read from memory. |
| tok/s | Tokens generated per second. |
| Runpod | A service for renting GPUs by the hour. |
| DGX Spark | NVIDIA's small desktop AI computer with 128 GB of unified memory. |

## Related

- [Running LLMs on your own machine](running-llms-locally.md): the software that runs on this hardware, and how to tell what fits.
- [Quantization](quantization.md): why the sizes here are for 4-bit models.
- [Dense and Mixture of Experts models](dense-vs-moe-models.md): why MoE suits high-memory, low-bandwidth machines.
