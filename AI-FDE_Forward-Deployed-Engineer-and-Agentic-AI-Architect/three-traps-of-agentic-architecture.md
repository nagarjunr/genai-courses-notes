# Three Traps in Designing Agentic Systems

Before deciding what an agentic architecture should look like, learn what it should not look like. There are three traps that teams keep falling into: starting from "an agent for X", copying how humans organise work, and mistaking plausible output for accurate output. The way out of all three is the same: start from a measurable business problem and run experiments, instead of drawing boxes and lines.

This note assumes you know what an agent is from [The agent loop](agent-loop.md).

## The three traps at a glance

| Trap | What it sounds like | What goes wrong | The way out |
| --- | --- | --- | --- |
| 1. The agent for X | "I need a strategy agent for my department." | A solution is mistaken for a problem. | Name a measurable business problem first. |
| 2. Human-like agents | An org chart of agents with roles and responsibilities. | The design copies human structure, not what performs well. | One simple agent, measured. Add agents only if the score improves. |
| 3. Plausible, not accurate | "The agent produced great insights." | The output is believable but does not move the real metric. | Evaluate against the business outcome. |

## Trap 1: the agent for X

A common call goes like this: "I need an agent for my team." The question to ask back is "what business problem does that solve?" The answer is often another solution: "a strategy agent". That is a solution statement, not a problem statement.

Technologists already know to start from the problem. In a field this hyped, even experienced people skip that step, often because of FOMO, a ring-fenced AI budget, or competitors announcing agents.

Be realistic about the pressure. It is fine to look for places where agents could help. The discipline is to start from a real business problem anyway.

**Example from the course.** Someone wanted a voice agent to tell them the company's revenue. The revenue was already in a Google Sheet that every department keeps current. The agent would have used a tool to find the sheet, read a cell and speak it. An icon on the phone's home screen that opens the sheet shows the figure faster and needs no agent. The real motive was to show off a voice agent, which is a solution-first way of thinking.

What to do instead:

1. Start with a business problem, ideally one you can measure.
2. Try to solve it **without agents, and maybe without LLMs at all**, at least to get a baseline of the traditional approach.
3. Use an agent only if it beats that baseline.

Agents are not always needed.

## Trap 2: human-like agents (anthropomorphizing)

This is when an architecture is drawn as boxes and lines modelled on how people work today. The red flag is a team drawing an org chart of agents with roles and responsibilities before running any experiment or deciding how to measure success.

It is easy to fall into because LLMs are trained to sound human. That they predict plausible text well does not mean a human-shaped role structure is the best way to reach your outcome.

The recommended alternative:

```mermaid
flowchart LR
    A["Classical approach<br/>(no AI) as baseline"] --> B["One agent<br/>measure performance"]
    B --> C{"Would another agent<br/>improve the measured score?"}
    C -- "Yes" --> D["Add it, measure again"]
    D --> C
    C -- "No" --> E["Stop: keep the simpler design"]
```

Add agents because they improve performance, not because people have roles and responsibilities.

### Wear two hats

An AI architect wears a **software architecture hat** and a **data scientist hat**. Many of us come from software engineering, where we are trained to start with a whiteboard and an architecture diagram. For an AI system, the better start is **experiments**. Put on the data scientist hat.

## Trap 3: plausible is not accurate

This is the most insidious trap and the hardest to explain. LLMs are trained to produce **plausible** output: believable, likely-sounding text. That does not make it **accurate**, meaning right for your goal. Without evaluations, all you can see is that it looks believable.

This is not the same as hallucination, where a model drifts into flat-out wrong content. Here the content may well be correct and still not help.

### The culture agent story

The lecturer's example is a composite of three similar cases.

