# Course Resources and Further Reading

A map of the links on the course's resource page, by week and day. Use it to find the original source for a topic, or the official docs when a note says "check the docs".

Source: the course resources post at `edwarddonner.com/2026/10/14/ai-fde-the-forward-deployed-engineer-agentic-ai-architect/`. The page is organised by day. Links are listed by day for each week, with a Note column that points to the matching note once one exists.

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

## Week 1 links

All Week 1 links, by lecture day. The Note column is empty where there is no note yet.

### Day 1: Path to FDE

| Topic | Link | Note |
| --- | --- | --- |
| Maze exercise site | https://maze.edwarddonner.com | [The agent loop](agent-loop.md) |
| OpenRouter and API keys | https://openrouter.ai, https://openrouter.ai/settings/keys | [OpenRouter](openrouter-providers.md) |
| OpenRouter privacy settings | https://openrouter.ai/settings/privacy |  |
| OpenRouter free-model limits | https://openrouter.ai/docs/api_reference/limits |  |

### Day 2: Frontier LLMs and agents

| Topic | Link | Note |
| --- | --- | --- |
| Artificial Analysis | https://artificialanalysis.ai | [Reading AI benchmarks](reading-ai-benchmarks.md) |
| METR time horizons | https://metr.org/time-horizons | [Reading AI benchmarks](reading-ai-benchmarks.md) |
| Building Effective Agents (Anthropic) | https://www.anthropic.com/engineering/building-effective-agents | [The agent loop](agent-loop.md) |
| LangChain agents docs | https://docs.langchain.com/oss/python/langchain/agents | [`create_agent`](langchain-create-agent.md) |
| Structured outputs on OpenRouter | https://openrouter.ai/docs/guides/features/structured-outputs |  |
| Prompt caching on OpenRouter | https://openrouter.ai/docs/guides/best-practices/prompt-caching |  |
| Jev model page | https://openrouter.ai/typesafe/jev-1.13 | [Jev decision models](jev-decision-models.md) |
| Jev video | https://www.youtube.com/watch?v=kWtheXMA_mE | [Jev decision models](jev-decision-models.md) |
| OpenRouter terms | https://openrouter.ai/terms |  |
| Parameters video playlist | https://www.youtube.com/playlist?list=PLWHe-9GP9SMMdl6SLaovUQF2abiLGbMjs | [Dense and MoE](dense-vs-moe-models.md) |

### Day 3: Coding agents and the ADLC

| Topic | Link | Note |
| --- | --- | --- |
| Karpathy post 1 | https://x.com/karpathy/status/1886192184808149383 | [Be the boss](coding-agents-be-the-boss.md) |
| Karpathy post 2 | https://x.com/karpathy/status/2004607146781278521 | [Be the boss](coding-agents-be-the-boss.md) |
| OpenCode and OpenCode Zen | https://opencode.ai, https://opencode.ai/zen |  |
| OpenCode setup video | https://www.youtube.com/watch?v=Ef5zPm7U7So |  |
| Pi (another coding agent) | https://pi.dev |  |
| Claude Code memory docs | https://code.claude.com/docs/en/memory | [Be the boss](coding-agents-be-the-boss.md) |
| Claude Code permission modes | https://code.claude.com/docs/en/permission-modes | [Be the boss](coding-agents-be-the-boss.md) |
| Claude Code MCP docs | https://code.claude.com/docs/en/mcp | [MCP and skills](mcp-and-skills.md) |
| `AGENTS.md` convention | https://agents.md | [Be the boss](coding-agents-be-the-boss.md) |
| Playwright MCP | https://github.com/microsoft/playwright-mcp | [MCP and skills](mcp-and-skills.md) |
| Model Context Protocol | https://modelcontextprotocol.io | [MCP and skills](mcp-and-skills.md) |
| ADLC video | https://www.youtube.com/watch?v=ut-ZwrpPb0U | [ADLC and the project brief](adlc-and-the-project-brief.md) |
| GitHub Spec Kit | https://github.com/github/spec-kit | [ADLC and the project brief](adlc-and-the-project-brief.md) |
| Bench repo | https://github.com/ed-donner/bench |  |

