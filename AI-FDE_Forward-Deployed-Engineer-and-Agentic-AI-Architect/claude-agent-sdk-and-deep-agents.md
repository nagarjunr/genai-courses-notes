# Ready-Made Harnesses: Claude Agent SDK and LangChain Deep Agents

The two most "batteries-included" options on the [framework spectrum](agent-frameworks.md) are the **Claude Agent SDK** and LangChain **Deep Agents**. You do not write the tools or the loop. You configure a harness that already has file tools, a task list and sub-agents. This note shows what that configuration looks like, using one job given to both, and what an AI FDE or architect should take from it.

## The job: work a whole queue

Until now the UnderCover insurance agent judged one claim at a time. Here it gets a goal for the whole queue: decide every claim, and leave notes where a person needs to follow up. It works on a **claims desk**, a folder it can read and write:

```text
claims desk/
├── claims/              to decide
├── policies/
├── customers/
├── policy_wording.md
├── claims_manual.md
├── company.json         the limits
└── decisions/           its output
```

Three ideas from the lecture's slide:

1. **One instruction.** Decide every claim and leave a note for the handler.
2. **No tools from us.** The harness already reads, searches and writes files.
3. **Scored afterwards.** Its decisions are compared with the answers of human handlers.

```mermaid
flowchart TD
    I["One instruction<br/>decide every claim"] --> M["Main agent<br/>task list: one task per claim"]
    M --> S1["Sub-agent: claim 1<br/>fresh context"]
    M --> S2["Sub-agent: claim 2<br/>fresh context"]
    M --> S3["... one per claim"]
    S1 --> D["decisions/<br/>approve, decline or refer"]
    S2 --> D
    S3 --> D
    M --> H["handover.md<br/>what was decided, what to know"]
    D --> E["Scored against the handlers' answers"]
```

The main agent keeps the plan and hands each claim to a **sub-agent** with a fresh context. A sub-agent reads one claim, looks up its policy, picks **approve, decline or refer** and writes the decision file. When the queue is done, the main agent writes a short `handover.md`.

## Configuring the Claude Agent SDK

The SDK drives the same agent that runs in Claude Code from your own Python code. This is the configuration from the lecture slide:

```python
TOOLS = ["Read", "Glob", "Grep", "Write", "Task", "TaskCreate", "TaskUpdate"]

options = ClaudeAgentOptions(
    model="claude-sonnet-5-5",
    cwd=str(DESK),
    tools=TOOLS,
    agents={"claim-handler": claim_handler},
    max_budget_usd=1.00,
)

async for message in query(prompt="Please work the queue.", options=options):
    ...
```

| Piece | What it does |
| --- | --- |
| `Read`, `Glob`, `Grep`, `Write` | Built-in file tools on the claims desk. |
| `TaskCreate`, `TaskUpdate` | The task list, which holds the plan. |
| `Task` | Hands work to a sub-agent. |
| `cwd` | The working directory, here the claims desk. |
| `agents` | The sub-agents the main agent may use, by name. |
| `max_budget_usd` | A hard spending cap for the run. |
| `async for ... in query(...)` | Runs the agent loop and streams its messages. Async Python is needed, but you do not have to understand it deeply to use this. |

The lecture's own options object also did these things (the slide shows the short form above):

- Set the **model** and the **reasoning effort**.
- **Added the task instructions** to Claude Code's built-in system prompt rather than replacing it.
- Listed the **tools** and the **allowed tools**.
- Passed in the **sub-agent**.
- Turned off **permission prompts**, so it runs without asking.
- Stopped it reading Claude Code's **automatic memory files**, which would confuse the run.
- Turned off the **default Claude.ai MCP servers**.
- Set a **maximum budget**.

A sub-agent is defined with an `AgentDefinition`. It has three things: a **description** that tells the main agent when to use it, its own **system prompt**, and the **tools** it may use.

## Configuring Deep Agents

Deep Agents is LangChain's version. It is built on `create_agent`, so the code looks similar, but it supplies the file tools for you. Slide version:

```python
llm = ChatOpenAI(
    model="deepseek/deepseek-v4.1-flash",
    base_url=OPENROUTER_BASE_URL,
    reasoning_effort="low",
)

agent = create_deep_agent(
    model=llm,
    system_prompt=INSTRUCTIONS,
    subagents=[claim_handler],
    middleware=[TodoListMiddleware()],
    backend=FilesystemBackend(root_dir=DESK, virtual_mode=True),
)
```

| Piece | What it does |
| --- | --- |
| `ls`, `read_file`, `grep`, `write_file` | Built-in file tools, with no code from you. |
| `write_todos` | The to-do list tool. It comes from the `TodoListMiddleware` that is added here. |
| `task` | Hands each claim to a fresh `claim_handler` sub-agent. |
| `backend=FilesystemBackend(root_dir=DESK, virtual_mode=True)` | Gives the agent access to the claims desk as its file system. |
| `model=llm` | Any model through the OpenAI-compatible interface. Here, a cheap model on [OpenRouter](openrouter-providers.md) with low reasoning effort. |

## Running it and reading the result

Both harnesses are run the same way: **iterate over what the agent streams back and print each step**, so you can see which tools it uses.

