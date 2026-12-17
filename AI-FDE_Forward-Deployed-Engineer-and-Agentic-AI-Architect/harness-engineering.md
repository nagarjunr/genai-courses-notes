# Harness Engineering

Harness engineering is the skill of building everything around a language model so that an agent can do valuable work reliably, safely and mostly on its own, while a person stays in charge. The term is recent (2026). It follows two earlier "skills of the moment", prompt engineering and context engineering, and builds on both. This note explains the three stages, what a harness contains, and the seven parts the course lists.

## From prompts to harnesses

The skill that employers look for has moved outward, from the message to the whole system:

| Year | Skill | What you construct |
| --- | --- | --- |
| 2024 | Prompt engineering | The message sent to the LLM. |
| 2025 | Context engineering | The whole input the agent sees: prompt, tools, memory, retrieved facts. |
| 2026 | Harness engineering | The scaffolding around an agent or several agents. |

```mermaid
flowchart LR
    P["Prompt engineering<br/>the message"] --> C["Context engineering<br/>the whole input"]
    C --> H["Harness engineering<br/>the scaffolding around the agent"]
```

Why each shift happened, as the lecturer told it:

- **Prompt engineering faded** once everyone could prompt. Models also learned to work out what you mean without a special structure of background, context and the like.
- **Context engineering** took over in 2025: the question became how to build the entire input sequence that gives the agent the best chance. The lecturer credits a blog post by Philipp Schmid (Google DeepMind), with Andrej Karpathy adding his support.
- **Harness engineering** now looks past the input at the whole system: the checks, the state, the delegation, the permissions and the monitoring that let an agent take on bigger tasks.

## Context engineering in one picture

Context engineering treats the input to the model as several parts, and asks you to get all of them right, not only the user's message:

```mermaid
flowchart TD
    CTX["Context sent to the LLM"] --> A["Instructions<br/>system prompt"]
    CTX --> B["State or history<br/>short-term memory"]
    CTX --> D["Retrieved information<br/>RAG"]
    CTX --> E["Long-term memory"]
    CTX --> F["Available tools"]
    CTX --> G["User prompt"]
    CTX --> H["Structured output<br/>a format such as JSON"]
```

| Part | What it is |
| --- | --- |
| Instructions or system prompt | The overall framing, style and purpose. |
| State or history | The conversation so far, also called short-term memory. |
| Retrieved information (RAG) | Relevant extra material, selected cleverly and put into the input. Covered in a later week. |
| Long-term memory | Useful facts kept from earlier, found and added when relevant. |
| Available tools | What the model is equipped to do. The lecturer calls this a huge part of the job. |
| User prompt | The actual message. This is where prompt engineering began. |
| Structured output | A constraint that makes the reply fit a format such as a JSON schema. |

## What harness engineering is

Three short statements from the slides, all from early 2026:

- **Mitchell Hashimoto** (co-founder of HashiCorp): whenever an agent makes a mistake, take the time to engineer a solution so that it never makes that mistake again.
- **Ryan Lopopolo** (OpenAI): "Humans steer. Agents execute."
- **Vivek Trivedy** (LangChain): "Agent = Model + Harness. If you're not the model, you're the harness."

The lecturer's definition: **building the scaffolding around LLMs so that agents can take on increasingly impactful tasks, and deliver them reliably, safely and successfully, on their own, under your leadership.**

Reading the definition one phrase at a time:

| Phrase | What it asks of you |
| --- | --- |
| Increasingly impactful tasks | Bigger tasks in value and complexity over time. |
| Reliably | Repeatable results, not lucky ones. |
| Safely | Aligned and secure behaviour. |
| Successfully | You can measure and prove it achieves the business task. |
| On their own | The agent runs autonomously on complex work. |
| Under your leadership | You stay in the loop, approve and add judgment where needed, and you own the outcome and are accountable for it. |

### Harness user versus harness builder

The same word covers two quite different jobs. The course is mostly about the second.

| | As a **user** of agents | As a **builder** of agents |
| --- | --- | --- |
| Goal | Allow an existing agent to do more | Build an agent to do more |
| The agent | Claude Code, building the UnderCover agent for us | The UnderCover agent, deciding insurance claims |
| Its harness | `AGENTS.md`, the docs it links to, hooks and tests | The loop, tools, to-do list and sub-agents |
| In the course | Introduced with the first product build, and extended with each product change | Used from the swarm and self-improvement work onward |

