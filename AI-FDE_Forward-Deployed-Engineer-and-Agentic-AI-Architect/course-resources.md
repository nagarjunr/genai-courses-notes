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

No notes yet. The Note column stays empty and gets filled in as each lecture is added. Branches follow the same `weekXdayY-start` and `-end` pattern.

### Week 2: Become an AI architect

| Topic | Link | Note |
| --- | --- | --- |
| Day 1: Langfuse Cloud and pricing | https://cloud.langfuse.com, https://langfuse.com/pricing |  |
| Day 1: Langfuse with LangChain tracing | https://langfuse.com/integrations/frameworks/langchain |  |
| Day 1: Langfuse experiments via SDK | https://langfuse.com/docs/evaluation/experiments/experiments-via-sdk |  |
| Day 1: Precision and recall | https://en.wikipedia.org/wiki/Precision_and_recall |  |
| Day 1: Cohen's kappa | https://en.wikipedia.org/wiki/Cohen%27s_kappa |  |
| Day 2: Agentic RAG, MCP and memory videos | https://www.youtube.com/watch?v=KdKqMfs-8gs, https://www.youtube.com/watch?v=UmGLirGbKTk, https://www.youtube.com/watch?v=XeEzJM1qOL4 |  |
| Day 2: MCP architecture | https://modelcontextprotocol.io/docs/learn/architecture |  |
| Day 2: Qdrant MCP server | https://github.com/qdrant/mcp-server-qdrant |  |
| Day 2: LangChain MCP | https://docs.langchain.com/oss/python/langchain/mcp |  |
| Day 2: Context7, Glama MCP directory, A2A | https://context7.com, https://glama.ai/mcp/servers, https://a2a-protocol.org |  |
| Day 3: LangGraph overview, graph API, persistence, interrupts, time travel | https://docs.langchain.com/oss/python/langgraph/overview, graph-api, persistence, interrupts, use-time-travel |  |
| Day 3: Supabase and its MCP guide | https://supabase.com, https://supabase.com/docs/guides/getting-started/mcp |  |
| Day 4: Claude Code agent teams | https://code.claude.com/docs/en/agent-teams |  |
| Day 4: Kimi Agent Swarm | https://www.kimi.com/blog/agent-swarm |  |
| Day 4: LangSmith Fleet | https://www.langchain.com/langsmith/fleet |  |
| Day 4: Langfuse scores via SDK | https://langfuse.com/docs/evaluation/evaluation-methods/scores-via-sdk |  |
| Day 5: Karpathy autoresearch | https://github.com/karpathy/autoresearch |  |
| Day 5: Supabase auth | https://supabase.com/docs/guides/auth, https://supabase.com/docs/guides/auth/passwords |  |
| Day 5: HumanInTheLoopMiddleware | https://docs.langchain.com/oss/python/langchain/human-in-the-loop |  |
| Day 5: Langfuse sessions | https://langfuse.com/docs/observability/features/sessions |  |
| Day 5: Self-Taught Optimizer paper | https://arxiv.org/abs/2310.02304 |  |
| Day 5: scikit-learn cross-validation | https://scikit-learn.org/stable/modules/cross_validation.html |  |

### Week 3: Become an AI FDE

