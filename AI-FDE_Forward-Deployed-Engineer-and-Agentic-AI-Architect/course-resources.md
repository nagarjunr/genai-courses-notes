# Course Resources and Further Reading

A map of the links on the course's resource page, grouped by the note they support. Use it to find the original source for a topic, or the official docs when a note says "check the docs".

Source: the course resources post at `edwarddonner.com/2026/10/14/ai-fde-the-forward-deployed-engineer-agentic-ai-architect/`. The page is organised by day. Here the links are regrouped by topic, and only Week 1 is listed in detail because those are the notes written so far. Weeks 2 and 3 are summarised at the end.

## Course material

| Resource | Link |
| --- | --- |
| Course repo (called `undercover`) | https://github.com/ed-donner/undercover |
| Setup instructions (Windows and Mac) | https://github.com/ed-donner/undercover/blob/main/setup/INSTRUCTIONS.md |
| Labs folder (free-model versions end in `free`) | https://github.com/ed-donner/undercover/tree/main/labs |
| Slides | https://drive.google.com/drive/folders/1NQAs5rZOcgYquF74Bvt3HlpjheCSjJ6q |
| Day 1 Colab (the maze agent) | https://colab.research.google.com/drive/1tyDDXRnhdZll3dLpwuo_r3viQL4FzUwo |
| Complete curriculum | https://edwarddonner.com/curriculum/ |
| Digital twin that answers course questions | https://edwarddonner.com/avatar/ |
| Proficient AI Engineer directory | https://proficientaiengineer.com |

**How the repo is organised.** Each lab day has two git branches, named `weekXdayY-start` and `weekXdayY-end`. Check out `start` to begin and `end` to compare with a working solution. Use `git stash` to park your own changes when switching.

## Costs the course expects

- About **$10** of OpenRouter credit for the API spend. **$20 or more** if you also deploy production infrastructure in Week 3.
- Coding agent: Claude Code (Pro plan or API credit) or **OpenCode Zen** (free).
- Cloud: AWS (needs a card) or Render (free tier).
- OpenRouter free models are limited to **50 requests a day**, rising to **1,000 a day** after you have added $10 of credit. Limits: https://openrouter.ai/docs/api_reference/limits

See [Token pricing and unit economics](token-pricing-and-unit-economics.md) and [OpenRouter and choosing your provider](openrouter-providers.md).

## Week 1 reading, by topic

### The FDE role and agents

| Topic | Link | Note |
| --- | --- | --- |
| Building Effective Agents (Anthropic) | https://www.anthropic.com/engineering/building-effective-agents | [The agent loop](agent-loop.md) |
| LangChain agents docs | https://docs.langchain.com/oss/python/langchain/agents | [`create_agent`](langchain-create-agent.md) |
| Structured outputs on OpenRouter | https://openrouter.ai/docs/guides/features/structured-outputs | [OpenRouter](openrouter-providers.md) |
| Prompt caching on OpenRouter | https://openrouter.ai/docs/guides/best-practices/prompt-caching | [Token pricing](token-pricing-and-unit-economics.md) |
| OpenRouter privacy settings and terms | https://openrouter.ai/settings/privacy, https://openrouter.ai/terms | [OpenRouter](openrouter-providers.md) |

### Benchmarks

| Topic | Link | Note |
| --- | --- | --- |
| Artificial Analysis | https://artificialanalysis.ai | [Reading AI benchmarks](reading-ai-benchmarks.md) |
| METR time horizons | https://metr.org/time-horizons | [Reading AI benchmarks](reading-ai-benchmarks.md) |
| The Jev model on OpenRouter | https://openrouter.ai/typesafe/jev-1.13 | [Jev decision models](jev-decision-models.md) |

### Coding agents and the ADLC

| Topic | Link | Note |
| --- | --- | --- |
| Karpathy posts on coding with agents | https://x.com/karpathy/status/1886192184808149383, https://x.com/karpathy/status/2004607146781278521 | [Be the boss](coding-agents-be-the-boss.md) |
| OpenCode and OpenCode Zen | https://opencode.ai, https://opencode.ai/zen | [Be the boss](coding-agents-be-the-boss.md) |
| Pi (another coding agent) | https://pi.dev | [Be the boss](coding-agents-be-the-boss.md) |
| Claude Code docs: memory, permission modes, MCP | https://code.claude.com/docs/en/memory, `/permission-modes`, `/mcp` | [Be the boss](coding-agents-be-the-boss.md), [MCP and skills](mcp-and-skills.md) |
| `AGENTS.md` convention | https://agents.md | [Be the boss](coding-agents-be-the-boss.md) |
| Model Context Protocol | https://modelcontextprotocol.io | [MCP and skills](mcp-and-skills.md) |
| Playwright MCP | https://github.com/microsoft/playwright-mcp | [MCP and skills](mcp-and-skills.md) |
| GitHub Spec Kit (spec-driven development) | https://github.com/github/spec-kit | [ADLC and the project brief](adlc-and-the-project-brief.md) |
| Course ADLC video | https://www.youtube.com/watch?v=ut-ZwrpPb0U | [ADLC and the project brief](adlc-and-the-project-brief.md) |
| Bench repo | https://github.com/ed-donner/bench | not covered |