- **User example:** adapting Claude Code with an `AGENTS.md`, progressive disclosure to other documents, hooks and tests, or giving it a Playwright MCP server so it can test its own work.
- **Builder example:** adding scaffolding around an agent you made yourself (here with LangChain) so it can take on bigger tasks.

Coding agents are covered because we all use them more and more, but the course is about being an FDE or AI architect who builds AI, so **building agents is the primary focus**.

### Example: harness engineering the UnderCover agent

The UnderCover agent assesses an insurance claim and decides whether to approve it. At first it handled one claim at a time. The course lists five ways to add value with a harness:

```mermaid
flowchart TD
    A["1. End goal<br/>every claim in the queue gets a decision"] --> B["2. Tools to find its own work and information<br/>waiting claims, policy wording, claims manual"]
    B --> C["3. To-do list<br/>plan the queue, tick off each claim"]
    C --> D["4. Fresh context per piece of work<br/>a sub-agent takes one claim, reports back in one line"]
    D --> E["5. Recover and hand back<br/>retry failed claims, unsure ones go to a human handler"]
```

| Improvement | What it adds |
| --- | --- |
| A loftier goal | The agent clears the whole queue, instead of judging one claim you hand it. |
| More tools | It can look up the claims manual. Earlier, five claims could not be decided correctly because that information was missing. |
| A to-do list | A tool for keeping track of what is left and ticking items off, which lets it work on bigger tasks. It is the same idea as asking Claude Code to follow a checked-off plan. |
| Sub-agents | Delegating sub-tasks so each runs with a fresh context. |
| Feedback loops | The agent sees what is not working and retries. Failed claims are tried again, and unsure claims go to a handler. |

## The seven parts of a harness

The slide titled "Harness engineering includes" lists seven parts:

```mermaid
flowchart TD
    H["Agent harness"] --> C["1. Context<br/>prompts, tools, memory"]
    H --> W["2. Workflow<br/>the loop the agent runs"]
    H --> S["3. State<br/>carried between steps"]
    H --> SA["4. Sub-agents<br/>delegation and teams"]
    H --> P["5. Permissions<br/>sandboxes and approvals"]
    H --> O["6. Observability<br/>traces and evaluations"]
    H --> SI["7. Self-improvement<br/>and recursive self-improvement"]
```

| Part | Meaning | Examples from the lecture |
| --- | --- | --- |
| **Context** | Everything from context engineering above. | Prompts, tools, memory, background information. |
| **Workflow** | How you run the loop, including checks along the way. | Run a check command after every turn to catch new code smells. A second agent reviews the first one's work. The course's `PROCESS.md` file and its commit-time controls. |
| **State** | Information kept between calls that survives stopping and restarting the agent. | Often the repo itself: "the repo is memory". |
| **Sub-agents** | Handing a task to another LLM call with a fresh context, possibly a different model. | Delegation. |
| **Agent teams** | Several agents, each in its own loop, working together toward one goal. Different from delegation. | Related ideas, agent swarms and fleets, come later in the course. |
| **Permissions** | Controls on what the agent can and cannot do. | Human approval for certain actions, and sandboxes so a mistake cannot go far. |
| **Observability** | Watching what the agent does and judging whether it works. | Monitoring, traces, evaluations. |
| **Self-improvement** | The agent learns from its own mistakes by changing its harness. | See the next section. |

The slide shows sub-agents and teams together as one item, "delegation and teams". The lecturer talked about them as two ideas, so both are listed above.

## Self-improvement and recursive self-improvement

These two terms are easy to confuse.

**Self-improvement.** Hashimoto's advice is for a person: when an agent errs, change its scaffolding. The agent can do the same for itself. For example, an `improve.md` file might tell it, at the end of each development cycle, to:

1. Look back and list what did not go to plan.
2. Find the root cause of each problem, meaning where it started to go off track.
3. Work out a fix so it will not happen again.
4. Add checkpoints that confirm the fix worked, and keep records.

A line in `PROCESS.md` such as "at the end of each cycle, follow `improve.md`" completes the loop.

**Recursive self-improvement (RSI).** Add one more step: the agent also reviews `improve.md` itself and finds ways to improve those instructions. It **improves the way it improves**, or in the common phrase, it gets better at getting better.

```mermaid
flowchart TD
    A["Do the work"] --> B["Follow improve.md<br/>find mistakes, causes, fixes"]
    B --> C["Harness gets better"]
    C --> A
    B --> D["Rewrite improve.md<br/>so the improving gets better"]
    D --> B
```