### Day 4: Open-source, local, token cost

| Topic | Link | Note |
| --- | --- | --- |
| Parameters video playlist | https://www.youtube.com/playlist?list=PLWHe-9GP9SMMdl6SLaovUQF2abiLGbMjs | [Dense and MoE](dense-vs-moe-models.md) |
| Ollama | https://ollama.com | [Running LLMs locally](running-llms-locally.md) |
| LM Studio | https://lmstudio.ai | [Running LLMs locally](running-llms-locally.md) |
| vLLM | https://docs.vllm.ai | [Inference server options](inference-server-options.md) |
| llmfit (will a model fit my machine?) | https://github.com/AlexsJones/llmfit | [Running LLMs locally](running-llms-locally.md) |
| Runpod (rented GPUs) | https://www.runpod.io | [Inference server options](inference-server-options.md) |
| OpenRouter provider selection | https://openrouter.ai/docs/guides/routing/provider-selection | [OpenRouter](openrouter-providers.md) |
| OpenRouter FAQ | https://openrouter.ai/docs/faq |  |
| OpenRouter bring your own key | https://openrouter.ai/docs/guides/overview/auth/byok | [OpenRouter](openrouter-providers.md) |
| Bedrock data protection | https://docs.aws.amazon.com/bedrock/latest/userguide/data-protection.html |  |

### Day 5: Harness engineering

| Topic | Link | Note |
| --- | --- | --- |
| Context engineering (Philipp Schmid) | https://www.philschmid.de/context-engineering | [Harness engineering](harness-engineering.md) |
| My AI adoption journey (Mitchell Hashimoto) | https://mitchellh.com/writing/my-ai-adoption-journey | [Harness engineering](harness-engineering.md) |
| Harness engineering (OpenAI) | https://openai.com/index/harness-engineering/ | [Harness engineering](harness-engineering.md) |
| The anatomy of an agent harness (LangChain) | https://www.langchain.com/blog/the-anatomy-of-an-agent-harness | [Harness engineering](harness-engineering.md) |
| Claude Agent SDK | https://code.claude.com/docs/en/agent-sdk/overview | [Ready-made harnesses](claude-agent-sdk-and-deep-agents.md) |
| Deep Agents | https://docs.langchain.com/oss/python/deepagents/overview | [Ready-made harnesses](claude-agent-sdk-and-deep-agents.md) |
| Anthropic API keys | https://platform.claude.com/settings/keys |  |
| LangGraph recursion limit | https://docs.langchain.com/oss/python/langgraph/graph-api#recursion-limit |  |

## Weeks 2 and 3 links

No notes yet. The Note column stays empty and gets filled in as each lecture is added. Setup-only links (sign-ups, installs, pricing pages, free tiers) are left out.

## Week 2: Become an AI architect

### Day 1: Architecture, evals and observability

| Topic | Link | Note |
| --- | --- | --- |
| Langfuse with LangChain tracing | https://langfuse.com/integrations/frameworks/langchain | [Observability with Langfuse](observability-with-langfuse.md) |
| Langfuse experiments via SDK | https://langfuse.com/docs/evaluation/experiments/experiments-via-sdk | [Observability with Langfuse](observability-with-langfuse.md) |
| Precision and recall | https://en.wikipedia.org/wiki/Precision_and_recall | [Evaluating agents](evaluating-agents.md) |
| Cohen's kappa | https://en.wikipedia.org/wiki/Cohen%27s_kappa | [Evaluating agents](evaluating-agents.md) |

### Day 2: Agentic RAG, MCP and memory

