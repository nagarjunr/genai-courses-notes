# Best Practices for an AI FDE or Architect

A quick reference of practical rules from the course, in one place. Each section points to the note that explains the reasoning. Items marked **(my addition)** are not from the course. New best practices go here as the notes grow.

## Use this as a design checklist

```mermaid
flowchart TD
    A["1. Define the task and the quality bar"] --> B["2. Choose the approach<br/>direct call, agent, decision model"]
    B --> C["3. Choose the model<br/>and how to run it"]
    C --> D["4. Choose the provider<br/>or hardware"]
    D --> E["5. Measure cost per task<br/>quality and speed"]
    E --> F{"Meets the bar<br/>at acceptable cost?"}
    F -- "No" --> B
    F -- "Yes" --> G["Pin the choices and monitor"]
```

## 1. Designing an agent

Source: [Tool calling](tool-calling.md), [The agent loop](agent-loop.md), [Building an agent with LangChain create_agent](langchain-create-agent.md), [Harness engineering](harness-engineering.md).

- **Put controls in the harness.** Every tool call passes through it, so it is the place for limits, checks and logging.
- **Always set a step limit.** It stops the agent looping forever and burning cost. Add a retry for empty replies.
- **Return tool failures as text.** Catch exceptions in the handler so the model can retry or change approach instead of the loop crashing.
- **Make tools enforce their own limits.** For example, a tool that reads web pages should refuse addresses outside the allowed set, with a message saying what is allowed. Do not rely on the model to behave.
- **Parse and validate arguments.** They arrive as a JSON string. Use closed choices such as `Literal[...]` where the options are fixed.
- **Write tool names, docstrings and argument descriptions for the model.** They are all the model knows about the tool, and a vague one causes wrong or missing calls.
- **Treat tool output as untrusted data.** Text returned by a tool can carry hidden instructions. It is data, not commands.
- **Check results, not the final message.** If the useful output is a side effect (a stored record), verify that. Clear shared stores between runs.
- **Budget for steps.** Each step is a full model call carrying the whole history, so long runs get slower and costlier. Cost is roughly the number of steps.
- **Expect smaller models to be less reliable.** They may call a tool when they should answer, or pass bad arguments.
- **Turn every agent mistake into a harness change.** Do not just correct the one output. Add a check, a tool limit or an instruction so that mistake cannot happen again.
- **Think beyond the prompt.** Design all seven parts of the harness: context, workflow, state, sub-agents, permissions, observability and self-improvement.
- **Build checks into the workflow.** For example, run an automatic check after every agent turn, or have a second agent review the first one's work.
- **Keep state outside the model.** Store what must survive a restart in the repo or another durable place, not only in the conversation.
- **Set permissions and sandboxes.** Decide what the agent may do alone and where it must ask a human, and run it where a mistake cannot go far.
- **Make the agent observable.** Keep traces and evaluations so you can show that it achieves the business task, not just assume it.
- **Pick a framework and extend it.** Decide how much harness to build versus reuse. Frameworks that give you the loop, to-do list, file tools and sub-agents save work, and you spend your effort on tools and configuration.
- **Give a bigger goal, then the means.** To go from one task to a queue of work, add tools to find its own work and information, a to-do list, fresh-context sub-agents, retries, and a human handoff for unsure cases.
- **Close information gaps with tools.** If an agent keeps failing certain cases because it lacks some document (such as a manual), give it a tool to read it.
- **Ask whether it should be an agent at all.** If the prompt spells out a fixed step-by-step recipe, write a loop in code and call the model per item. Use autonomy where judgment across items is needed, such as spotting a customer who repeats similar claims.
- **Give the agent a workspace.** Lay out a folder with inputs, reference documents, limits and an output directory. Let a ready-made harness supply the file tools.
- **Give each unit of work a fresh context.** A main agent keeps the task list and hands each item to a sub-agent that reports back briefly. Have the main agent write a handover note for people.
- **Set a spending cap on every agent run.** For example `max_budget_usd`. Agent runs make many calls.
- **Control ambient settings.** Switch off auto-loaded memory files and default MCP servers so results are repeatable.
- **Make the agent's work visible.** Stream and print each tool call, and have it write results to files you can watch, so you can see what it is doing and where it stalls.
- **Expect the agent to add value, and verify it.** A whole-queue agent can raise insights a fixed loop would miss, such as a decision likely to cause a complaint. It is also not perfectly reliable (one run in seven slipped from 5 to 4 correct), so measure repeatedly.
- **Try a cheap model inside a good harness.** The same job cost about 40 cents on a frontier model and under 4 cents on a cheap one, with the same score on five claims. Test whether a cheaper model is enough once the harness does the heavy lifting.
- **Test the sub-agent choice.** Remove the sub-agent and compare reliability to see what fresh contexts are buying you.
- **Score the output, not the summary.** Compare the decision files with known handler answers. Start with a tiny dataset to keep cost down.
- **Stay the leader.** Agents execute and humans steer: you approve where judgment matters and you own the outcome.
- **Aim for incremental self-improvement.** Let the agent review what went wrong and update its own instructions. Treat recursive self-improvement as an idea to watch, not something to rely on yet.

## 2. Choosing the approach

