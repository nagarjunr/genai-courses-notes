# Model File Formats and How to Read Model Names

Open-weight models come as files in a few common formats, and their names pack in a lot of information: size, active parameters, tuning and quantization. This note helps you recognize what you are looking at. You do not need to memorize any of it. It is a reference for when you pick a model to run. The idea behind the quantization labels is in [Quantization](quantization.md).

## Three file formats

| Format | Made by | What it is | Read by | Example names |
| --- | --- | --- | --- | --- |
| **safetensors** | Hugging Face | The format most labs use to publish BF16 or FP8 weights. | vLLM, SGLang, Hugging Face Transformers | `Qwen/Qwen3.5-27B-FP8` |
| **GGUF** | The llama.cpp team | One file holding the weights, the tokenizer and the chat template. | llama.cpp, Ollama, LM Studio | `Qwen3.5-27B-Q4_K_M.gguf`, `qwen3.5:27b` |
| **MLX** | Apple | Safetensors files in the layout that Apple's MLX library expects. | mlx-lm, LM Studio, Ollama (on a Mac) | `mlx-community/Qwen3.5-27B-4bit`, `qwen3.5:27b-mlx` |

```mermaid
flowchart TD
    L["Lab publishes weights<br/>BF16 or FP8"] --> S["safetensors<br/>Hugging Face"]
    S --> V["Servers and libraries<br/>vLLM, SGLang, Transformers"]
    S --> G["GGUF<br/>one file, quantized"]
    S --> M["MLX<br/>for Apple Silicon"]
    G --> GT["llama.cpp, Ollama, LM Studio"]
    M --> MT["mlx-lm, LM Studio, Ollama on a Mac"]
```

The arrows from safetensors to GGUF and MLX show how the formats relate in practice: labs publish the full-precision weights, and others convert them into the formats used by local tools. That flow is my summary, and the slide just lists the formats and the tools that read them.

Two words in the GGUF row need explaining:

- **Tokenizer:** the part that splits text into the tokens a model reads and writes.
- **Chat template:** the layout that organizes the system, user and assistant messages so the model responds correctly.

Putting everything into one file is what makes GGUF easy to share and run. GGUF was designed for Meta's Llama models, and it now supports essentially all models.

## How GGUF packs the weights

A GGUF file name ends with a code such as `Q4_K_M`. The code says how the weights were quantized and packed. The main types from the course:

| Type | Bits | How the weights are packed |
| --- | --- | --- |
| Q8_0 | 8.5 | The original 8-bit scheme, close to lossless. |
| Q6_K | 6.6 | A 6-bit k-quant, almost as good as Q8_0. |
| Q5_K_M | 5.7 | A 5-bit k-quant with the medium mix. |
| Q4_K_M | 4.9 | A 4-bit k-quant with key tensors at 6 bits. The default in Ollama. |
| Q4_0 | 4.6 | The original 4-bit scheme, now outdated. |
| IQ4_XS | 4.3 | A 4-bit i-quant tuned on sample text. |
| Q2_K | 3.2 | A 2-bit k-quant that loses a lot of quality. |

How to read a code:

| Part | Meaning |
| --- | --- |
| `Q4` | About 4 bits for most of the weights. |
| `_0` | The original scheme: one scale for each block of 32 weights. |
| `K` | k-quants: a scale for each block of 32, inside blocks of 256. |
| `S`, `M`, `L` | Small, medium or large: how many sensitive tensors get more bits. |
| `IQ` | i-quants, which use sample text to find the weights that matter most. |

A **scale** is a number stored with each block of weights so that the small integers can be turned back into realistic values. A **tensor** is a block of weights, such as one layer's matrix.

Reading `Q4_K_M`: about 4 bits, using the k-quant packing, with the medium mix. Because some tensors get extra bits, the average works out to about **4.9 bits per weight**, not exactly 4.

Within a group, more bits means a bigger file and higher quality, and fewer bits means a smaller and faster file with more loss. The lecture's advice is that you only need these names when you run experiments to find what works best. The way to pick one is to try a few.