1. A senior executive says she needs a "culture agent". That is trap 1.
2. She has already built one: opted-in meeting transcripts go to ChatGPT, which looks for actionable insights to improve culture.
3. The insights: too many meetings, meetings start and end late, and action items are not tracked.
4. All of it is plausible and probably accurate. It is also what almost everyone says about meetings. Nobody wants more of them.
5. Asked what lies behind the request, she explains that **attrition** is rising. That is a real, measurable business problem.
6. Attrition usually comes from relationships with the boss, pay and career mobility. Those topics are not discussed in transcribed team calls, so they are not in the input data. The agent cannot surface them, and fixing meetings is unlikely to move attrition.

```mermaid
flowchart TD
    A["Request: a culture agent"] --> B["Agent finds plausible themes<br/>too many meetings, late starts, lost actions"]
    B --> C["Acted on"]
    C --> D{"Did attrition fall?"}
    D -- "Not measured" --> E["Believable, but unknown value"]
    D -- "Measured: no change" --> F["Wrong data and wrong question"]
```

At every step the work seemed reasonable. The mistake is that believable content is not necessarily the content that changes the business objective, and LLMs are very good at believable content.

## The right way to start

```mermaid
flowchart LR
    A["Identify the business problem"] --> B["Decide how you will<br/>measure it"]
    B --> C["Build something simple"]
    C --> D["Measure the impact<br/>on the metric"]
    D --> E["Improve: add agents or change<br/>the architecture, only if the metric improves"]
    E --> D
```

1. Identify the business problem being solved.
2. Decide how you will measure that it is solved.
3. Run experiments: build something simple, measure the effect on the metric, and repeat.
4. Divide into agents or change the architecture only because it improves the measured outcome.

### Applying it to the UnderCover agent

The course's travel-insurance claims agent will write a plausible rationale because it was told to. A plausible rationale is not evidence of a correct decision, so it must be measured. In the course, the comparison is against synthetic data that stands for human decisions. In production there is more signal: how often customers challenge a result, and how often an appeal overturns it. Collect successes and failures. That is how you know whether you are solving the real business problem.

### Why Claude Code works so well

The lecturer's view is that the most successful agent today is Claude Code, judging by its revenue. The reason he gives is that its results are easy to measure: code runs or it does not, linters pass, tests pass, a problem is solved. That feedback lets it improve measurably. Agents that build presentations are comparatively weaker, with slop and wordiness, because it is much harder to measure whether a presentation met its objective. The lesson: **the easier the outcome is to measure, the better an agent can do**.

This ties to [Hardening a repo with automatic checks](hardening-a-repo.md), which gives a coding agent the same kind of measurable feedback.

## Common pitfalls

- **Treating a solution as the requirement.** "We need an agent for X" hides the real problem.
- **Drawing the architecture first.** A diagram of agent roles before any experiment is a guess.
- **Judging by how convincing the output reads.** Fluent reasoning, quoted sources and sensible-sounding advice do not show it is useful.
- **Measuring the wrong thing.** Make sure the metric is the business outcome (attrition), not a proxy (meeting length).
- **Missing data.** If the cause of the problem never appears in the input, no model can find it.
- **Skipping the baseline.** Without a non-agent baseline you cannot tell whether the agent was worth it.

## Vocabulary

| Term | Meaning |
| --- | --- |
| Solution statement | "We need an agent for X". It names a tool, not a problem. |
| Problem statement | A measurable business problem, such as rising attrition. |
| Anthropomorphizing | Designing agents to mirror human roles and org charts. |
| Plausible | Believable and likely-sounding. What LLMs are trained to produce. |
| Accurate | Right for the goal, shown by evaluation against a business metric. |
| Baseline | The result of a simple or non-AI approach, used to judge whether the agent is worth it. |
| Attrition | The rate at which people leave an organisation. |

## Related

- [When to split into multiple agents](when-to-use-sub-agents.md): the five reasons to add sub-agents.
- [Best practices for an AI FDE or architect](best-practices.md): the checklist, including rules from this note.
- [The agent loop](agent-loop.md): what an agent is.
- [Decision models (Jev)](jev-decision-models.md): a narrower, cheaper option for a decision problem.
- [Harness engineering](harness-engineering.md): measuring and improving an agent.
