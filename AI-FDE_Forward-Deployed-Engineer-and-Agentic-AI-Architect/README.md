# Notes on LLM Agents

Short, self-contained notes on how LLM agents work, one concept per file. Each note has its own explanation, code and diagrams (Mermaid, which GitHub and VS Code render), and can be read on its own.

## What you learn in three weeks

The course builds three skill sets, one per week (see [the role and the roadmap](fde-role-and-roadmap.md)). Each box lists the topics and technologies the course covers that week. The topic list in the [course roadmap](#course-roadmap) below links to the notes.

```mermaid
flowchart LR
    subgraph W1["Week 1: AI Engineering"]
        direction TB
        T1["Agent loops and tools, frontier LLMs, model selection, agent frameworks,<br/>coding agents, the ADLC, open-source and local models, token cost,<br/>context engineering, harness engineering"]
        K1["Tech: OpenAI SDK, OpenRouter, LangChain, Claude Code, Claude Agent SDK"]
    end
    subgraph W2["Week 2: AI Architecture"]
        direction TB
        T2["System design, agent architecture, evals and observability, cost and speed trade-offs,<br/>agentic RAG and memory, MCP, durable state, human in the loop, swarms, self-improvement"]
        K2["Tech: Langfuse, Qdrant / vector db, MCP, LangGraph, Supabase"]
    end
    subgraph W3["Week 3: Forward Deployed Engineering"]
        direction TB
        T3["Customer discovery, governance and compliance, security and guardrails,<br/>API and MCP gateways, enterprise context layer, enterprise integrations,<br/>cloud infrastructure, production deployment, operational handover, adoption"]
        K3["Tech: serverless, AWS AgentCore Gateway, Policy, Memory and Runtime"]
    end
    W1 --> W2 --> W3
    style W1 fill:#e6f4ea,stroke:#9bc5a8
    style W2 fill:#fff4d6,stroke:#e0c26a
    style W3 fill:#fde8e0,stroke:#e3a592
```

Week 3 is the only week built on one cloud: its technologies are **serverless** and four **AWS AgentCore** services (Gateway, Policy, Memory, Runtime). Its topics are about half business (discovery, governance, handover, adoption) and half technical (security, gateways, context layer, deployment).

## Index

### The role

- [What is an FDE? The role and the roadmap](fde-role-and-roadmap.md): the history of the title, the three skill sets and two kinds of experience, and what job postings ask for.

### Coding agents and the ADLC

- [Working with coding agents: be the boss](coding-agents-be-the-boss.md): accountability, `AGENTS.md`, progressive disclosure, permission modes and working habits.
- [MCP and skills](mcp-and-skills.md): plugging in other people's tools, connecting Playwright, and skills.
- [MCP architecture: host, client, server and transports](mcp-architecture.md): building your own agent on MCP, stdio versus Streamable HTTP, why the tool descriptions matter, server parameters, uses, benefits and downsides.
- [The ADLC and the project brief](adlc-and-the-project-brief.md): the two meanings of ADLC, the three Hs, and the set of brief documents.
- [Hardening a repo with automatic checks](hardening-a-repo.md): formatters, linters, type checks, coverage and commit hooks.

### Agent fundamentals

- [Tool calling](tool-calling.md): how a model asks your code to run a function, and how the result goes back.
- [The agent loop](agent-loop.md): the big picture (user, harness, LLM, tools), tool calling in a loop, the message history as memory, and a worked maze example.
- [Harness engineering](harness-engineering.md): from prompt to context to harness engineering, the seven parts of an agent harness, and self-improvement.
- [The spectrum of agent frameworks](agent-frameworks.md): from direct LLM calls to batteries-included harnesses, and how to choose.
- [Governance of an AI project](ai-project-governance.md): the three governance groups, the sponsor sign-off at the end of each phase, what is different for AI, and why to treat agents as software assets rather than staff.
- [How much autonomy to give an agent](how-much-autonomy-to-give-an-agent.md): the risk-based decision, automatic versus approval-first versus prohibited actions, and the review screen, audit trail and delay plan.
- [Responsible AI](responsible-ai.md): the six pillars, privacy when sending data to a provider (treat it as a technical dependency), and why a human is always accountable, including for hallucinations.
- [Handover and adoption](handover-and-adoption.md): how the FDE walks away safely, and what drives real use of the delivered system.

### Security

- [Agent security: three risks](agent-security-three-risks.md): constrain the runtime, limit API scope (enforce in the API, not the prompt), and prompt injection, plus why security is signed off in every phase.
- [The lethal trifecta](the-lethal-trifecta.md): private data, untrusted content and external communication, a worked e-commerce example where a later change adds the third property, and how to respond.
- [Safety guardrails](safety-guardrails.md): LLM validators, coded checks on input and output, user flagging, and testing the validators with golden data.
- [Ready-made harnesses: Claude Agent SDK and Deep Agents](claude-agent-sdk-and-deep-agents.md): configuring a batteries-included harness to work a queue, and when not to use an agent.
- [Building an agent with LangChain create_agent](langchain-create-agent.md): model, `@tool` and `create_agent`, with a flow of one run.
- [Building your own harness, and reviewing it](building-your-own-harness.md): the to-do list, per-claim sub-agent, look-up tools and retries built by hand on `create_agent`, and why human code review and process updates matter.

### Architecture

- [Three traps in designing agentic systems](three-traps-of-agentic-architecture.md): the agent for X, human-like agents, and plausible versus accurate output, and why to start from a measurable problem and run experiments.
- [When to split into multiple agents](when-to-use-sub-agents.md): five reasons to use sub-agents, LLM as a judge, code versus agents, and what to prioritise.
- [Evaluating agents](evaluating-agents.md): direct measurement, LLM as a judge and human grading, a portfolio of metrics, the confusion matrix with precision and recall, and UnderCover's cost-weighted 3x3 matrix.
- [Observability with Langfuse](observability-with-langfuse.md): traces, datasets, experiments and scores, `run_experiment`, a worked payout-tool experiment, and showing the agent's log inside your product.
- [Durable execution and LangGraph](durable-execution-and-langgraph.md): why production agents need runs that can stop and resume, what LangGraph is, and how it differs from `create_agent`.
- [LangGraph basics: state, nodes and edges](langgraph-state-nodes-edges.md): the three parts, fixed and conditional edges, building a claim graph by hand, and what immutable state means.
- [LangGraph state management: reducers, checkpoints and threads](langgraph-checkpoints-and-threads.md): combining updates, super-steps, checkpoints, thread IDs, Postgres checkpointer, resuming after a crash, and never paying twice.
- [Human in the loop with LangGraph](human-in-the-loop-with-langgraph.md): `interrupt` and `Command(resume=...)`, why the node runs again, and how to design the human's step.
- [Supabase: hosted Postgres for records and agent state](supabase-for-agent-state.md): the free tier, the session pooler, setup tips, and the plan for the Day 3 lab.
- [Making the product durable: sign-off in the dashboard](durable-approvals-in-the-product.md): the dashboard, backend and agent design, the phased Claude Code build, and the five-claim run with three payments.
- [Agent teams, swarms and fleets](agent-teams-swarms-and-fleets.md): what each term means, how teams differ from sub-agents, why use them, and the lecturer's caution about org-chart thinking.
- [Scaling with a LangGraph dispatcher](scaling-with-a-langgraph-dispatcher.md): fan-out with `Send`, `max_concurrency`, `RetryPolicy`, a 25-agent swarm, scoring in Langfuse, and 5 versus 25 agents.
- [Swarm dispatch and scoreboard in the product](swarm-dispatch-and-scoreboard-in-the-product.md): the dashboard dispatch with N agents, the evaluation scoreboard, results at 5 versus 25 agents, and why speed-up is not linear.
- [LLM as a judge with a reference answer](llm-as-a-judge-with-a-reference-answer.md): rubrics, the plausibility weak spot, grading A/B/C/F against a golden answer, and Jev as a fast cheap judge.
- [Self-improving agents](self-improving-agents.md): the read, propose, approve, evaluate loop, the improver agent with its objectives, held-out set, recipe and four tools, and why recursive self-improvement tends to game the metric.
- [Supabase Auth for the dashboard](supabase-auth-for-the-dashboard.md): handler sign-in, what goes in `.env`, other sign-on options, and the credit limit on the API key.
- [Self-improvement in the product](self-improvement-in-the-product.md): versioned configs and recipes, the improvement page, Jev as judge, sign-in, and three rounds that took held-out accuracy to 96% with DeepSeek.
- [Agent memory with agentic RAG over MCP](agent-memory-with-agentic-rag-over-mcp.md): short-term and long-term memory, the four AgentCore kinds, a Qdrant MCP memory, and the experiment that took a claims agent from 60% to 100% decision accuracy.
- [RAG and agentic RAG](rag-retrieval-augmented-generation.md): embeddings and semantic search, why RAG tricks are obsolete, a retrieve tool for an agent, a research sub-agent, A2A versus tool calls, retrieval evals (recall, MRR), and RAG versus agentic RAG versus fine-tuning.

### Choosing models

- [Reading AI benchmarks: Artificial Analysis and METR](reading-ai-benchmarks.md): the Intelligence Index, the Pareto chart, and the METR time horizon, and how far to trust them.
- [The LLM labs landscape](llm-labs-landscape.md): the main frontier (proprietary) and open-weight labs, their model families, and what the split means for choosing.
- [Dense and Mixture of Experts models](dense-vs-moe-models.md): total vs active parameters, how the router picks experts, and when to choose dense or MoE.
- [Quantization](quantization.md): storing weights in fewer bits, the size formula, and what you gain and lose.
- [Model file formats and how to read model names](model-formats-and-names.md): safetensors, GGUF and MLX, GGUF codes such as Q4_K_M, and how to decode a model's name.
- [Distillation and model variants](distillation.md): teacher-student models, how distillation differs from quantization, and Ollama tags.

### Costs and providers

- [OpenRouter and choosing your provider](openrouter-providers.md): why the same model varies by provider, how to pin providers, and when to go direct.
- [Token pricing and unit economics](token-pricing-and-unit-economics.md): what you pay for, coding-agent cost habits, and thinking in cost per task.
- [Comparing models: trade-offs, the Pareto frontier and plots](comparing-models-pareto-plots.md): how to read an accuracy, cost and speed comparison, with reusable plotting code.

### Running models yourself

- [Running LLMs on your own machine](running-llms-locally.md): Ollama, LM Studio and vLLM, the OpenAI-compatible API, what size fits your memory, and why bandwidth matters.
- [Choosing hardware for an inference server](inference-server-options.md): Mac Studio, DGX Spark, an RTX 5090 tower and Runpod compared, plus cheaper options.

### Decision models

- [Decision models (Jev)](jev-decision-models.md): a model that returns a choice and a confidence instead of text, and how to route on confidence.

### Leading client projects (Week 3)

- [The Agent Development Lifecycle: five phases of a client project](agent-development-lifecycle.md): where you stand at the start of Week 3, the second meaning of ADLC, the five phases from discovery to maintenance, and why R&D is the hardest to sell, plus what the FDE does in each phase, adoption, and feedback to your employer.
- [Prioritising AI use cases](prioritising-ai-use-cases.md): RICE, the rising bar from automation to acceleration to differentiation, and three questions for each use case.
- [Systems architecture around the agent](systems-architecture-around-the-agent.md): LLM and MCP gateways, common integrations, the enterprise context layer, and why to keep them simple for now.
- [Where the agent runs](where-the-agent-runs.md): your own infrastructure, a managed runtime such as AgentCore, or the model lab's runtime, and how to choose.

### Quick reference

- [Best practices for an AI FDE or architect](best-practices.md): one checklist of practical rules from all the notes, by topic, including how to evaluate and compare models.
- [Course resources and further reading](course-resources.md): the course's links regrouped by topic, with course costs and a preview of Weeks 2 and 3.
- [Week 1 summary sheet (PDF)](FDE+Week+1+Summary+Sheet.pdf): the course's own one-page cheat sheet, saved unchanged.
- [Week 2 summary sheet (PDF)](FDE+Week+2+Summary+Sheet.pdf): the course's own cheat sheet for Week 2, saved unchanged.

## Course roadmap

What the course covers, by week. Ticked items have notes.

### Week 1: AI Engineer

- [x] The skills of an AI Architect and Forward Deployed Engineer (FDE), and the roadmap to get there
  - [x] [What is an FDE? The role and the roadmap](fde-role-and-roadmap.md)
- [x] Accelerating delivery with Claude Code and the Agentic Development Lifecycle (ADLC) while staying accountable
  - [x] [Working with coding agents: be the boss](coding-agents-be-the-boss.md)
  - [x] [MCP and skills](mcp-and-skills.md)
  - [x] [The ADLC and the project brief](adlc-and-the-project-brief.md)
  - [x] [Hardening a repo with automatic checks](hardening-a-repo.md)
- [x] Harness engineering: building agents with LangChain, Deep Agents and the Claude Agent SDK
  - [x] [Harness engineering](harness-engineering.md)
  - [x] [Tool calling](tool-calling.md)
  - [x] [The agent loop](agent-loop.md)
  - [x] [The spectrum of agent frameworks](agent-frameworks.md)
  - [x] [Building an agent with LangChain create_agent](langchain-create-agent.md)
  - [x] [Ready-made harnesses: Claude Agent SDK and Deep Agents](claude-agent-sdk-and-deep-agents.md)
  - [x] [Building your own harness, and reviewing it](building-your-own-harness.md)
- [ ] Choosing between frontier, open-source and local LLMs on intelligence, speed, token cost and privacy
  - [x] [Reading AI benchmarks: Artificial Analysis and METR](reading-ai-benchmarks.md)
  - [x] [The LLM labs landscape](llm-labs-landscape.md)
  - [x] [Dense and Mixture of Experts models](dense-vs-moe-models.md)
  - [x] [Quantization](quantization.md)
  - [x] [Model file formats and how to read model names](model-formats-and-names.md)
  - [x] [Distillation and model variants](distillation.md)
  - [x] [Running LLMs on your own machine](running-llms-locally.md)
  - [x] [Choosing hardware for an inference server](inference-server-options.md)
  - [x] [OpenRouter and choosing your provider](openrouter-providers.md)
  - [x] [Token pricing and unit economics](token-pricing-and-unit-economics.md)
  - [x] [Comparing models: trade-offs, the Pareto frontier and plots](comparing-models-pareto-plots.md)

### Week 2: AI Architect

- [x] Evals and observability in Langfuse to drive architecture decisions and measure business outcomes
  - [x] [Three traps in designing agentic systems](three-traps-of-agentic-architecture.md)
  - [x] [When to split into multiple agents](when-to-use-sub-agents.md)
  - [x] [Evaluating agents](evaluating-agents.md)
  - [x] [Observability with Langfuse](observability-with-langfuse.md)
- [x] Long-term memory for agents with agentic RAG over MCP, using vector datastores
  - [x] [RAG and agentic RAG](rag-retrieval-augmented-generation.md)
  - [x] [MCP architecture](mcp-architecture.md)
  - [x] [Agent memory with agentic RAG over MCP](agent-memory-with-agentic-rag-over-mcp.md)
- [x] Production-grade agent workflows in LangGraph: durable state, crash recovery and human in the loop
  - [x] [Durable execution and LangGraph](durable-execution-and-langgraph.md) 
  - [x] [LangGraph basics: state, nodes and edges](langgraph-state-nodes-edges.md)
  - [x] [LangGraph state management](langgraph-checkpoints-and-threads.md)
  - [x] [Human in the loop with LangGraph](human-in-the-loop-with-langgraph.md)
  - [x] [Supabase for agent state](supabase-for-agent-state.md)
  - [x] [Making the product durable](durable-approvals-in-the-product.md)
- [x] Scaling and optimizing with agent swarms, LLM as a judge and recursive self-improvement
  - [x] [Agent teams, swarms and fleets](agent-teams-swarms-and-fleets.md)
  - [x] [Scaling with a LangGraph dispatcher](scaling-with-a-langgraph-dispatcher.md)
  - [x] [Swarm dispatch and scoreboard in the product](swarm-dispatch-and-scoreboard-in-the-product.md)
  - [x] [LLM as a judge with a reference answer](llm-as-a-judge-with-a-reference-answer.md)
  - [x] [Self-improving agents](self-improving-agents.md) (the improver and its recipe)
  - [x] [Supabase Auth for the dashboard](supabase-auth-for-the-dashboard.md)
  - [x] [Self-improvement in the product](self-improvement-in-the-product.md)

### Week 3: AI FDE

- [ ] Leading AI initiatives with clients, from discovery and metrics to governance, responsible AI and handover
  - [x] [The Agent Development Lifecycle](agent-development-lifecycle.md)
  - [x] [Prioritising AI use cases](prioritising-ai-use-cases.md)
  - [x] [Systems architecture around the agent](systems-architecture-around-the-agent.md)
  - [x] [Where the agent runs](where-the-agent-runs.md)
  - [x] [Governance of an AI project](ai-project-governance.md)
  - [x] [How much autonomy to give an agent](how-much-autonomy-to-give-an-agent.md)
  - [x] [Responsible AI](responsible-ai.md)
  - [x] [Handover and adoption](handover-and-adoption.md)
- [ ] Securing agents against prompt injection and the lethal trifecta, with guardrails, policies and AI gateways
  - [x] [Agent security: three risks](agent-security-three-risks.md)
  - [x] [The lethal trifecta](the-lethal-trifecta.md)
  - [x] [Safety guardrails](safety-guardrails.md)
- [ ] A data and integration architecture for agents: an enterprise context layer and an MCP gateway
- [ ] Deploying LangGraph agents to production with AWS Bedrock AgentCore Runtime, Gateway, Policy and Memory

## Source

These notes come from my learning in Ed Donner's course "AI FDE: The Forward Deployed Engineer & Agentic AI Architect". They are written to stand alone, so you don't need the course to follow them.

## Adding a note

- One concept per file, named in lowercase kebab-case (`tool-calling.md`).
- Start with a one-paragraph summary, then explanation, diagrams, common pitfalls and a "Related" section.
- Skip lab walkthroughs. Where the lecture gives tips, add them as bullets to [best-practices.md](best-practices.md) with a link to the note that explains them.
- Mark anything that is not from the course (my own inference or arithmetic) as such.
- Add a line to the index above.