## Reading a model's name

Names usually tell you the parameter count, how many are active, the tuning, and the quantization. There is **no standard**, so a provider can invent any label.

```mermaid
flowchart LR
    N["gemma-4-26b-a4b-it"] --> A["gemma-4<br/>family"]
    N --> B["26b<br/>total size"]
    N --> C["a4b<br/>active per token"]
    N --> D["it<br/>instruction tuned"]
```

| Name | Reads as |
| --- | --- |
| `nemotron-3-ultra-550b-a55b` | NVIDIA Nemotron 3 Ultra: 550B in total, 55B active per token. |
| `gemma-4-26b-a4b-it` | Google Gemma 4: 26B in total, 4B active, instruction tuned (`it`) for chat. |
| `gemma4:e4b-it-qat` | Gemma 4 in Ollama: 4B effective parameters, quantization-aware trained. |
| `qwen3.5:4b-q4_K_M` | Qwen 3.5 with 4B parameters, quantized to 4 bits in the K_M format of llama.cpp. |
| `google/gemma-4-31b-it:free` | On OpenRouter the maker comes first. `:free` is the free variant, with daily limits. |

The parts, by kind:

| Kind | Examples | Tells you |
| --- | --- | --- |
| Total size | `550b`, `26b`, `31b` | How many parameters the whole model has. This sets the memory needed. |
| Active per token | `a55b`, `a4b` | Parameters used per token in a mixture of experts model. See [Dense and Mixture of Experts models](dense-vs-moe-models.md). |
| Tuning and variant | `it`, `e4b`, `ultra`, `:free` | How the model was trained or offered. |
| Quantization | `q4_K_M`, `qat` | How the weights were compressed. See [Quantization](quantization.md). |

Some terms that appear in names:

- **`it` (instruction tuned):** trained to follow instructions and chat. This is the version you normally want for a chat or an agent.
- **`e4b` (effective 4 billion):** a Gemma 4 trick where the model does not use all of its parameters, so it runs faster. It is a bit like a mixture of experts, but it is a different technique specific to Gemma 4, as far as the lecturer knows.
- **`qat`:** quantization-aware trained, so the model was designed to be quantized.
- **`:free` on OpenRouter:** no charge, but with daily limits.

## Common pitfalls

- **No naming standard.** Each provider chooses its own letters, such as Google's `e`. When a label is unfamiliar, check the model's page instead of guessing.
- **The same model has many files.** One model can appear as safetensors, several GGUF packings and an MLX version. Match the format to the tool you use.
- **Different tools use different names.** Ollama's `qwen3.5:27b` and the Hugging Face `Qwen/Qwen3.5-27B-FP8` are different packagings of related models.
- **Do not memorize the codes.** Keep this note as a lookup, and choose by experimenting.

## Vocabulary

| Term | Meaning |
| --- | --- |
| safetensors | Hugging Face's format for publishing weights, used by most labs. |
| GGUF | The llama.cpp format: weights, tokenizer and chat template in one file. |
| MLX | Apple's machine learning library, with its own layout of the weights, for Apple Silicon. |
| llama.cpp | A program for running models quickly on ordinary hardware. Ollama and LM Studio build on it. |
| Tokenizer | Splits text into tokens. |
| Chat template | The layout of system, user and assistant messages for a model. |
| k-quant / i-quant | GGUF packing methods. i-quants use sample text to find the weights that matter most. |
| Instruction tuned (`it`) | Trained to follow instructions and chat. |
| Effective parameters (`e`) | Gemma's label for the smaller number of parameters actually used. |

## Related

- [Distillation and model variants](distillation.md): the Ollama tags that carry these labels.
- [Running LLMs on your own machine](running-llms-locally.md): the tools that read these formats.
- [Quantization](quantization.md): why fewer bits works, and what you lose.
- [Dense and Mixture of Experts models](dense-vs-moe-models.md): the meaning of `a4b` and `a55b` in names.
- [The LLM labs landscape](llm-labs-landscape.md): the labs behind these model families.