The second arrow, rewriting the improvement recipe, is what makes it recursive. In theory that compounds, which is why people mention exponential growth and the "singularity". The lecturer is clear that this is only an idea for now. Nobody is close to seeing exponential results from agent harnesses. The practical focus today is **incremental** improvement: an agent that learns from its mistakes and gets a little better at that.

## Build or buy: pick a framework and extend it

Harness engineering is not a strict build-versus-buy choice. It is a spectrum of how much you build and how much you take ready-made. A harness engineer typically **picks a framework and then extends it**. This is the same line as in [The spectrum of agent frameworks](agent-frameworks.md), seen from the harness side.

```mermaid
flowchart LR
    A["Direct LLM calls<br/>just the model"] --> B["LangChain create_agent<br/>the agent loop"]
    B --> C["LangChain Deep Agents<br/>files, to-dos, sub-agents"]
    C --> D["Claude Agent SDK<br/>Claude Code's whole harness"]
    A -. "build more" .- A
    D -. "buy more" .- D
```

| Choice | What you get | What your harness engineering looks like |
| --- | --- | --- |
| Direct LLM calls | Only the model. | Write the loops, `if` statements and JSON handling yourself, a whole harness from scratch. |
| `create_agent` (LangChain) | The agent loop. | Add tools such as a to-do list or file system access. No fuss with the JSON, loops and `if`s. |
| Deep Agents (LangChain) | To-do list, file system and sub-agent handling built in. It is built on `create_agent`, which sits on LangGraph. | Mostly configuring and adapting. Less to build, more to reuse. |
| Claude Agent SDK | The whole Claude Code agent, driven from code instead of the command line, with its tools and permission framework. | Finishing touches and final configuration. |

- **Provider support:** the LangChain options work with any model. The Claude Agent SDK is designed, tested and optimized for Anthropic models, though it can be used with others, as Claude Code can.
- **Trade-off:** on the left you code a lot and configure a little. On the right you configure mostly, with a little engineering still needed.
- **In the course:** the labs try Deep Agents and the Claude Agent SDK (see [Ready-made harnesses](claude-agent-sdk-and-deep-agents.md)). The product itself goes more to the left, extending `create_agent` with its own harness.

## Common pitfalls

- **Working only on the prompt.** A better prompt does not give you checks, state, permissions or monitoring.
- **Fixing a mistake once and moving on.** Hashimoto's rule is to change the harness so the mistake cannot recur, not to correct that one output.
- **Calling plain self-improvement "recursive".** Recursive means the agent also improves the improvement process itself.
- **Believing the exponential story.** The lecturer calls recursive self-improvement an idea, not an observed effect.
- **Mixing up the two meanings.** Tuning Claude Code with an `AGENTS.md` is harness engineering as a user. Building the scaffolding of your own agent is harness engineering as a builder.
- **Giving up the leadership role.** The agent runs on its own, but a person approves where it matters and owns the result.

## Vocabulary

| Term | Meaning |
| --- | --- |
| Harness | The scaffolding around the model: loop, tools, checks, state, permissions, monitoring. See [The agent loop](agent-loop.md). |
| Prompt engineering | Writing the message to the LLM. |
| Context engineering | Constructing the whole input sequence the model sees. |
| Harness engineering | Building the scaffolding around one or many agents so they work reliably and safely. |
| Sub-agent | Another LLM call with a fresh context, given part of the task. |
| Agent team | Several agents in their own loops, collaborating on a shared goal. |
| Harness user / builder | Someone who adapts an agent they use (Claude Code), versus someone who builds the harness of their own agent. |
| Deep Agents | LangChain's framework on top of `create_agent`, with a to-do list, file system and sub-agents built in. |
| Claude Agent SDK | A library for driving Claude Code's agent from your own code. |
| Sandbox | A restricted environment where an agent's mistakes cannot do wider harm. |
| Observability | Being able to see and judge what the agent is doing. |
| Self-improvement | An agent changing its own harness after learning from mistakes. |
| RSI | Recursive self-improvement: also improving the way it improves. |
| `PROCESS.md`, `improve.md` | Markdown files that describe a workflow, or a self-improvement recipe, for the agent to follow. |

## Related

- [The agent loop](agent-loop.md): the core of any harness, and why every tool call passes through it.
- [The spectrum of agent frameworks](agent-frameworks.md): the full list of frameworks and how to choose.
- [Building an agent with LangChain create_agent](langchain-create-agent.md): a harness built with a framework.
- [Building your own harness, and reviewing it](building-your-own-harness.md): the product built by hand, and a self-improvement example.
- [Best practices for an AI FDE or architect](best-practices.md): the checklist, including section 1 on designing an agent.
