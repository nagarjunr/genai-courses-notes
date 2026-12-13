# OpenRouter and Choosing Your Provider

OpenRouter gives you one API key and one bill for hundreds of models, but it does not run the models itself. It forwards each request to one of many **providers** behind it. The same model can be served by dozens of providers, and they differ in precision, features and price. So the same call can behave differently from one day to the next unless you control which providers are used. This note covers the risks, how to pin providers, and when to go direct to a provider instead.

## What OpenRouter is, and what it is not

OpenRouter is a router in front of providers. You send a request in the OpenAI-compatible format, and it decides which provider serves it. This is the third kind of "router" from [Dense and Mixture of Experts models](dense-vs-moe-models.md): it routes requests between providers, not tokens inside a model.

```mermaid
flowchart LR
    A["Your code<br/>one API key"] --> O["OpenRouter"]
    O --> P1["Provider A<br/>fp8"]
    O --> P2["Provider B<br/>fp4"]
    O --> P3["Provider C<br/>bf16"]
    O --> P4["... dozens more"]
```

It is very convenient: top up once and reach all sorts of models. The catch is that **the model name alone does not tell you what you get**.

## The traps

The course slide shows how many providers sit behind two open-weight models:

| Model | Providers | Precisions | Input price per million tokens |
| --- | --- | --- | --- |
| GLM 5.3 Flash | 33 | fp4, nvfp4, fp8 | $0.045 to $0.55 |
| Kimi K3 | 19 | fp4, mxfp4, fp8, bf16 | $1.00 to $4.50 |

What can differ between providers behind the same model:

- **Precision.** Different providers use different [quantization](quantization.md), so you may get slightly different answers each time. This can add instability.
- **Features.** Some providers do not support **structured outputs** (replies in a fixed format such as JSON). Code that works one day can fail the next because the request was routed to a provider without that feature. Some providers also ignore settings you pass in.
- **Price.** The cost per token varies, as the table shows (the cheapest GLM provider is about twelve times cheaper than the most expensive).
- **Limits.** For example, the maximum number of output tokens can differ.
- **Reliability.** A provider can be down or slow.

### The cost can move either way

In the course's test of 20 calls per model:

| Model | What happened |
| --- | --- |
| Kimi K3 | Cost **less** than its list price. 13 of the 20 calls went to a cheaper provider serving it at fp4. |
| DeepSeek V4.1 Flash | Cost **three times** its list price. The calls went to more expensive providers than the $0.035 one that sets the list price. |

So the list price is not a promise. OpenRouter chooses the provider, and the result depends on where your calls happen to land. The lecture's point is that there is real uncertainty. The cheaper Kimi result was luck, and the same luck can run the other way.

## Pin your providers

The remedy is to tell OpenRouter which providers it may use. With the OpenAI Python client you pass this in `extra_body`:

```python
client.chat.completions.create(
    model=MODEL,
    messages=messages,
    extra_body={"provider": {
        "order": ["parasail", "baseten"],
        "quantizations": ["fp8"],
        "allow_fallbacks": False,
        "require_parameters": True,
    }},
)
```

| Setting | What it does |
| --- | --- |
| `order` | The providers to try, in this order. |
| `quantizations` | Only use providers serving the model at these precisions. |
| `allow_fallbacks` | When `False`, OpenRouter may not move to a provider outside your list if these are unavailable. |
| `require_parameters` | When `True`, only use providers that support every parameter in the request, such as structured outputs. |

The names `parasail` and `baseten` are examples from the slide, not a recommendation.

```mermaid
flowchart TD
    R["Request"] --> F{"Provider in your list,<br/>right precision,<br/>supports your parameters?"}
    F -- "Yes, first in order" --> P1["Provider 1"]
    F -- "Down or failing" --> P2["Provider 2"]
    F -- "None available" --> E["Error returned to you<br/>no silent fallback"]
```

### Do not pin to just one

