# Building Your Own Harness, and Reviewing It

The ready-made harnesses in [Ready-made harnesses](claude-agent-sdk-and-deep-agents.md) give you a task list, sub-agents and file tools for free. In the course's product, the UnderCover claims app, the same features were instead **built by hand on LangChain `create_agent`**, with Claude Code writing the code. This note covers what was built, how the build was run, and the main lesson: code that works and passes its tests still needs a human review, and a bad review result should change the process, not just the code.

## What the harness adds

The slide "Upgrading the product" lists four features. They match the five ideas for the UnderCover agent in [Harness engineering](harness-engineering.md#example-harness-engineering-the-undercover-agent).

| Feature | How it works |
| --- | --- |
| **To-do list** | Stored in the backend and shown on the dashboard while the agent works. |
| **A helper agent per claim** | A `work_claim` tool starts a fresh agent on one claim and gets back one line. |
| **Look-up tools** | Tools that list the sections of a document (policy wording, claims manual) and read one of them. |
| **Automatic correction** | A failed claim goes back into the queue and is tried again. |

The result was one run that works the whole queue on a cheap model (DeepSeek V4.1 Flash, chosen because it won the earlier model tests), with a limit option to run only a few claims. The dashboard showed the to-do list ticking off as the sub-agents worked.

```mermaid
flowchart TD
    Q["Queue of claims in the backend"] --> M["Queue agent<br/>keeps the to-do list"]
    M --> W["work_claim tool<br/>fresh agent per claim<br/>returns one line"]
    W --> T["Look-up tools<br/>list sections, read one"]
    W --> R{"Decision made?"}
    R -- "Yes" --> D["Decided or referred for sign-off"]
    R -- "Failed" --> Q
    M --> S["Summary for the human handlers"]
```

## How the build was run

The course repeats the approach from earlier in the week:

1. **Write a spec of intent, not a solution.** A `HARNESS.md` written as if by the head of claims operations and the IT team: why we are doing this, what we want (one run for the whole queue, a visible to-do list, a fresh sub-agent per claim, manual look-ups, automatic recovery), which model to use. It does not say how to code it. This is **intent-driven development**.
2. **Ask for a plan, then review it.** Claude Code produced a plan with six phases, the new API changes, the tools and a command to run. This took about 12 minutes. The lecturer says to read it, and to ask another LLM to check it if you like, before building.
3. **Implement the plan in phases.** About 44 minutes. The agent also ran the product on five claims to test itself.
4. **Read what the agent reports.** It raised a real business question: the back end refuses to approve a claim for zero dollars, so what should happen? That is a decision for the business, and it is good that it surfaced it.
5. **Try it, then review the code.**

## Tests pass, but review the code

The product looked excellent and worked on a first run, and the tests passed. The lecturer calls it a mistake to stop there: even with a strong model, **a human is accountable** and has to read the code. Reading it showed problems:

| Problem found | Why it matters |
| --- | --- |
| Hard-coded backend URL strings and a helper that builds an API request, repeated in several places | Several ways to do the same thing, so one change means many edits. |
| One module importing from another, which in turn relied on the first one's setup | A tangled dependency between modules, hard to follow ("spaghetti"). |
| Harness code mixed with claims (domain) code, and the work spread across modules badly | The two concerns cannot change independently. |
| A `run_queue` function of nearly 50 lines that also built the agent inside it | Hard to read and to test. |
| Long, step-by-step scripts in the agent's prompts | Not the point of an agent. If you tell it exactly what to do, you could write plain code. Give it a goal and tools instead. |

The likely cause, in the lecturer's reading and the agent's own: the code started as a **pilot** where quality mattered less, was copied forward, and the plan had the problems built in. The standards had never been raised for a production build, and the review process did not catch it.

## Fix the process, not only the code

The lecturer wrote a short `HUMAN_REVIEW_HARNESS.md` listing the issues and gave Claude Code these instructions:

1. Confirm that the issues exist.
2. Fix them.
3. Look for similar problems elsewhere in the repo.
4. Retest.
5. **Update `PROCESS.md`, the code standards and the status file so it never repeats**, and say how.

Step 5 is the harness-engineering move: turn a mistake into a change to the scaffolding. It is **self-improvement**, though not recursive self-improvement (see [Harness engineering](harness-engineering.md#self-improvement-and-recursive-self-improvement)).

```mermaid
flowchart LR
    A["Human review<br/>finds issues"] --> B["Agent confirms and fixes"]
    B --> C["Search for the same<br/>problem elsewhere"]
    C --> D["Retest"]
    D --> E["Update PROCESS.md,<br/>code standards and status"]
    E --> F["Next build starts<br/>from better rules"]
```

What came out of it:

- **A cleaner structure:** separate `api`, `harness` and `tools` modules, an agent defined in its own function, a short queue function, and a single place for the backend address.
- **Code standards** with a structure section, including "one way to do each thing", and a section on agent design.
- **A review step in the process:** a fresh sub-agent that did not write the code compares the change with the standards and checks that each service has one way of being called. This is a code-fit-to-merge review, not only a check that it works.
- **A bonus:** the broader look also found a bug the lecturer already knew about.
- **Unchanged behaviour:** a re-run gave the same working result, and the code was now clean. The UI also worked in light mode and on mobile.

The lecturer also used `/context` and `/compact` before the fix, because 37% of the context was used. That is the same habit as in [Token pricing and unit economics](token-pricing-and-unit-economics.md).

## Common pitfalls

- **Stopping at "it works".** A product can pass tests and still be hard to maintain.
- **Carrying pilot code into production** without raising the standards.
- **Letting the model grade its own plan and code only.** A human reviews, and a fresh sub-agent adds a second pair of eyes.
- **Scripting the agent.** Long step-by-step instructions turn an agent into a badly written program.
- **Fixing the symptom.** Repair the code, then change the process so the same issue cannot return.
- **Waiting for a business decision.** Surfaced questions, like zero-dollar approvals, need an answer from the business.

## Vocabulary

| Term | Meaning |
| --- | --- |
| Intent-driven development | Writing a spec of what and why, and letting the coding agent plan the how. |
| `HARNESS.md` | The spec for this change, written as a requirements document. |
| `work_claim` | The tool that starts a fresh agent on a single claim. |
| Pilot | An early version where speed matters more than code quality. |
| Code standards | A written rule set the agent and reviewers check code against. |
| Self-improvement | The agent updating its own process after a review. |

## Related

- [Harness engineering](harness-engineering.md): the seven parts of a harness, and self-improvement.
- [Ready-made harnesses: Claude Agent SDK and Deep Agents](claude-agent-sdk-and-deep-agents.md): the same job on a harness you do not build.
- [Building an agent with LangChain create_agent](langchain-create-agent.md): the base this harness is built on.
- [Best practices for an AI FDE or architect](best-practices.md): see section 8, building with a coding agent.
