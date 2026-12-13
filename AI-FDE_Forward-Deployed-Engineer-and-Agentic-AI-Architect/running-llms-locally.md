# Running LLMs on Your Own Machine

You can run an open-weight model yourself, on a laptop for personal use or on a server for many users. This note covers the tools (Ollama, LM Studio, llama.cpp, mlx-lm, vLLM, SGLang), the OpenAI-compatible API that makes them easy to swap in, how to tell what model size fits your memory, and why memory bandwidth matters as much as memory size. Hardware options and prices are in [Choosing hardware for an inference server](inference-server-options.md).

## The tools

The tools fall into three layers: apps for one person, engines that do the calculation under the hood, and servers for many users.

| Layer | Tool | What it is | Runs on |
| --- | --- | --- | --- |
| **For one person** | **Ollama** | Open-source command line and desktop app. Probably the most popular. | Mac, PC, Linux |
| | **LM Studio** | A free, closed-source desktop app. | Mac, PC, Linux |
| **Under the hood** | **llama.cpp** | The original C/C++ engine inside both apps. | CPU and any GPU |
| | **mlx-lm** | Apple's own engine for Macs. | Apple Silicon only |
| **For many users** | **vLLM** | The standard for serving many users. | NVIDIA and AMD GPUs |
| | **SGLang** | vLLM's main rival for serving at scale. | NVIDIA and AMD GPUs |

```mermaid
flowchart TD
    C["Your code or chat window"] --> API["OpenAI-compatible API"]
    API --> O["Ollama or LM Studio<br/>for one person"]
    API --> V["vLLM or SGLang<br/>for many users"]
    O --> E1["llama.cpp<br/>CPU and any GPU"]
    O --> E2["mlx-lm<br/>Apple Silicon only"]
    V --> G["NVIDIA or AMD GPUs"]
```

- **For one person:** Ollama and LM Studio do much the same thing. You can use the small interface they provide, or call them through an API. The practical difference on the slide is licensing: Ollama is open source, and LM Studio is free but closed source.
- **Under the hood:** these apps wrap an engine that does the actual calculation. llama.cpp is the original one. Ollama's name nods to it, and llama.cpp itself was first built for Meta's Llama models. The lecturer believes Ollama has since moved to its own similar C++ library, while the slide still lists llama.cpp as the engine inside both apps. On a Mac both apps also use Apple's **mlx-lm**, which runs models efficiently on Apple Silicon.
- **For many users:** vLLM is the usual choice for production, and SGLang is its main rival. Both run on NVIDIA and AMD GPUs, so neither runs on a Mac out of the box. The slide notes that vLLM runs on a Mac only through the community **vllm-metal** plugin, which the lecturer has not tried. In the course exercise you rent another machine to run vLLM.

All of them are usually accessed through an OpenAI-compatible API, as the next section shows.

## Call them like OpenAI

These tools typically offer an API that matches OpenAI's. So code written for OpenAI works with a local model by changing where it points. This is the usual way to use them.

```python
from openai import OpenAI

# Hosted model
client = OpenAI()

# The same code against Ollama on your own machine
client = OpenAI(base_url="http://localhost:11434/v1", api_key="ollama")

response = client.chat.completions.create(
    model="qwen3.5:4b",
    messages=[{"role": "user", "content": "Say hello"}],
)
print(response.choices[0].message.content)
```

The port (11434 for Ollama) and the placeholder key are standard defaults from my own knowledge, and the lecture does not show them. LM Studio and vLLM use other ports, so check each tool's documentation. The model name is an Ollama tag, as explained in [Distillation and model variants](distillation.md).

This also means the [agent loop](agent-loop.md) and [tool calling](tool-calling.md) code from the earlier notes can run on a local model without changes, as long as the model supports tool calling.

### Structured output from a local model

Besides the OpenAI-compatible API, Ollama has its own Python client. To get a reply in a fixed shape, pass your Pydantic model's JSON schema as the `format`, then validate the reply with the same model. The course lab uses this pattern. The code below is my generic version, so check the option names against the Ollama client version you have installed.

```python
import ollama
from pydantic import BaseModel


class TicketDecision(BaseModel):
    rationale: str
    decision: str


ollama.pull("qwen3.5:4b")  # downloads the model if it is not already on your machine

response = ollama.chat(
    model="qwen3.5:4b",
    messages=messages,
    format=TicketDecision.model_json_schema(),   # ask for JSON in this shape
    think=False,                                 # turn thinking off where the model allows it
    options={"num_ctx": 8192},                   # leave headroom in the context window
)
decision = TicketDecision.model_validate_json(response.message.content)
```

Points the lecture makes about it:

- **Leave headroom in the context window,** even though your input is short. Some models cannot turn thinking off and will reason anyway, and that reasoning needs room.
- **The first call is slow** because the model has to load into memory. Later calls are quicker while it stays loaded.
- **Check your disk and RAM before pulling.** One of the course's models is a download of almost 10 GB, and it needs roughly 16 GB of RAM to run. If a model does not fit, use a smaller one.