### Open-weight models, local running and providers

| Topic | Link | Note |
| --- | --- | --- |
| Parameters video playlist | https://www.youtube.com/playlist?list=PLWHe-9GP9SMMdl6SLaovUQF2abiLGbMjs | [Dense and MoE](dense-vs-moe-models.md) |
| Ollama, LM Studio | https://ollama.com, https://lmstudio.ai | [Running LLMs locally](running-llms-locally.md) |
| vLLM | https://docs.vllm.ai | [Inference server options](inference-server-options.md) |
| llmfit (will a model fit my machine?) | https://github.com/AlexsJones/llmfit | [Running LLMs locally](running-llms-locally.md) |
| Runpod (rented GPUs) | https://www.runpod.io | [Inference server options](inference-server-options.md) |
| OpenRouter provider selection | https://openrouter.ai/docs/guides/routing/provider-selection | [OpenRouter](openrouter-providers.md) |
| OpenRouter bring your own key | https://openrouter.ai/docs/guides/overview/auth/byok | [OpenRouter](openrouter-providers.md) |
| Bedrock data protection | https://docs.aws.amazon.com/bedrock/latest/userguide/data-protection.html | not covered |

### Harness engineering

| Topic | Link | Note |
| --- | --- | --- |
| Context engineering (Philipp Schmid) | https://www.philschmid.de/context-engineering | [Harness engineering](harness-engineering.md) |
| My AI adoption journey (Mitchell Hashimoto) | https://mitchellh.com/writing/my-ai-adoption-journey | [Harness engineering](harness-engineering.md) |
| Harness engineering (OpenAI) | https://openai.com/index/harness-engineering/ | [Harness engineering](harness-engineering.md) |
| The anatomy of an agent harness (LangChain) | https://www.langchain.com/blog/the-anatomy-of-an-agent-harness | [Harness engineering](harness-engineering.md) |
| Claude Agent SDK | https://code.claude.com/docs/en/agent-sdk/overview | [Ready-made harnesses](claude-agent-sdk-and-deep-agents.md) |
| Deep Agents | https://docs.langchain.com/oss/python/deepagents/overview | [Ready-made harnesses](claude-agent-sdk-and-deep-agents.md) |
| LangGraph recursion limit | https://docs.langchain.com/oss/python/langgraph/graph-api#recursion-limit | not covered |

## Weeks 2 and 3 (not yet in the notes)

The resource page shows what the rest of the course covers. These will get notes when the lectures are added.

| Week | Topics |
| --- | --- |
| 2: Become an AI architect | Architecture, evals and observability (Langfuse, precision and recall, Cohen's kappa); agentic RAG, MCP and memory (Qdrant MCP, A2A); durable state and human in the loop (LangGraph persistence and interrupts, Supabase); agent teams, swarms and fleets; self-improvement and recursive self-improvement (Karpathy `autoresearch`). |
| 3: Become an AI FDE | AI solutions architecture (ADLC from LangChain and Microsoft, RICE prioritisation, EU AI Act, AWS AgentCore); security and guardrails (the "lethal trifecta", API gateways, LiteLLM, Cedar policies); the enterprise context layer and memory (Mem0); production deployment (AgentCore Runtime and CLI, CDK); capstone. |

## Common pitfalls

- **The page is edited over time.** It lists corrections ("edits") to lectures, such as a job-ad statistic and the MCP scope defaults. When a note and a lecture disagree, check the page for an edit.
- **Links rot.** Some of these are blog posts and docs that move. The note is the durable explanation, the link is the source.
- **Retrieved by tool, not by hand.** This note was built from an automatic summary of the page, so open a link before relying on its exact address.

## Related

- [AI FDE README](README.md): the index of all notes and the course roadmap.
- [Best practices for an AI FDE or architect](best-practices.md): the consolidated checklist.
