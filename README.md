# GenAI Courses Notes

Personal notes from GenAI and AI-related Udemy courses.

## Courses

### AI Coder - Vibe Coder to Agentic Engineer in 3 Weeks
Instructor: Edward Donner

Comprehensive notes covering:
- Claude Code and AI coding agents
- MCP (Model Context Protocol)
- Skills, Plugins, and Hooks
- Agent Teams and orchestration
- Best practices for AI-assisted development

[Course Resources](https://edwarddonner.com/2026/02/17/ai-coder-vibe-coder-to-agentic-engineer/)

### AI FDE - The Forward Deployed Engineer & Agentic AI Architect
Instructor: Edward Donner

One concept per note, written to stand alone. Start with the [index](AI-FDE_Forward-Deployed-Engineer-and-Agentic-AI-Architect/README.md). So far:
- What is an FDE? The role and the roadmap
- Reading AI benchmarks (Artificial Analysis, METR)
- Working with coding agents, MCP and skills, the ADLC, hardening a repo
- The Agent Development Lifecycle: five phases of a client project
- Prioritising AI use cases: automation, acceleration, differentiation
- Systems architecture around the agent: gateways, integrations, context layer
- Where the agent runs: own infrastructure, managed runtime, lab-run
- Governance of an AI project: who decides, tollgates, agents as assets
- How much autonomy to give an agent: a risk-based decision
- Responsible AI: six pillars, privacy, accountability
- Handover and adoption
- Agent security: three risks
- The lethal trifecta
- Safety guardrails
- Tool calling
- The agent loop
- Harness engineering
- Ready-made harnesses (Claude Agent SDK, Deep Agents)
- Building your own harness, and reviewing it
- The spectrum of agent frameworks
- Building an agent with LangChain create_agent
- Decision models (Jev)
- The LLM labs landscape
- Dense and Mixture of Experts models
- Quantization
- Model file formats and how to read model names
- Distillation and model variants
- Running LLMs on your own machine
- Choosing hardware for an inference server
- OpenRouter and choosing your provider
- Token pricing and unit economics
- Comparing models: trade-offs, the Pareto frontier and plots
- Three traps in designing agentic systems
- When to split into multiple agents
- Evaluating agents: eval types, metric portfolio, confusion matrices
- Observability with Langfuse
- LangGraph basics: state, nodes, edges
- Agent teams, swarms and fleets
- Scaling with a LangGraph dispatcher: fan-out, concurrency cap, retries and a 25-agent swarm
- Swarm dispatch and scoreboard in the product
- LLM as a judge with a reference answer
- Self-improving agents
- Supabase Auth for the dashboard
- Self-improvement in the product
- Making the product durable: dashboard sign-off, backend and resumable agent
- Supabase: hosted Postgres for agent state
- Human in the loop with LangGraph: interrupt and resume
- LangGraph state management: reducers, checkpoints, threads, never pay twice
- Durable execution and LangGraph: stateful, long-running agents
- Agent memory: long-term memory with agentic RAG over MCP
- MCP architecture: host, client, server, stdio and Streamable HTTP
- RAG and agentic RAG: semantic search, a retrieve tool, research sub-agents, retrieval evals, fine-tuning
- Best practices for an AI FDE or architect (one checklist)
- Course resources and further reading (links by topic)

[Course Resources](https://edwarddonner.com/2026/10/14/ai-fde-the-forward-deployed-engineer-agentic-ai-architect/) | [Udemy Course](https://www.udemy.com/course/ai-fde-forward-deployed-engineer-agentic-ai-architect)

## Structure

```
.
├── AI-Coder_Vibe-Coder-to-Agentic-Engineer-in-3-Weeks/
│   ├── Notes.md
│   └── Notes.docx
├── AI-FDE_Forward-Deployed-Engineer-and-Agentic-AI-Architect/
│   ├── README.md
│   ├── fde-role-and-roadmap.md
│   ├── reading-ai-benchmarks.md
│   ├── coding-agents-be-the-boss.md
│   ├── mcp-and-skills.md
│   ├── adlc-and-the-project-brief.md
│   ├── agent-development-lifecycle.md
│   ├── prioritising-ai-use-cases.md
│   ├── systems-architecture-around-the-agent.md
│   ├── where-the-agent-runs.md
│   ├── ai-project-governance.md
│   ├── how-much-autonomy-to-give-an-agent.md
│   ├── responsible-ai.md
│   ├── handover-and-adoption.md
│   ├── agent-security-three-risks.md
│   ├── the-lethal-trifecta.md
│   ├── safety-guardrails.md
│   ├── hardening-a-repo.md
│   ├── tool-calling.md
│   ├── agent-loop.md
│   ├── harness-engineering.md
│   ├── claude-agent-sdk-and-deep-agents.md
│   ├── building-your-own-harness.md
│   ├── agent-frameworks.md
│   ├── langchain-create-agent.md
│   ├── jev-decision-models.md
│   ├── llm-labs-landscape.md
│   ├── dense-vs-moe-models.md
│   ├── quantization.md
│   ├── model-formats-and-names.md
│   ├── distillation.md
│   ├── running-llms-locally.md
│   ├── inference-server-options.md
│   ├── openrouter-providers.md
│   ├── token-pricing-and-unit-economics.md
│   ├── comparing-models-pareto-plots.md
│   ├── three-traps-of-agentic-architecture.md
│   ├── when-to-use-sub-agents.md
│   ├── evaluating-agents.md
│   ├── observability-with-langfuse.md
│   ├── rag-retrieval-augmented-generation.md
│   ├── mcp-architecture.md
│   ├── agent-memory-with-agentic-rag-over-mcp.md
│   ├── durable-execution-and-langgraph.md
│   ├── langgraph-state-nodes-edges.md
│   ├── langgraph-checkpoints-and-threads.md
│   ├── human-in-the-loop-with-langgraph.md
│   ├── supabase-for-agent-state.md
│   ├── durable-approvals-in-the-product.md
│   ├── agent-teams-swarms-and-fleets.md
│   ├── scaling-with-a-langgraph-dispatcher.md
│   ├── swarm-dispatch-and-scoreboard-in-the-product.md
│   ├── llm-as-a-judge-with-a-reference-answer.md
│   ├── self-improving-agents.md
│   ├── supabase-auth-for-the-dashboard.md
│   ├── self-improvement-in-the-product.md
│   ├── course-resources.md
│   └── best-practices.md
└── README.md
```

## Usage

These are personal educational notes compiled from course materials and handwritten notes.

Feel free to use these notes for your learning! If you find them helpful and decide to share or use them as-is, I'd appreciate a link back to this repository. Thank you!