Source: [The spectrum of agent frameworks](agent-frameworks.md), [Decision models (Jev)](jev-decision-models.md), [Three traps in designing agentic systems](three-traps-of-agentic-architecture.md), [When to split into multiple agents](when-to-use-sub-agents.md).

- **Learn the lightweight end first.** Once you have written the loop yourself, you can tell what a framework does for you and hides.
- **Pick the framework's position deliberately.** Lightweight gives control and visibility. Opinionated gives speed but more defaults to learn.
- **Use a decision model for narrow choices.** If the job is only to pick an option (route a ticket, approve or refer), a small fast model that returns a choice and a confidence can be cheaper than an agent.
- **Route by confidence.** Keep the confident answers and send the rest to a stronger model or a person. Choose the threshold by measuring accuracy by confidence band on data where you know the answer.
- **Put every needed fact in the state,** since a decision model cannot look anything up. The criteria are the specification, so write them precisely.
- **Start from a measurable business problem, not "an agent for X".** If the request names a solution, ask what problem it solves and how you will measure it.
- **Build a non-agent baseline first.** Try the traditional approach, possibly with no LLM at all. Use an agent only if it beats the baseline.
- **Do not design an org chart of agents.** Start with one agent, measure it, and add agents only when they improve the measured score.
- **Run experiments before drawing boxes and lines.** Wear the data scientist hat as well as the software architect hat.
- **Plausible is not accurate.** Fluent output, with sources, can still miss the business goal. Evaluate against the real outcome (for example attrition, or appeals overturned), not how convincing it reads.
- **Check that the data contains the cause.** If the drivers of the problem never appear in the input, no model can surface them.
- **Prefer problems with a measurable outcome.** Agents improve fastest where results are easy to check, as with code that runs and tests that pass. Where outcomes are hard to measure, build the measurement first.
- **Split into sub-agents for a measurable reason.** Good reasons: a focused task with its own prompt and tools (context isolation), an independent evaluator, using a cheaper model for easy steps, parallel work, or separate permissions.
- **Keep the judge independent.** Give an LLM-as-judge only the outcome, a rubric of dimensions to score, and consider a different model from the main agent.
- **Orchestrate by code when the workflow is fixed.** If it is always A, then B, then C, write code that makes those calls. Do not script the order in a prompt.
- **Put business logic in code or a tool, not a prompt.** A payout calculation is arithmetic. Run it before the LLM call, or expose it as a tool.
- **Order your priorities.** Understand the problem, get data of the right quality, then evals and observability, then experiments. Agent roles, design patterns and agent-to-agent protocols come later.
- **Do not over-invest in agent communication.** Tools, MCP servers or markdown files are usually enough. A2A is rarely the decision that makes or breaks a project.
- **Draw the system-design boxes early.** Integrations, context layer, gateways and governance are worth planning, but only after you know the problem needs them.
- **Prefer agentic RAG to stacks of RAG tricks.** Give an agent a retrieve tool and let it rewrite queries, split them and search again, instead of adding query rewriting, re-ranking or graph layers. See [RAG and agentic RAG](rag-retrieval-augmented-generation.md).
- **Add a research sub-agent only when evals improve.** It brings many sources, context isolation and parallel research, but start simple and measure first.
- **Delegate to a sub-agent with a tool call.** Describe the sub-agent's job in the tool description. Use MCP for agents run by others (A2A is rarely needed yet).
- **Know which MCP term is which.** The host is the AI application, the client is its code per server, the server is the tool bundle. Use stdio for local servers (the common case when building agents) and Streamable HTTP for remote ones. See [MCP architecture](mcp-architecture.md).
- **Do not use MCP for your own tools.** Use `@tool` with `create_agent`. MCP is for using or sharing someone else's tools.
- **Mind MCP's context cost and risks.** Every tool definition uses context, and results can carry injected instructions, so connect only what you need and do a risk review before production. For plain information, a skill may be simpler.
- **Use remote MCP servers with OAuth** so the agent never sees your credentials.
- **Vet an MCP server before use:** maintainer, GitHub stars, open issues and last update (my addition, from the lecture's advice to know how to check).
- **Treat a local MCP server as third-party code.** It runs on your machine with your permissions, so check the source before running it (my addition).
- **Start with one type of long-term memory.** Short-term is the conversation history. Add semantic, preference, summary or episodic stores only if they help the business problem, to avoid duplicates and searching the wrong store. See [Agent memory](agent-memory-with-agentic-rag-over-mcp.md).
- **Give agents memory through tools,** often agentic RAG over an MCP server such as Qdrant, so business knowledge persists between conversations.
- **Evaluate with read-only memory,** so a rerun cannot cheat from facts the agent stored earlier.
- **Weigh memory's extra cost against the mistakes it removes.** In the lab it cost about 50% more per run but cut the cost of mistakes to zero.
- **Plan for long runs, failures and slow humans before production.** Agents are unreliable and unpredictable, so use a runtime with durable execution (LangGraph is built for it) rather than a bare loop. See [Durable execution and LangGraph](durable-execution-and-langgraph.md).
- **Use one thread ID per unit of work** (such as a claim ID) and a production checkpointer such as Postgres, so every run resumes independently after a crash. See [LangGraph state management](langgraph-checkpoints-and-threads.md).
- **Use a managed production database for agent state, and connect safely.** Supabase's free Postgres is enough to learn on. Use the session pooler, keep `DATABASE_URL` in `.env` (saved, not in the notebook), use a letters-and-numbers password, and give coding agents read-only, single-project MCP access. See [Supabase](supabase-database-and-auth.md).
- **Design the human's step with the business sponsor.** Decide when to ask (limits, low confidence, irreversible actions), what the handler sees, what they can do and what is recorded. Do not over-escalate, since it costs money and causes decision fatigue. See [Human in the loop with LangGraph](human-in-the-loop-with-langgraph.md).
- **Keep side effects out of a node that calls `interrupt()`.** The node reruns on resume, so put payments in their own node after approval.
- **Be wary of agent teams, swarms and fleets.** Ask what a vendor means by the word. Start from the business problem and add agents only when they help, not to mirror a human org chart. Speed is the immediate gain, harder tasks the interesting one. See [Agent teams, swarms and fleets](agent-teams-swarms-and-fleets.md).
- **Do not catch exceptions broadly around `interrupt()`.** LangGraph raises an exception to pause, and swallowing it breaks the pause.
- **Keep payment rules in the backend.** The backend refuses a payment that is not allowed, whatever the agent asks. See [Human in the loop with LangGraph](human-in-the-loop-with-langgraph.md).
- **Surface the agent's work in the product** (decision, rationale, policy sections, messages), and state what is out of scope in the plan.
- **Authenticate a remote MCP server yourself.** The sign-in goes between you and the provider, so the coding agent never sees your credentials, and keep its access read-only.
- **Design every node to be safe to run again.** The `pay` node inserts a payment only if none exists for that claim, so a repeat does nothing. Check state or the database before any side effect.
- **Prove durability by crashing it.** Pause a run at an approval, restart the process, and confirm a handler can still approve and the payment is made once. Look at the checkpoint history to see each step.
- **Never pay twice.** After a crash the running step restarts, so give every action an idempotency key, check the system of record before acting, save state before moving on with `durability="sync"`, and test by killing a run and counting payments.
- **Treat LangGraph state as immutable snapshots.** Nodes return changes rather than editing the state, which is what allows rewind and replay. See [LangGraph basics](langgraph-state-nodes-edges.md).
- **Use `create_agent` until you need control.** Move to a hand-built `StateGraph` when you need explicit steps, routing, approval or payment nodes.
- **Choose a framework for its core strength.** LangGraph's is durable, stateful workflows with human in the loop. Any framework can be made to do it by hand, with more effort and risk.
- **Know the retrieval vocabulary,** such as query expansion, semantic chunking and graph RAG, so you can recognise them in client conversations even if you do not build them (my addition).
- **Evaluate retrieval separately from the answer.** For traditional RAG, build a test set of questions with their right chunks and track recall (most important), precision and MRR. For agentic RAG track found facts, the searches made, cost and latency.
- **Favour recall over precision in RAG.** The LLM ignores a few irrelevant chunks but cannot answer without the relevant one.
- **Watch the cost of extra searches.** Agentic RAG can be expensive, slow and unpredictable in cost, so monitor it.
- **Do not fine-tune to teach facts.** Put facts in the prompt or retrieve them. Consider fine-tuning only to teach a general skill frontier models lack, when you have the data and can afford continual retraining.
- **Do business logic in code, not LLM tool calls.** Use a LangGraph dispatcher (`Send` per job, `max_concurrency` for a fixed worker pool) to fan out work instead of asking a model to make many tool calls. See [Scaling with a LangGraph dispatcher](scaling-with-a-langgraph-dispatcher.md).
- **Plan for limits when you scale out.** Rate limits (429) need a `RetryPolicy` with backoff, database connection caps need `max_concurrency`, and retries need an idempotent backend keyed on the claim ID.
- **Expect swarms to buy speed, not quality.** Compare runs on the same scoreboard (accuracy, cost of mistakes, cost, slowest claim) and repeat runs before reading small differences as real.
- **Verify scaling gains and the model actually used.** Speed-up is not linear because shared resources such as the database become the bottleneck, and a default model in code can differ from the lab's, so check Langfuse traces. See [Scaling with a LangGraph dispatcher](scaling-with-a-langgraph-dispatcher.md).
- **Use one thread per item if any may need a human.** A shared thread lets one paused item hold up the rest.
- **Let the harness learn, not the weights.** Have the agent review its runs and update its markdown, state and memory (inference-time "training").

## 3. Choosing a model

Source: [The LLM labs landscape](llm-labs-landscape.md), [Dense and Mixture of Experts models](dense-vs-moe-models.md), [Quantization](quantization.md), [Distillation and model variants](distillation.md), [Model file formats and how to read model names](model-formats-and-names.md).

- **Weigh four things: intelligence, speed, token cost and privacy.** Frontier models tend to win on the hardest tasks. Open-weight models tend to win on cost and control.
- **Use leaderboards to shortlist, not to decide.** Artificial Analysis gives a quick view of intelligence, speed and cost. Treat it with a pinch of salt and test the shortlist on your business task. See [Reading AI benchmarks](reading-ai-benchmarks.md).
- **Do not assume open-weight is cheapest.** Hosting an open model costs money, and a cheap proprietary model can undercut it.
- **Shortlist two or three candidates per task and test them on your own task.** Do not try to track every release. Names and versions change fast.
- **Read the license.** Open-weight is not the same as open-source.
- **Compare on quality, not size.** A larger MoE model is not necessarily smarter, because only the active parameters do the work.
- **Dense or MoE.** Memory follows total parameters and speed follows active parameters. Dense gives slightly better quality for the memory. MoE gives much better speed if you have the memory. Try both on your task.
- **Quantization.** 8-bit costs very little quality, so it is a safe default. At 4-bit, test on your own task: benchmarks understate the loss, and coding work shows it most. Prefer a quantization-aware trained (QAT) model if one exists.
- **Quantize rather than shrink.** Lowering precision costs far less quality than moving to a model with fewer parameters.
- **A distilled (smaller) model is a weaker model.** Do not expect flagship quality from a small sibling, and do not mix up "4B" (size) with "Q4" (precision).
- **Check names on the model page.** There is no naming standard, and the same label can mean different things.
- **Size the memory with the formula.** GB = billions of parameters x bits per weight / 8, plus room for the context.

## 4. Running models yourself

Source: [Running LLMs on your own machine](running-llms-locally.md), [Choosing hardware for an inference server](inference-server-options.md).

- **Use the OpenAI-compatible API.** Ollama, LM Studio, vLLM and SGLang all offer it, so you can switch between local and hosted models by changing the base URL and model name.
- **Match the tool to the job.** Ollama or LM Studio for one person, vLLM or SGLang for many users on NVIDIA or AMD GPUs.
- **Look at more than memory size.** Memory decides whether a model fits. Memory bandwidth, active parameters and compute decide how fast it runs. NVIDIA cards are often faster than a Mac.
- **Leave headroom.** A model that barely fits has no room for the context. Check the real fit with a tool such as `llmfit`.
- **Choose hardware from the use case, not the biggest model.** A mini PC or Mac mini is enough for a personal coding assistant on a model around 27B. A rented GPU is enough to experiment. A large-memory box or a GPU server is for teams and production. **(my addition: this mapping is my reading of the course table)**
- **Rent before you buy.** An hour on a rented GPU costs about $2 and lets you try models and a vLLM server first.
- **Plan for on-premises needs.** Some customers require that data never leaves their hardware. That is when you run models locally with Ollama or vLLM.
- **Ask a local model for structured output,** by passing a JSON schema as the format and validating the reply with the same Pydantic model.
- **Leave context headroom locally.** Set a larger context window than your input needs, since some models reason even when told not to.
- **Check disk and RAM before pulling a model,** and expect the first call to be slow while the model loads.
- **Local is not free.** There is no API bill, but there are hardware and electricity costs, and the machine is fully loaded while it runs.
- **Small local models are useful but weaker.** A 4B model is roughly a hundred times smaller than frontier models, which makes it impressive for its size, but it scored lowest in the course comparison. Check the amount or field correctness too, not just the label.
- **A model with fewer effective parameters can be much faster at similar accuracy.** In the course, a 2B-effective Gemma finished in 73 seconds against 240 for a 4B-effective one, with similar decision accuracy.
- **Keep your application behind the OpenAI-compatible interface,** so that a local, rented-GPU or hosted model can be swapped in without rewriting it. **(my addition)**
- **Re-check prices.** The course's hardware prices are a September 2026 snapshot that moves with memory prices. Separate measured speeds from estimates.

## 5. Using model providers and routers

Source: [OpenRouter and choosing your provider](openrouter-providers.md).

- **Treat the provider as configuration.** The same model name can mean different precision, features and price depending on who serves it.
- **Test, then pin.** Try a few providers with your real prompt, and list only the ones that pass on quality, stability and price.
- **Keep a short ordered list, not one provider.** You need a fallback, but only among vetted providers. Set `allow_fallbacks` to `False` so no untested provider is chosen silently.
- **Set `require_parameters` when you depend on a feature,** such as structured outputs. Set `quantizations` if precision matters.
- **Do not budget from list prices.** Routing moved real cost to 3x above list in one test and below list in another. Budget from a measured run.
- **Plan the production step.** A direct provider account gives control, speed options and no router fee, but you own the fallback logic. Bringing your own key into OpenRouter keeps the routing for free.
- **Compute the cost yourself when you go direct.** Convert the token counts in the response into a price, since no router reports it for you.
- **Exclude a misbehaving provider.** If one provider ignores a setting such as reasoning effort, add it to `ignore` instead of abandoning the model.
- **Measure speed per provider too.** The same model can be several times faster on one provider, and sometimes cheaper as well.
- **Know where your data goes.** Your requests go to whichever provider serves them, so a pinned list also documents that. **(my addition)**

## 6. Managing cost

Source: [Token pricing and unit economics](token-pricing-and-unit-economics.md).

- **Quote cost per business task, not per token.** For example, "one claim costs about $0.00024, so 10,000 claims is about $2.40 a month". Get it from a real test.
- **Quality first, then cost.** Make the prompt reliably accurate. That may let you move to a smaller, cheaper model, which saves far more than trimming tokens.
- **Choose the cheapest model that meets the bar** (the Pareto frontier for your task), and re-check as models and prices change.
- **Rewrite bloated prompts wholesale, and do not wordsmith.** Cut noise and send only what is relevant to the task. Trimming a few words is rarely worth the time.
- **Budget output and reasoning.** They cost the most. Decide how much reasoning to allow, because more reasoning means more accuracy and more cost.
- **Design for caching.** Keep the stable part of a prompt first and the changing part last, so more of it counts as cached input. **(my addition: follows from how prefix caching works)**
- **Coding-agent habits.** Keep `AGENTS.md` short. Use `/compact` or `/clear` often, and `/clear` when changing topic. Avoid resuming a full session. Compact before you walk away, while the cache is warm.
- **Compare on quality, cost and speed together,** on the client's own task. This is how you pick a model with a customer.

## 7. Evaluating and comparing models

Source: [Comparing models: trade-offs, the Pareto frontier and plots](comparing-models-pareto-plots.md), [OpenRouter and choosing your provider](openrouter-providers.md), [Token pricing and unit economics](token-pricing-and-unit-economics.md), [Evaluating agents](evaluating-agents.md), [Observability with Langfuse](observability-with-langfuse.md).

- **Start from the business and non-functional requirements.** Sit with the customer and learn the budget, latency limit and data constraints first. Apply candidates to their problem and do not decide from public benchmarks alone.
- **Compare per task.** Divide cost and time by the number of cases before comparing runs.
- **Read results as a Pareto frontier.** Drop models that another model beats on cost and accuracy. Then pick the most accurate model within your budget or time limit. Reusable plotting code is in the linked note.
- **Plot accuracy against cost and accuracy against speed,** colour the points by where they ran, and use a log scale if prices span a wide range.
- **More reasoning is not always better.** In the course, high reasoning effort scored slightly lower than low and cost more. It may be noise, so test each setting and repeat the runs.
- **Run about 20 repeated sets before a final conclusion.** One run of 20 cases is only a first look.

- **Compare accuracy, cost and speed side by side, on a real task.** This is how you choose a model with a customer. A model that wins on one axis often loses on another.
- **Know the baseline.** If 12 of 20 cases are "approve", a model that always says "approve" scores 60%. Anything at or below the baseline is useless. Check the class mix before judging a score. Accuracy alone can mislead, so use a confusion matrix (see below).
- **Test only answerable cases.** Leave out cases where the model is never given the needed information, because they measure a data gap, not the model. Handle those separately.
- **Score the whole outcome, not just the label.** In the course test, a model could pick the right decision but the wrong payout (for example 16 right decisions but only 14 with the right amount). Use the stricter score as the headline.
- **Do not assume price or reputation predicts quality.** In the course run, the priciest model (Kimi K3, 11 cents for 20 calls) did no better than cheaper ones, and DeepSeek V4.1 Flash got more right for less. The strongest-sounding model is not necessarily best on your task.
- **Decide how much speed and accuracy each matter.** The fastest models in the test (23 to 37 seconds for 20 calls) were less accurate. A model that always reasons took almost ten minutes. Latency-sensitive tasks may accept some accuracy loss, and batch tasks may not.
- **Prefer a judge with a reference answer.** When you have a curated test set, have the LLM judge compare against the golden answer (A, B, C or F) instead of grading blind. Add concrete examples per grade, use a different model family from the agent, and spot-check against human grades. See [LLM as a judge with a reference answer](llm-as-a-judge-with-a-reference-answer.md).
- **Do not trust a self-improvement loop blindly.** Automated loops game the metric. Keep a rollback and a human approval where the change matters. See [Self-improving agents](self-improving-agents.md).
- **Give an improver agent guardrails, not just goals.** Improve accuracy, judge grade, cost and time, but never below a held-out-set accuracy, a judge-grade floor and a spend budget. Keep a change only when one measure beats the noise and nothing gets much worse.
- **Build the agent from a config.** Model, reasoning effort and prompt as data, passed into the graph's state, so an improver (or you) can swap them and re-run an evaluation on demand. See [Self-improving agents](self-improving-agents.md).
- **Calibrate a judge with known cases.** Give it the same answer, a wrong one, a vague one and a clearly better one, and check it returns B, F, C and A. See [LLM as a judge with a reference answer](llm-as-a-judge-with-a-reference-answer.md).
- **Know your noise before trusting a gain.** With 25 claims, repeat runs moved accuracy by several points. Use thousands of cases or model-generated test data when you can, and set a noise threshold so small gains are not counted. See [Self-improving agents](self-improving-agents.md).
- **Choose versions on held-out results only.** The improver sees the evaluation set's mistakes, so judging by that set overfits (better on baggage, worse elsewhere). See [Self-improving agents](self-improving-agents.md).
- **Keep a human approval on automated changes.** It turns self-improvement into a reviewed post-implementation process. Review runs in Langfuse **Sessions**.
- **Treat a rolled-back round as normal.** In the product run, reasoning low won, medium was rolled back, and a different model won big. Let the rule decide, and approve recipe changes as carefully as config changes. See [Self-improving agents](self-improving-agents.md).
- **Keep a held-out set the loop never sees.** Same train/test discipline as machine learning, even though you tune prompts and models, not parameters.
- **Put a hard credit limit on the API key.** A budget in the prompt is not a fail-safe for an autonomous agent. Set the cap at the provider. See [Self-improving agents](self-improving-agents.md).
- **Add real sign-in before going online.** Use a managed auth service, turn sign-ups off if the user set is fixed, and send only public keys to the browser.
- **Check the reasoning setting.** Some models always reason and give you no effort control. Reasoning costs time and money, so verify the provider honors the setting you chose.
- **Run it more than once.** With only 20 cases, one run can be a fluke. Repeat the test to see whether the results hold.
- **Keep experiments cheap.** Know the likely spend before you run (the course lab warns it may cost about 25 cents), keep a small mode for fast iterations, and widen the test only when the setup works.
- **Keep testing new candidates.** Browse the popular and cheap models on the router for ones that get most answers right at a low price.
- **Tighten the input for smaller models.** Shorter, on-point inputs matter less for input cost than for quality: smaller models do better with more signal and less noise. In the course, the policy text shrank from 1,369 to 808 words and the prompt from 2,694 to 1,055 tokens by splitting the policy into sections and sending only the ones relevant to each case, with a leaner claim record.
- **Use a coding assistant to tighten prompts.** The lecture suggests asking one to help make a prompt much shorter, then re-testing to confirm quality held.
- **Prefer direct measurement for evals.** Compare with a curated golden set, or measure a real outcome such as replies, revenue or profit. Use an LLM judge or a human where code cannot score the output.
- **Give an LLM judge a rubric with scored examples.** List the dimensions, and show what a 1, 2, 3, 4 and 5 look like for each, so scores are repeatable.
- **Let the judge verify, not just opine.** Give it tools to check cited sources against the report, or ask it to confirm the output matches a golden answer when wording can differ.
- **Track a portfolio of metrics.** Pair agent-level metrics you can move directly with business metrics such as profit or alpha. A business metric alone is noisy and has outside causes such as seasonality.
- **For yes/no decisions, report the confusion matrix.** Count false positives and false negatives separately, and report precision (of the yeses, how many were right) and recall (of the real yeses, how many you found).
- **Ask the business which error costs more,** then evaluate both and prompt the agent to lean that way on borderline cases. For claims, a wrongly rejected valid claim often does more damage (reputation, appeals) than an occasional wrong approval.
- **Redraw the matrix instead of memorising precision versus recall.** Precision runs along the predicted-yes column. Recall runs along the actual-yes row.
- **Score multi-outcome decisions by cost.** Build the matrix of agent decision against correct decision, and get a penalty per kind of mistake from the business (for example $1,500 for a wrongful decline, the amount paid for a wrongful payment, $50 for a needless referral). Aim for the lowest average penalty.
- **Pair the cost metric with the straight-through rate.** Otherwise an agent that escalates everything looks cheap and does no work.
- **Use Cohen's kappa when one answer dominates.** Plain accuracy can look good for an agent that always says yes. Kappa scores chance-level as 0.
- **Use a suite of metrics:** accuracy, kappa, cost of mistakes, straight-through rate, and precision and recall on the key decision.
- **Trace every model and tool call from the start.** Record inputs, outputs, tokens, cost and time per unit of work (for example per claim), in a platform such as Langfuse or LangSmith.
- **Keep datasets, experiments and scores together.** Store test inputs with the correct answers, run each agent version over them as a named experiment, and compare runs side by side.
- **Score per item and per run.** Per-item evaluators (the cost penalty) and whole-run evaluators (average penalty, straight-through rate) answer different questions.
- **Build a harder dataset when the agent aces the current one.** At full marks you cannot see an improvement.
- **Surface the agent's log inside the product for power users.** Show the explanation and evaluations beside the business outcome, like an audit trail, so ops teams need not open the tracing tool. Treat how much to show as a business requirement.
- **Keep keys out of sight and save your `.env`.** Delete any API key that appeared on screen, and save the file or the variables will not load.
- **Settle design questions by experiment.** To test "business logic belongs in code", run a baseline and a version with a calculation tool, change only that, and compare the metrics. In the course the tool cut the penalty from $5,300 to $640 for about 0.4 cent more per run.
- **Compare on the business metric, then weigh the cost.** A slightly higher LLM cost is an easy decision when quality and the core penalty metric improve. Show cost beside quality.
- **Repeat runs and change one thing at a time.** LLM runs are noisy. Three repeats and a single change per experiment make the comparison trustworthy.
- **Look at where errors come from, not just how many.** Splitting decision errors from amount errors showed the real problem was arithmetic, which pointed to the fix.
- **Keep the context visible while diagnosing.** Put the policy straight into the prompt (not behind a tool) so the trace shows exactly what the model saw.
- **Check tool docstring settings.** In LangChain, use `@tool(parse_docstring=True)` for per-argument descriptions. A review by a coding agent is a cheap way to catch such silent mistakes.

## 8. Building with a coding agent

Source: [Building your own harness, and reviewing it](building-your-own-harness.md), [Working with coding agents](coding-agents-be-the-boss.md), [MCP and skills](mcp-and-skills.md), [The ADLC](adlc-and-the-project-brief.md), [Hardening a repo](hardening-a-repo.md).

- **Be the boss of the coding agent.** You are accountable for what ships. Ask hard questions, demand evidence, check the sensitive lines. You do not have to read every line, and "that was Claude" is never an excuse.
- **Do not get lazy after a few good runs.** Keep digging in.
- **Keep `AGENTS.md` short and clear.** Say what to do more than what not to do, mark the key rules IMPORTANT, and link to detail files (progressive disclosure). Experiment and adjust.
- **Use auto permission mode.** Manual mode causes decision fatigue. Keep bypass mode for sandboxes. Add allow and deny rules in `settings.json` for finer control.
- **Plan in phases with success criteria,** commit often as checkpoints, and ask for a few approaches with pros and cons.
- **Treat the repo as the memory.** Keep organized markdown records, committed so the team shares them.
- **Add MCP servers or skills for abilities you do not want to write,** for example Playwright so the agent can test its own work.
- **Harden the repo.** Enforce formatting, linting, type checks, unit tests with a coverage floor and end-to-end tests on every commit, and forbid skipping them.
- **Know which ADLC is meant.** Building agents, or building software with agents. Use the three Hs: harness, hardening, humans.
- **Write the brief for a non-technical reader,** including what is out of scope.
- **Write the spec as intent.** Say why you are building it and what you want, and leave the how to the agent. Put it in a file such as `HARNESS.md`.
- **Plan first, and review the plan.** Ask for a phased plan, read it, and consider asking another LLM to check it before building.
- **Build in phases and let it test itself,** then try the result on a small real set of cases.
- **Treat questions the agent raises as business decisions.** For example, what to do when a claim is approved for zero dollars. Take them to the owner.
- **Passing tests do not mean the code is good.** A human stays accountable and reads the code, even from a strong model.
- **Raise the standards when a pilot becomes a product.** Pilot code copied forward brings hard-coded values, duplicated helpers, tangled imports and giant functions.
- **Look for the usual smells.** One way to do each thing, harness code separated from domain code, short functions, a single place for configuration.
- **Do not script the agent.** Long step-by-step prompts are a sign you want plain code. Give a goal and tools.
- **Turn each review finding into a process change.** Confirm, fix, search for the same problem elsewhere, retest, then update the process file, the code standards and the status notes.
- **Add a fresh reviewer.** A sub-agent that did not write the code checks the change against the standards.
- **Compact the context before a big follow-up task.** Check usage with `/context` first. (my addition: the lecture did it before the fix; it is the same cost habit as section 6)

## 9. Getting ready for the role

Source: [What is an FDE?](fde-role-and-roadmap.md).

- **Build a portfolio.** Solve a real business problem with LLMs or agents, at work if possible, otherwise on your own, and put it on GitHub.
- **Make a course project your own.** Apply it to a different business area you know, add your own take, and write up what you did and learned.
- **Show customer partnership.** Gather requirements, build to them, prove it with evaluations, collect feedback and make sure it is adopted. Internal customers count, and it does not have to be an AI project.
- **Read what FDE means in each job ad.** It can mean a lab-employed engineer placed at a client, or any customer-facing applied AI engineer.

## 10. Leading a client project

Source: [The Agent Development Lifecycle](agent-development-lifecycle.md), [Prioritising AI use cases](prioritising-ai-use-cases.md), [Systems architecture around the agent](systems-architecture-around-the-agent.md), [Where the agent runs](where-the-agent-runs.md), [Governance of an AI project](ai-project-governance.md), [How much autonomy](how-much-autonomy-to-give-an-agent.md), [Responsible AI](responsible-ai.md), [Handover and adoption](handover-and-adoption.md).

- **Set evals, a baseline and success criteria in discovery.** Agree how success is measured in business terms before building, and measure where the client is today.
- **Plan adoption on day one.** Name who must use the solution and how adoption success will be judged.
- **Curate the client's proprietary data early.** It is a main way the solution differentiates the client.
- **Protect time for R&D, and say it is uncertain.** Align on a target date, but state the major risks and the proof points needed to commit to it.
- **Plan maintenance before handover.** Monitoring, incident handling, human feedback, drift and bias tests, and a plan to upgrade, merge or retire systems.
- **Prepare a plan B and plan C during R&D.** If experiments show plan A will not meet the goal or timeline, you already have alternatives that still deliver value.
- **Drive adoption even when it is not your job.** Influence the sponsor: ask the right questions, set up communication, get the right people talking. An unused project is not a success.
- **Transfer knowledge to the client's engineers** during development, and help make sure the client has the right people in the right seats.
- **Before ranking use cases, ask three questions.** Does it avoid the Week 2 traps, does it use proprietary data, integrations and evals, and is it automation, acceleration or differentiation? Rank differentiation first. RICE (reach, impact, confidence, effort) can then order the shortlist.
- **Feed learnings back to your employer** or your management: common components, a shared data layer, and the next project idea for the client's discovery.
- **Put shared layers around the agents.** Common LLM and MCP gateways (models, versions, tool permissions, monitoring), common integrations to internal systems, and an enterprise context layer fed from sources of truth, with data quality and governance behind it.
- **Keep those layers lightweight for now.** Avoid heavyweight, opinionated platforms; expect a redesign within a year. Keep prompts with the applications, not in a central template store.
- **Host agents like any Python program first.** Lambda, ECS, Cloud Run, Kubernetes or Render. The agent is I/O bound; inference and tools do the heavy lifting.
- **Choose a managed runtime for the extras,** such as identity, memory and permissions, not for scaling. Be wary of lab-run agents: you get the lab's harness and only its models.
- **Agree governance at inception.** Name the sponsors, roles and a sign-off tollgate at the end of each phase: scope and budget, approve the build, go/no-go, program success, change management.
- **Set up three governance levels:** a weekly working group, a monthly project committee, and monthly or quarterly firm-wide leadership that checks for overlap across projects.
- **Decide autonomy per action, by risk.** Weigh risk appetite, consequence, verifiability, reversibility, and security, privacy and IP. Split actions into automatic, approval first and prohibited.
- **Turn human-in-the-loop decisions into product features:** a review screen, an audit trail, and a delay plan (timeouts, escalation, delayed large payments, no double payments).
- **Track agents as software assets, not staff.** Give them scoped technical identity and spending limits, but keep an inventory framed by the problem each solves, with an accountable business owner. Push back gently on HR-style rosters and org charts.
- **Cover all six responsible-AI pillars in the plan:** safety, fairness and bias, security, privacy, transparency, accountability. Give each relevant one an owner and a sign-off up front, and budget for it during and after the project.
- **Test for bias at every stage,** from the evals and data curation onward, and have the right team sign off.
- **Treat an LLM provider as a technical dependency.** Run the normal information security review: the vendor, the contract, the risk and the data sent. Check the documented training policy, and remember paid business accounts of mainstream labs do not train on your data.
- **Minimize personal data in prompts.** Send only what the task needs, and redact or check with guardrails or a decision model.
- **Never blame the LLM.** A human is accountable: human in the loop for consequential actions, an audit trail with alerting, and a clear owner. You build with AI, you are not a user of it.
- **Hand over so you can walk away:** ownership and escalation, full knowledge transfer, and ongoing measurement of evals (drift), adoption and bias (often quarterly).
- **Drive adoption with transparency.** Training and support, top-down sponsorship, honest communication about job changes, provable accuracy, open usage and value numbers, and authentic champions. Avoid vanity metrics like tokens consumed.
- **Keep ownership, governance and change management running through every phase.**

## 11. Securing agents

Source: [Agent security: three risks](agent-security-three-risks.md), [Safety guardrails](safety-guardrails.md), [API, MCP and model gateways](api-mcp-and-model-gateways.md), [Amazon Bedrock AgentCore](amazon-bedrock-agentcore.md), [AgentCore Gateway](agentcore-gateway.md), [Defence in depth with Cedar](defence-in-depth-guardrails-with-cedar.md).

- **Think in three risks:** the runtime, the scope of the APIs, and prompt injection. The first two stop mistakes, the third stops attacks, and tight limits on 1 and 2 cap the damage of 3.
- **Enforce limits in the API, not the prompt.** Use read-only scopes, a dedicated agent identity, and fine-grained permissions, so the agent cannot break them whatever it does.
- **Only grant access whose worst case you can monitor and reverse.** For sensitive mailboxes, draft but never send, or give the agent its own mailbox so mail is clearly from an AI.
- **Use a ring-fenced runtime for production agents** (such as AgentCore) and sandbox anything experimental.
- **Plan and sign off security in every phase** with the client's information security team.
- **Check every agent for the lethal trifecta** (private data, untrusted content, external communication) at launch and again after any change. Remove or gate at least one property, and record in the handover which are absent and why.
- **Treat a wide-scope API as two properties in one:** an agent that can move money and reads untrusted text is already high risk.
- **Layer guardrails:** an LLM validator, coded checks as a last line (PII, API keys, banned content) on both input and output, a user flag button with a real review process, and golden test data for the validators.
- **Agree the gateways up front.** An API gateway, an MCP gateway and a model gateway give one place for keys, limits, logs, tool permissions, budgets and fallbacks. Check whether the client's existing API platform (Azure API Management, Kong, AWS API Gateway) already does the job.
- **Ask what migrating off the gateway would cost** before choosing. Lean lightweight unless the client wants the all-in package (AgentCore), and then accept the lock-in knowingly.
- **Do not read "partial" as production-ready** in gateway comparison tables (preview, experimental or limited).
- **Enforce each important control in layers:** a model check, a gateway policy, and a limit inside the app itself. Make the last one hold even if the gateway is bypassed.
- **Let the gateway hold downstream credentials.** The agent should never see the API key. Authenticate the caller (SigV4 or OAuth), authorise with a policy, then attach outbound credentials.
- **Write good operation IDs and docstrings** for every endpoint exposed as a tool. The model reads them as the tool description.
- **Roll out policies in log-only mode first,** review what would have been blocked, then enforce.
- **Do not rely on keyword filters for prompt injection.** Add a separate screening model (structured output, reason before verdict) that reads documents before the main agent, and refer flagged items to a person with the reason.
- **Test the screener for false positives as well as catches,** on your ordinary data. A weaker model can flag many normal items, and a stronger small model may flag none. Keep attack examples as golden data.
- **Do not assume a model resists injection.** Test each model you deploy, because an older or cheaper one may follow a hidden instruction a newer one ignores.
- **Use framework hooks (before and after the model) for guardrails.** Add checks before the agent runs, before each model call, and on the reply, such as an approval-too-high stop.
- **Check AI-generated vulnerability reports** before sending them. A human is accountable for their quality.

## Adding to this page

Add a bullet in the closest section, with a link to the note that explains it. Keep each item to one or two sentences, and mark anything that does not come from the course.

## Related

- [Index of notes](README.md)
