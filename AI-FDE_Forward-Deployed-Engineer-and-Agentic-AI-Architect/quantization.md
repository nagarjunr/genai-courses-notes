# Quantization

Quantization stores each of a model's weights with fewer bits. The model gets much smaller and runs faster, and it loses only a little quality. That is why almost every model you run on your own machine is quantized. This note explains the idea, how to work out a model's size in memory, how much quality you lose, and the common precision names. The file formats and model names that carry these labels are in [Model file formats and how to read model names](model-formats-and-names.md).

## The idea: a dimmer switch with fewer clicks

A model is a very large set of numbers, called **parameters** or **weights**. Labs usually publish them as **16-bit** numbers. A 16-bit number takes 2 bytes of memory and can hold about 65,000 different values.

A helpful picture is a dimmer switch for a light:

- A 16-bit weight is a dimmer with about 65,000 tiny clicks between dark and bright. It feels smooth.
- An 8-bit weight has only 256 clicks.
- A 4-bit weight has only 16 clicks. This is a very coarse dimmer.

Quantization replaces each weight with the nearest available click. You lose some detail, but the model still works.

```mermaid
flowchart LR
    A["16-bit weight<br/>about 65,000 settings<br/>2 bytes"] --> B["8-bit weight<br/>256 settings<br/>1 byte"]
    B --> C["4-bit weight<br/>16 settings<br/>half a byte"]
```

## How big will the model be?

The size of the weights follows from a one-line formula:

```text
GB = billions of parameters x bits per weight / 8
```

Dividing by 8 turns bits into bytes. One billion parameters at 16 bits (2 bytes each) is 2 billion bytes, which is 2 GB.

| Model | Precision | Calculation | Size |
| --- | --- | --- | --- |
| Qwen 3.5 27B (the slide counts 27.8B) | Q4_K_M, 4.9 bits | 27.8 x 4.9 / 8 | about 17 GB, plus room for the context |
| A 27B model (my example) | 16 bits | 27 x 16 / 8 | 54 GB |
| A 27B model (my example) | 8 bits | 27 x 8 / 8 | 27 GB |
| An 8B model (my example) | 16 bits | 8 x 16 / 8 | 16 GB |
| An 8B model (my example) | Q4_K_M, 4.9 bits | 8 x 4.9 / 8 | about 4.9 GB |

The formula counts only the weights. The **context** (the prompt and conversation) needs memory too, which is why the slide says "plus room for the context". Leave headroom when you check whether a model fits.

This also explains the sizes in [Dense and Mixture of Experts models](dense-vs-moe-models.md): the 18 GB and 23 GB figures there fit roughly 5 bits per weight, which matches Q4_K_M at 4.9 bits.

## Fewer bits, or a smaller model?

Halving the bits halves the memory, which sounds like throwing away half the information. So why not simply train a model with half the parameters at full precision? Both end up the same size.

They do not behave the same way:

- A model with **half the parameters** is much less intelligent.
- A model with **half the precision** loses only a little intelligence.

The lecture's explanation is one word: **empirical**. It means that it works this way in practice and nobody fully knows why. It is a legitimate answer, and the lecture suggests remembering it in case a data scientist asks.

```mermaid
flowchart TD
    S["Need a model half the size"] --> P["Fewer parameters<br/>train a smaller model"]
    S --> Q["Lower precision<br/>quantize the same model"]
    P --> P1["Much less intelligent"]
    Q --> Q1["Slightly less intelligent<br/>and faster"]
```

## What you gain and what you lose

**Speed.** Llama 3.1 8B in llama.cpp, from the slide:

| Precision | Tokens per second | Compared with 16 bits (my arithmetic) |
| --- | --- | --- |
| 16 bits | 29 | 1.0x |
| Q8_0 | 51 | about 1.8x |
| Q4_K_M | 72 | about 2.5x |

A common reason is that writing each token means reading all the active weights from memory, so fewer bytes to read means faster tokens. The slide only shows the speeds, and this reason is my own explanation.

**Quality.** Measured on Llama 3.1, as a share of the original (16-bit) score. The slide cites Kurtic et al., a study of 500,000 evaluations (arXiv 2411.02355):