| Topic | Link | Note |
| --- | --- | --- |
| Day 1: AWS advanced sign-up (simplified sign-up will not work) | https://signin.aws.amazon.com/signup?request_type=register |  |
| Day 1: LangChain agent development lifecycle | https://langchain.com/blog/the-agent-development-lifecycle |  |
| Day 1: Microsoft Foundry agent lifecycle | https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/development-lifecycle |  |
| Day 1: RICE prioritisation | https://www.intercom.com/blog/rice-simple-prioritization-for-product-managers/ |  |
| Day 1: EU AI Act | https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai |  |
| Day 1: AgentCore overview | https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html |  |
| Day 1: AWS root MFA and CLI install | https://docs.aws.amazon.com/IAM/latest/UserGuide/enable-mfa-for-root.html, https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html |  |
| Day 1: AWS free-tier plans and IAM | https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/free-tier-plans.html, https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html |  |
| Day 1: Render free tier, Fly.io accident forgiveness | https://render.com/docs/free, https://fly.io/blog/accident-forgiveness/ |  |
| Day 1: Reasoning models do not say what they think | https://www.anthropic.com/research/reasoning-models-dont-say-think |  |
| Day 1: Is my data used for training? (Claude privacy) | https://privacy.claude.com/en/articles/7996868-is-my-data-used-for-model-training, https://support.claude.com/en/articles/8325621-i-would-like-to-input-sensitive-data-into-my-chats-with-claude-who-can-view-my-conversations |  |
| Day 2: The lethal trifecta | https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/ |  |
| Day 2: GitHub MCP and Supabase MCP vulnerabilities | https://invariantlabs.ai/blog/mcp-github-vulnerability, https://simonwillison.net/2025/Jul/6/supabase-mcp-lethal-trifecta/ |  |
| Day 2: AgentCore Gateway, Policy, Identity | https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway.html, https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/policy.html, https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/identity.html |  |
| Day 2: Lambda function URLs | https://docs.aws.amazon.com/lambda/latest/dg/urls-configuration.html |  |
| Day 2: LiteLLM proxy, OpenAPI, Mangum | https://docs.litellm.ai/docs/simple_proxy, https://www.openapis.org, https://mangum.fastapiexpert.com |  |
| Day 2: LangChain custom middleware hooks | https://docs.langchain.com/oss/python/langchain/middleware/custom |  |
| Day 2: Cedar policy syntax and natural-language policy | https://docs.cedarpolicy.com/policies/syntax-policy.html, https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/policy-natural-language.html |  |
| Day 2: Air gap (NIST glossary) | https://csrc.nist.gov/glossary/term/air_gap |  |
| Day 3: Enterprise context layer (Atlan) | https://atlan.com/know/what-is-the-enterprise-context-layer/ |  |
| Day 3: Gartner MDM note (registration required) | https://www.gartner.com/doc/reprints?id=00ThR00000GzkBEUAZ&ct=260921&st=sb |  |
| Day 3: AgentCore Memory and built-in strategies | https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/memory.html, https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/built-in-strategies.html |  |
| Day 3: Mem0 and the MCP knowledge-graph memory server | https://github.com/mem0ai/mem0, https://github.com/modelcontextprotocol/servers/tree/main/src/memory |  |
| Day 3: Lambda function URL auth | https://docs.aws.amazon.com/lambda/latest/dg/urls-auth.html |  |
| Day 4: AgentCore Runtime docs | https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/agents-tools-runtime.html, https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/runtime-sessions.html, https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/runtime-long-run.html |  |
| Day 4: AgentCore CLI and quickstart | https://github.com/aws/agentcore-cli, https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/runtime-get-started-cli.html |  |
| Day 4: CDK bootstrapping | https://docs.aws.amazon.com/cdk/v2/guide/bootstrapping.html |  |
| Day 5: Copilot graph diagram and source | https://claude.ai/artifact/BrpwPKxuDwHSevJNUt4tJA, https://github.com/ed-donner/undercover/blob/week3day5-end/agent/copilot/graph.py |  |
| Day 5: AWS Resource Explorer | https://docs.aws.amazon.com/resource-explorer/latest/userguide/welcome.html |  |

## Common pitfalls

- **The page is edited over time.** It lists corrections ("edits") to lectures, such as a job-ad statistic and the MCP scope defaults. When a note and a lecture disagree, check the page for an edit.
- **Links rot.** Some of these are blog posts and docs that move. The note is the durable explanation, the link is the source.
- **Retrieved by tool, not by hand.** This note was built from an automatic summary of the page, so open a link before relying on its exact address.

## Related

- [AI FDE README](README.md): the index of all notes and the course roadmap.
- [Best practices for an AI FDE or architect](best-practices.md): the consolidated checklist.