| Topic | Link | Note |
| --- | --- | --- |
| Videos | https://www.youtube.com/watch?v=KdKqMfs-8gs, https://www.youtube.com/watch?v=UmGLirGbKTk, https://www.youtube.com/watch?v=XeEzJM1qOL4 |  |
| MCP architecture | https://modelcontextprotocol.io/docs/learn/architecture | [MCP architecture](mcp-architecture.md) |
| Qdrant MCP server | https://github.com/qdrant/mcp-server-qdrant | [MCP architecture](mcp-architecture.md) |
| LangChain MCP | https://docs.langchain.com/oss/python/langchain/mcp | [MCP architecture](mcp-architecture.md) |
| Context7 (docs for coding agents) | https://context7.com | [MCP architecture](mcp-architecture.md) |
| Glama MCP server directory | https://glama.ai/mcp/servers | [MCP architecture](mcp-architecture.md) |
| A2A (agent-to-agent protocol) | https://a2a-protocol.org |  |

### Day 3: Durable state and human in the loop

| Topic | Link | Note |
| --- | --- | --- |
| LangGraph overview, graph API, persistence, interrupts, time travel | https://docs.langchain.com/oss/python/langgraph/overview, https://docs.langchain.com/oss/python/langgraph/graph-api, https://docs.langchain.com/oss/python/langgraph/persistence, https://docs.langchain.com/oss/python/langgraph/interrupts, https://docs.langchain.com/oss/python/langgraph/use-time-travel | [Durable execution and LangGraph](durable-execution-and-langgraph.md) |
| Supabase MCP guide | https://supabase.com/docs/guides/getting-started/mcp | [Supabase: Postgres, agent state and sign-in](supabase-database-and-auth.md) |

### Day 4: Agent teams, swarms and fleet

| Topic | Link | Note |
| --- | --- | --- |
| Claude Code agent teams | https://code.claude.com/docs/en/agent-teams | [Agent teams, swarms and fleets](agent-teams-swarms-and-fleets.md) |
| Kimi Agent Swarm | https://www.kimi.com/blog/agent-swarm | [Agent teams, swarms and fleets](agent-teams-swarms-and-fleets.md) |
| LangSmith Fleet | https://www.langchain.com/langsmith/fleet | [Agent teams, swarms and fleets](agent-teams-swarms-and-fleets.md) |
| Langfuse scores via SDK | https://langfuse.com/docs/evaluation/evaluation-methods/scores-via-sdk | [Scaling with a LangGraph dispatcher](scaling-with-a-langgraph-dispatcher.md) |

### Day 5: Self-improvement and RSI

| Topic | Link | Note |
| --- | --- | --- |
| Karpathy autoresearch | https://github.com/karpathy/autoresearch | [Self-improving agents](self-improving-agents.md) |
| Supabase auth | https://supabase.com/docs/guides/auth | [Supabase: Postgres, agent state and sign-in](supabase-database-and-auth.md) |
| HumanInTheLoopMiddleware | https://docs.langchain.com/oss/python/langchain/human-in-the-loop |  |
| Langfuse sessions | https://langfuse.com/docs/observability/features/sessions |  |
| Self-Taught Optimizer paper | https://arxiv.org/abs/2310.02304 |  |
| scikit-learn cross-validation | https://scikit-learn.org/stable/modules/cross_validation.html |  |

## Week 3: Become an AI FDE

### Day 1: AI solutions architect

| Topic | Link | Note |
| --- | --- | --- |
| LangChain agent development lifecycle | https://langchain.com/blog/the-agent-development-lifecycle | [The Agent Development Lifecycle](agent-development-lifecycle.md) |
| Microsoft Foundry agent lifecycle | https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/development-lifecycle | [The Agent Development Lifecycle](agent-development-lifecycle.md) |
| RICE prioritisation | https://www.intercom.com/blog/rice-simple-prioritization-for-product-managers/ | [Prioritising AI use cases](prioritising-ai-use-cases.md) |
| EU AI Act | https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai |  |
| AgentCore overview | https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html | [Amazon Bedrock AgentCore](amazon-bedrock-agentcore.md) |
| AWS IAM introduction | https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html |  |
| Fly.io accident forgiveness | https://fly.io/blog/accident-forgiveness/ |  |
| Reasoning models do not say what they think | https://www.anthropic.com/research/reasoning-models-dont-say-think |  |
| Is my data used for training? (Claude privacy) | https://privacy.claude.com/en/articles/7996868-is-my-data-used-for-model-training | [Responsible AI](responsible-ai.md) |
| Entering sensitive data into Claude chats | https://support.claude.com/en/articles/8325621-i-would-like-to-input-sensitive-data-into-my-chats-with-claude-who-can-view-my-conversations | [Responsible AI](responsible-ai.md) |