The lecture's advice is to **list a few providers, not exactly one**. With one provider, you have no fallback when it is down or unreliable. With a short ordered list of providers you have tested, a failure moves to the next trusted one, and `allow_fallbacks: False` stops OpenRouter from quietly choosing an untested provider.

## Going direct to a provider

You can skip OpenRouter and make an account with a provider. Many offer an OpenAI-compatible API, so only the base URL and key change:

```python
from openai import OpenAI

client = OpenAI(base_url="https://api.cerebras.ai/v1")
client.chat.completions.create(model="qwen-3.8-27b", messages=messages)
```

The slide's example is **Cerebras**, which serves Qwen 3.8 27B at about 1,850 tokens a second. It is known for very fast inference on its own custom chips, and it charges more for that speed.

| | Through OpenRouter | Direct to a provider |
| --- | --- | --- |
| Setup | One key and one top-up for many models | One account per provider |
| Provider choice | OpenRouter picks unless you pin | You know exactly who serves you |
| Fallback | Built in | **Yours to build**: if the provider is down or overloaded, you must reroute |
| Fee | 5.5% on card top-ups | None |
| Speed options | Whatever providers offer | Specialist providers such as Cerebras |

The lecturer hit this himself: Cerebras was sometimes down or returned an overloaded error, and without OpenRouter the rerouting is your job.

There is a middle path. You can **bring your own provider key** into OpenRouter. The lecture says you then get the routing service for free. You pay OpenRouter's 5.5% only when you use its own key and billing.

## Best practices for an AI FDE or architect

- **Treat the provider as part of your configuration.** The same model name can mean different precision, features and price depending on the provider. Record which providers you tested, as you would pin a library version.
- **Test with your real prompt, then pin.** Try a few providers on your own task, keep only the ones that pass on quality, stability and price, and list only those.
- **Keep a short ordered list, not one provider.** You need a fallback, but only among providers you have vetted.
- **Set `require_parameters` when you depend on a feature,** such as structured outputs. Otherwise a routing change can break working code without any code change on your side.
- **Fix the precision** with `quantizations` when quality is sensitive to it.
- **Do not trust list prices.** Budget from measured cost on a realistic test run, since routing can move the real cost well above or below the list.
- **Plan for production.** At some point it makes sense to open a direct account, for speed, control or to avoid the fee. Decide who owns the fallback logic when you do.
- **Check for compliance and privacy.** Your data goes to whichever provider serves the call, so a pinned list also makes it easier to say where it went. This point is my own addition, and the lecture does not mention it.

## Common pitfalls

- **Same name does not mean same behavior.** Two providers' versions of one model can answer differently.
- **Silent changes.** A routing change can break working code with no change on your side.
- **A cheap list price hides a spread.** The range across providers can be more than tenfold.
- **Pinning to one provider removes your safety net.**
- **Direct is not free of work.** You gain control and lose the built-in fallback.

## Vocabulary

| Term | Meaning |
| --- | --- |
| Provider | A company that runs a model and serves it through an API. |
| OpenRouter | A service that routes your request to one of many providers behind one API key. |
| Pinning | Restricting which providers OpenRouter may use. |
| Fallback | Moving to another provider when the first fails. |
| Structured outputs | Replies in a fixed format such as JSON. Not every provider supports them. |
| `extra_body` | The OpenAI client's way to send extra fields that the standard API does not define. |
| Bring your own key | Entering a provider's key into OpenRouter so it only does the routing. |
| Cerebras | A provider known for very fast inference on its own chips. |

## Related

- [Token pricing and unit economics](token-pricing-and-unit-economics.md): what you are paying for, and how to measure cost per task.
- [Quantization](quantization.md): why providers' precisions differ and what that costs in quality.
- [Running LLMs on your own machine](running-llms-locally.md): the alternative of not using a provider at all.
- [Dense and Mixture of Experts models](dense-vs-moe-models.md): the other kind of "router".