| Precision | Average score kept | Coding score kept |
| --- | --- | --- |
| 8 bits | 99.75% | 99.9% |
| 4 bits (Q4_K_M) | 99.36% | 98.9% |

The lecture's rule of thumb:

- **16 to 8 bits:** you hardly notice. The drop can be as small as 1%, so this is a great trade.
- **Down to 4 bits:** the benchmarks barely move, but in real use you *feel* it. Used as a coding agent, a 4-bit model starts to feel like something different.
- **Experiment on your own task.** Published benchmark scores often show almost no effect, but the lecture's experience is that you do feel it, especially at 4 bits.

## Common precisions

| Name | Bits | Where you see it |
| --- | --- | --- |
| BF16 | 16 | What labs publish |
| FP8 | 8 | Most providers (companies that serve models through an API) |
| Q8_0 | 8.5 | A near-lossless GGUF |
| Q4_K_M | 4.9 | Ollama's default |
| NVFP4 | 4.5 | NVIDIA's 4-bit float |
| MXFP4 | 4.25 | gpt-oss and Kimi K3 |

Two things to notice:

- **Bits per weight can have decimals.** Q8_0 is called "8-bit" but counts as 8.5. The extra is the storage for a scale value that goes with each block of weights. The slide shows the 8.5 figure and the block size of 32 for `_0`, and the link between the two is my own working-out.
- **There is more than one way to go down to 4 bits.** You can think of "4-bit" as a family: Q4_K_M, NVFP4 and MXFP4 round the weights using different rules. It is not simply chopping off bits. The rules decide where to keep a little more detail and where to keep a little less. The packing names for GGUF files are explained in [Model file formats and how to read model names](model-formats-and-names.md).

## Quantization-aware training (QAT)

Normally you train a model at full precision and round it afterwards (**post-training quantization**). With **quantization-aware training**, the rounding to 4 bits is **simulated during training**, so the model learns to cope with it. A QAT model loses less quality than a model rounded after training, at the same number of bits. Google published a QAT version of Gemma 4 for this reason, and you will see `qat` in some model names.

```mermaid
flowchart LR
    subgraph PTQ["Round after training"]
        A1["Train at 16 bits"] --> A2["Round to 4 bits"] --> A3["Some quality lost"]
    end
    subgraph QAT["Quantization-aware training"]
        B1["Train while simulating<br/>4-bit rounding"] --> B2["Round to 4 bits"] --> B3["Less quality lost"]
    end
```

## Common pitfalls

- **Smaller is not free.** Even at 8 bits there is a small loss, and at 4 bits it can show up in demanding work such as coding. Test on your own task.
- **Benchmarks can understate the loss.** The lecture notes that online sources show almost no effect on some benchmarks, while real use shows more.
- **The formula covers weights only.** Add room for the context, and for the runtime's own overhead.
- **Quantization is not the same as picking fewer active parameters.** A mixture of experts model uses fewer parameters per token. Quantization uses fewer bits per parameter. They stack: an MoE model can also be quantized.
- **Names mean different things in different places.** The same "4-bit" label can hide different schemes. Check the exact name.

## Vocabulary

| Term | Meaning |
| --- | --- |
| Parameter / weight | One number in the model. |
| Precision | How many bits each weight uses, and so how many distinct values it can take. |
| Quantization | Storing weights with fewer bits to save memory and gain speed. |
| 16-bit (BF16) | The full precision labs usually publish. 2 bytes per weight. |
| Empirical | The lecture's word for "it works in practice, and we do not fully know why". |
| Post-training quantization | Rounding a finished model to fewer bits. |
| Quantization-aware training (QAT) | Training with the rounding simulated, so the model copes better with it. |
| Context | The text the model is working on. It needs memory on top of the weights. |

## Related

- [Model file formats and how to read model names](model-formats-and-names.md): the formats (safetensors, GGUF, MLX) and the labels such as Q4_K_M in model names.
- [Dense and Mixture of Experts models](dense-vs-moe-models.md): the other main way a model gets smaller or faster.
- [The LLM labs landscape](llm-labs-landscape.md): the open-weight models you would quantize and run yourself.