### Day 2: Security, guardrails and API gateways

| Topic | Link | Note |
| --- | --- | --- |
| The lethal trifecta | https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/ || [Agent security: three risks](agent-security-three-risks.md) |
| GitHub MCP vulnerability | https://invariantlabs.ai/blog/mcp-github-vulnerability || [Agent security: three risks](agent-security-three-risks.md) |
| Supabase MCP and the lethal trifecta | https://simonwillison.net/2025/Jul/6/supabase-mcp-lethal-trifecta/ || [Agent security: three risks](agent-security-three-risks.md) |
| AgentCore Gateway, Policy and Identity | https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway.html, https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/policy.html, https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/identity.html | [API, MCP and model gateways](api-mcp-and-model-gateways.md), [Amazon Bedrock AgentCore](amazon-bedrock-agentcore.md) |
| Lambda function URLs | https://docs.aws.amazon.com/lambda/latest/dg/urls-configuration.html |  |
| LiteLLM proxy | https://docs.litellm.ai/docs/simple_proxy | [API, MCP and model gateways](api-mcp-and-model-gateways.md) |
| OpenAPI | https://www.openapis.org | [AgentCore Gateway](agentcore-gateway.md) |
| Mangum (ASGI on Lambda) | https://mangum.fastapiexpert.com |  |
| LangChain custom middleware hooks | https://docs.langchain.com/oss/python/langchain/middleware/custom |  |
| Cedar policy syntax | https://docs.cedarpolicy.com/policies/syntax-policy.html | [Defence in depth with Cedar](defence-in-depth-guardrails-with-cedar.md) |
| AgentCore natural-language policy | https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/policy-natural-language.html |  |
| Air gap (NIST glossary) | https://csrc.nist.gov/glossary/term/air_gap |  |

### Day 3: Enterprise context layer and integrations

| Topic | Link | Note |
| --- | --- | --- |
| Enterprise context layer (Atlan) | https://atlan.com/know/what-is-the-enterprise-context-layer/ |  |
| AgentCore Memory and built-in strategies | https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/memory.html, https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/built-in-strategies.html |  |
| Mem0 | https://github.com/mem0ai/mem0 |  |
| MCP knowledge-graph memory server | https://github.com/modelcontextprotocol/servers/tree/main/src/memory |  |
| Lambda function URL auth | https://docs.aws.amazon.com/lambda/latest/dg/urls-auth.html |  |

### Day 4: Production deployment

| Topic | Link | Note |
| --- | --- | --- |
| AgentCore Runtime docs | https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/agents-tools-runtime.html, https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/runtime-sessions.html, https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/runtime-long-run.html |  |
| AgentCore CLI and quickstart | https://github.com/aws/agentcore-cli, https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/runtime-get-started-cli.html |  |

### Day 5: Capstone

| Topic | Link | Note |
| --- | --- | --- |
| Copilot graph source | https://github.com/ed-donner/undercover/blob/week3day5-end/agent/copilot/graph.py |  |

## Common pitfalls

- **The page is edited over time.** It lists corrections ("edits") to lectures, such as a job-ad statistic and the MCP scope defaults. When a note and a lecture disagree, check the page for an edit.
- **Links rot.** Some of these are blog posts and docs that move. The note is the durable explanation, the link is the source.
- **Retrieved by tool, not by hand.** This note was built from an automatic summary of the page, so open a link before relying on its exact address.

## Related

- [AI FDE README](README.md): the index of all notes and the course roadmap.
- [Best practices for an AI FDE or architect](best-practices.md): the consolidated checklist.