## What size of model fits?

A frequent question is what size of model your machine can hold. It depends on the memory:

- On a **Windows or Linux box**, look at the **VRAM**, the memory on the graphics card (GPU).
- On a **Mac**, look at the **unified memory**, one pool shared by the CPU and GPU.

The course slide lists what fits for a **4-bit** model, with each file size from the formula in [Quantization](quantization.md):

| Memory | Models that fit (file size) |
| --- | --- |
| 8 GB laptop | Qwen 3.5 4B (3.4 GB) or Gemma 4 E2B QAT (4.3 GB) |
| 16 GB | Gemma 4 E4B (9.6 GB) or Qwen 3.5 9B (6.6 GB) |
| 32 GB | Qwen 3.5 27B (17 GB) or Gemma 4 26B A4B (19 GB) |
| 128 GB | Qwen 3.5 122B A10B (81 GB) or Nemotron 3 Super (87 GB) |
| 256 GB | Qwen 3.5 397B A17B (214 GB) |
| Data center | DeepSeek V4.1 Flash (510 GB) or Kimi K3 (1.5 TB) |

Each model is smaller than the memory listed beside it, and the gap is your working room: the context, the operating system and other programs. The gap varies a lot. A 17 GB model in 32 GB has plenty of room, while 214 GB in 256 GB has much less, so a long context could be a squeeze. The same table shows why frontier-level models such as DeepSeek V4.1 Flash and Kimi K3 are not realistic on consumer hardware: they belong in data centers.

### llmfit: let a tool tell you

`llmfit` is a command-line tool that ranks models by how well they run on your computer. It also works the other way: if you want one particular model, it tells you what hardware you would need.

```bash
uv tool install llmfit
llmfit
```

It shows your GPU and memory, then a list of models sorted best first. For each model you see the parameter count, a score for how well it runs on your machine, the expected tokens per second, and a fit rating (the lecture showed "perfect" and then "good" further down the list).

## Memory size is not the only factor

People focus on GPU memory, but three other things set the speed:

1. **Memory bandwidth:** how quickly the chip can load the weights from memory. Machines with more bandwidth reach a much higher top speed for generating tokens.
2. **Active parameters:** [Mixture of Experts](dense-vs-moe-models.md) models use fewer parameters per token, so they are faster across the board.
3. **Compute:** the raw calculation speed matters too. NVIDIA cards are often faster than a Mac.

```mermaid
flowchart LR
    M["Memory size"] --> W["Which model fits"]
    B["Memory bandwidth"] --> S["Tokens per second"]
    A["Active parameters<br/>MoE"] --> S
    C["Compute<br/>NVIDIA often faster than a Mac"] --> S
```

Memory size decides whether the model fits at all. The other three decide how fast it runs once it does.

## Common pitfalls

- **The API compatibility is the point.** Use it so you can switch between local and hosted models by changing the URL and model name.
- **Different tools, different model names.** An Ollama tag such as `qwen3.5:4b` is not the same string as a Hugging Face name. See [Model file formats and how to read model names](model-formats-and-names.md).
- **vLLM needs the right hardware.** It does not run on a Mac out of the box.
- **A fit is not a guarantee of speed.** A model can fit and still be slow if the bandwidth or compute is low.
- **Check the numbers you rely on.** The sizes in the table are for 4-bit models. Other precisions need different amounts of memory.

## Vocabulary

| Term | Meaning |
| --- | --- |
| Ollama / LM Studio | Programs for running models locally, with a small UI and an API. |
| vLLM | A server for running models in production on NVIDIA or AMD GPUs. |
| SGLang | vLLM's main rival for serving models at scale, on NVIDIA and AMD GPUs. |
| vllm-metal | A community plugin that lets vLLM run on a Mac. |
| llama.cpp | The C/C++ engine inside Ollama and LM Studio. It runs on CPUs and any GPU, and is the origin of GGUF. |
| mlx-lm | Apple's engine for running models on Apple Silicon. |
| OpenAI-compatible API | An API with the same shape as OpenAI's, so the same client code works. |
| VRAM | The memory on a graphics card. |
| Unified memory | One memory pool shared by the CPU and GPU, as on Apple Silicon Macs. |
| Memory bandwidth | How fast the chip can read from memory. |
| llmfit | A tool that ranks models by how well they run on your computer. |

## Related

- [Choosing hardware for an inference server](inference-server-options.md): what to buy or rent, and what it costs.
- [Quantization](quantization.md): where the sizes come from.
- [Distillation and model variants](distillation.md): the tags you pick between in Ollama.
- [Model file formats and how to read model names](model-formats-and-names.md): GGUF, MLX and the labels in model names.
- [The agent loop](agent-loop.md): code that works the same against a local model.
