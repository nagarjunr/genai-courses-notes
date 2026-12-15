# When to Split into Multiple Agents

Start with one agent. Add more only when it gives a measurably better outcome. This note lists the five reasons that count, why fixed workflows belong in code, and which architecture decisions matter early and which do not. It continues [Three traps in designing agentic systems](three-traps-of-agentic-architecture.md).

## The rule

The reason to split is never "humans divide the work this way". It is an outcome you can measure: faster, cheaper, more secure or more accurate. If you run the experiments and end up with an architecture that looks like your team's org chart, that is fine. The point is that you now know it is better, rather than assuming it.

## Five reasons to use sub-agents

```mermaid
flowchart TD
    A["One agent works"] --> Q{"Would a separate agent<br/>measurably improve the result?"}
    Q --> R1["1. Focus and context isolation"]
    Q --> R2["2. Independent evaluator"]
    Q --> R3["3. Cost: right model for the task"]
    Q --> R4["4. Parallel work"]
    Q --> R5["5. Separate permissions"]
```

| # | Reason | Why it helps |
| --- | --- | --- |
| 1 | **Focus and context isolation** | A sub-agent with a narrow task can have its own prompt, examples of good and bad outcomes, and tools. If it reads big documents and returns a summary, the main agent's context stays clean. It is efficient for its own context and for the main agent's. This is the main reason to build a sub-agent. |
| 2 | **An independent evaluator** | An agent whose only job is to judge the main agent's work is often called **LLM as a judge**. See below. |
| 3 | **Cost efficiency** | Some steps need a very capable model. Others, such as summarising a web page, do not. Use different models, or different reasoning effort, for different agents. |
| 4 | **Parallel work** | A task that fans out, such as searching the web across many topics, can run as one sub-agent per topic at the same time. |
| 5 | **Ring-fenced permissions** | Different activities can need different permissions. Separate sub-agents let each have only the access it needs. |

All five are about better outcomes, whether faster, cheaper, more secure or more accurate.

### LLM as a judge

An evaluator agent works well because:

- Its prompt is framed entirely around assessing the other agent's performance.
- It can be given **only the outcome**, not the reasoning that produced it, so it is not swayed by how the answer was reached.
- It can use a **rubric**: a framework to score against, covering dimensions such as tone, accuracy and whether the citations match the claims.
- It can be a **different LLM** from the main agent. The lecturer's example was a main agent on one lab's model and a judge from another lab's, to get diversity of training and an independent second check. The model names he used were illustrative, not a recommendation.

Evaluations are covered in [Evaluating agents](evaluating-agents.md).

## Agents are not always the answer

If your instructions say "do A, then B, then C", that is business logic, and it belongs in code, not in a prompt. When you see a prompt that tells an agent to do things in a fixed order, treat it as a warning sign.

| Use an agent or LLM call when | Use code when |
| --- | --- |
| The decision needs nuanced judgment or understanding of natural language that Python cannot do easily. | The steps are fixed and the logic is plain. |
| Example: judging whether a claim looks suspicious. | Example: the payout after a claim, based on a deductible. That is straight arithmetic. |

Two ways to give an agent that logic:

1. Run the code **before** calling the LLM.
2. Put it in a **tool** and give the LLM the tool.

### Orchestrate by code or by LLM

If the flow is always A, then B, then C, write code that makes the three LLM calls in that order. Having agents whose descriptions say "first do this, then call that other agent" is autonomy for its own sake. Orchestrate by code when the workflow is fixed. Use autonomy when it gives better outcomes.

```mermaid
flowchart LR
    subgraph Code["Orchestrated by code: fixed order"]
        direction LR
        A1["LLM call A"] --> B1["LLM call B"] --> C1["LLM call C"]
    end
    subgraph Agent["Orchestrated by an LLM: it chooses what comes next"]
        direction LR
        M["Main agent"] <--> S1["Sub-agent"]
        M <--> S2["Tool"]
    end
```

## What to prioritise

The lecturer's order for starting an agentic project:

```mermaid
flowchart TD
    A["1. Understand the problem"] --> B["2. Get the data you need,<br/>at the quality you need"]
    B --> C["3. Evaluations and observability"]
    C --> D["4. Run experiments and shape the<br/>architecture towards the outcome"]
    D --> E["Later: agent roles, patterns, agent-to-agent protocols"]
```

Put the data science concerns first. Agent architecture comes lower in the list.

### What not to over-invest in early

- Roles and responsibilities of your agents.
- Which design pattern to use.
- How agents talk to each other, such as with the A2A protocol. Agents can communicate through tools, through MCP servers, or by writing markdown files to each other. You do not need something fancy. These choices rarely make or break a project.

### Which boxes and lines to draw

Do draw the system design: the **integrations**, the **context layer**, the **gateways** and the **governance** around the build. It is a bigger-picture kind of harness engineering. The course covers these in Week 3. Even then, stay grounded in the business problem. Do not build an enterprise context layer before you know which problems your agents solve, because the problem may need only a simple LLM call.

## Common pitfalls

- **Splitting for its own sake.** Each extra agent adds cost, latency and places to fail. Add one only when you can show it improves a metric.
- **Prompts that script a fixed recipe.** That is code written in English. Move it into code or a tool.
- **Putting arithmetic in a prompt.** Payout maths, dates and totals belong in code that the model calls.
- **A judge that sees the reasoning.** It may be persuaded by the argument rather than checking the result.
- **A judge from the same model family.** The lecturer suggests a different model for diversity of training. That it may share blind spots is my reading of why. **(my addition)**
- **Choosing the communication protocol first.** Start with simple hand-offs, such as tools or files.

## Vocabulary

| Term | Meaning |
| --- | --- |
| Sub-agent | An agent given one focused task by a main agent, with its own prompt, context and tools. |
| Context isolation | Keeping a sub-agent's detail out of the main agent's context, so only the result returns. |
| LLM as a judge | An agent that evaluates another agent's output against a rubric. |
| Rubric | The set of dimensions an evaluator scores against, such as tone and accuracy. |
| Orchestrate by code | A fixed sequence of LLM calls written as ordinary code. |
| A2A | An agent-to-agent communication protocol. Often not needed. |
| System design | The integrations, context layer, gateways and governance around agents. |

## Related

- [Three traps in designing agentic systems](three-traps-of-agentic-architecture.md): start from a measurable problem.
- [Ready-made harnesses](claude-agent-sdk-and-deep-agents.md): sub-agents with fresh contexts, and whether it should be an agent at all.
- [Harness engineering](harness-engineering.md): sub-agents and teams as one of the seven parts.
- [Best practices for an AI FDE or architect](best-practices.md): the checklist.