- **Claude Agent SDK:** `query(prompt=..., options=...)` behaves like a generator, so you write `async for message in query(...)`. Treat it as a normal `for` loop that happens to be async. The final message holds the result and the cost.
- **Deep Agents:** call `agent.stream(...)` with the user message (here "Please work the queue.") and a limit on how many agent steps it may take (the lecture used 200). Each item it yields tells you which part of the agent produced an update, and you print it.
- **Printing is optional.** The lecture's helper that describes each tool call only makes the output readable. The loop is the essential part.

While it runs, you can watch the `decisions/` folder fill up as sub-agents finish, then the handover note appear. A visible file system makes the agent easy to monitor.

### What the lecture's runs showed

| | Claude Agent SDK | Deep Agents |
| --- | --- | --- |
| Model | Claude Sonnet 5.5 | DeepSeek V4.1 Flash through OpenRouter |
| Score on 5 claims | 5 of 5 | 5 of 5 |
| Cost | about 40 cents | just under 4 cents |
| Handover note | Decisions, items to escalate to a person, and extra observations | A results table and more detail, with some items flagged |

- **Value beyond a loop.** In the handover note the agent flagged that one declined claim would probably lead to a complaint. A plain Python loop would not have produced that. This is the payoff of giving the agent the whole queue.
- **Not perfectly reliable.** Over six or seven runs the Claude agent scored 5 of 5 every time but once, when it scored 4 of 5. Much of the rest of the course is about making agents more reliable. With only five claims one run proves little, as in [comparing models](comparing-models-pareto-plots.md).
- **Little engineering for a lot of result.** The lecturer's point: configuring an options object and running the harness did the whole job. That is what a ready-made harness is for.
- **Names matter a little.** The Deep Agents prompt says "to-do list" and the Claude one says "task list", to match each tool's name. A model would probably cope with either, but being precise is free.

### Experiments the lecture suggests

Different models (smaller or larger), higher or lower reasoning effort, the full 20 claims, tighter prompts, a cheaper or free model, and removing the sub-agent to see how doing everything in one context affects reliability.

## Side by side

| | Claude Agent SDK | Deep Agents |
| --- | --- | --- |
| Where it comes from | The agent inside Claude Code | LangChain, built on `create_agent` and LangGraph |
| File tools | `Read`, `Glob`, `Grep`, `Write` | `ls`, `read_file`, `grep`, `write_file` |
| Task list | `TaskCreate`, `TaskUpdate` | `write_todos` (via `TodoListMiddleware`) |
| Sub-agents | `Task` with an `AgentDefinition` | `task` with `subagents=[...]` |
| Models | Designed for Anthropic's | Any |
| Cost for 5 claims in the lecture | about 40 cents (Claude Sonnet 5.5) | about 3 cents (DeepSeek V4.1 Flash) |

The code is very similar in both, which is the point: with a ready-made harness you spend your time on the prompt, the sub-agent definition and the configuration.

## Should it even be an agent?

The lecturer flagged his own design as an **anti-pattern**. The main agent's prompt lays out a fixed recipe: go through the queue, one sub-agent per claim, decide, write a file. Whenever you write orchestration logic with a step-by-step formula, ask whether **plain code** would be better: loop over the claims and call a handler. Here it would. That is autonomy where none is needed.

He kept the agent because it sets up later work that does need judgment, such as noticing that the same customer is making similar claims across several claims. A fixed loop cannot do that, and an agent with a wider view can.

```mermaid
flowchart TD
    A["Steps are fixed and known?"] -- "Yes" --> B["Write a loop in code<br/>call an LLM per item"]
    A -- "No, needs judgment<br/>across items" --> C["Use an agent with autonomy"]
    B --> D["Cheaper, predictable, testable"]
    C --> E["More capable, harder to predict and test"]
```

## Common pitfalls

- **Autonomy you do not need.** If the prompt describes a fixed sequence, a coded loop is cheaper and more predictable.
- **Letting ambient settings leak in.** Claude Code's own memory files and default MCP servers can change an agent's behaviour. Switch them off for a controlled run.
- **No spending cap.** Agent runs make many model calls. Set a budget on every run.
- **Running with permission prompts off.** Fine for a controlled lab on a scratch folder. Not fine on real data. (my addition: tie it to [permissions and sandboxes](harness-engineering.md#the-seven-parts-of-a-harness))
- **Trusting the agent's own summary.** Score its output files against known answers.

## Vocabulary

| Term | Meaning |
| --- | --- |
| Claims desk | The folder of inputs, reference documents, limits and outputs the agent works in. |
| Sub-agent | A separate LLM run with a fresh context that handles one piece of work and reports back. |
| `AgentDefinition` | How the Claude Agent SDK describes a sub-agent: description, system prompt, tools. |
| Middleware | Code added around the agent loop, such as the to-do list in Deep Agents. |
| Backend | In Deep Agents, where the agent's files live. |
| Handover note | A file the agent writes at the end for a person: what was decided and what to know. |
| Refer | A decision that sends a claim to a human instead of approving or declining. |

## Related

- [Harness engineering](harness-engineering.md): why these ready-made harnesses matter and what the harness includes.
- [The spectrum of agent frameworks](agent-frameworks.md): where these two sit.
- [Building an agent with LangChain create_agent](langchain-create-agent.md): the layer Deep Agents builds on.
- [Best practices for an AI FDE or architect](best-practices.md): the checklist.
