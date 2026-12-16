# The ADLC and the Project Brief

"ADLC" is a new buzzword with two different meanings, and people mix them up. This note separates them, gives the "three Hs" framing for building software with coding agents, and describes the set of short documents that brief an agent on a project.

## Two meanings of ADLC

| | Meaning 1 | Meaning 2 |
| --- | --- | --- |
| Stands for | Agentic Development Lifecycle | Agentic or AI-driven Development Lifecycle |
| About | The process of **building AI agents**: assessing risks and controls, evaluating, adoption, observability, maintenance, retirement | **Using coding agents** such as Claude Code to build software |
| Compare with | The SDLC (Software Development Lifecycle), applied to agents | The SDLC, but done with coding agents |
| Examples | Emerging standards, for example from LangChain and Microsoft | AWS's AI-driven development lifecycle (on its second version), GitHub's Spec Kit |
| Frequency | Less common use of the term | More common use of the term |
| In this course | Most of the course after the first week's coding-agent day | The coding-agent day |

Meaning 1 is covered in [The Agent Development Lifecycle](agent-development-lifecycle.md).

There is plenty of debate about the right ADLC, and a lot of ambiguity about how to build software in this new world. When you read the term, work out which meaning is intended.

## The three Ps and the three Hs

Coding agents are changing software development in three dimensions: the **platform**, the **process** and the **people** (the three Ps). Each maps to a concept beginning with H:

```mermaid
flowchart LR
    P1["Platform"] --> H1["Harness<br/>the agent and what it runs in"]
    P2["Process"] --> H2["Hardening<br/>controls that give you guarantees"]
    P3["People"] --> H3["Humans<br/>who is accountable"]
```

| H | What it covers | How settled is it? |
| --- | --- | --- |
| **Harness** | The repo state, skills and integrations, sub-agents and agent teams that divide the work. | Relatively mature. Most big decisions are settled. |
| **Hardening** | The controls built into the repo that give confidence in what the agent produces: automatic checks. See [Hardening a repo](hardening-a-repo.md). | Partly settled. Best practices are emerging. |
| **Humans** | One person whose name is on the pull request, who takes accountability, gives a meaningful review and owns an end-to-end process they can put their name behind. | Still hotly debated. Should humans read every line? The lecturer thinks not, but they should assess risk and look at some lines closely. |

## The project brief

The course repo (the "UnderCover" insurance product) holds a set of **short markdown files** that tell the agent what to build and how. You would write these yourself on a new project. They are the starting point for **spec-driven development**: driving the agent from a specification document. The lecturer prefers what he calls spec-driven *intent*: describe the intent, then supplement with more documents and work iteratively.

| File | Purpose | Source |
| --- | --- | --- |
| `AGENTS.md` | Always-loaded entry point: what the project is, which files to read first, the folder layout. | You |
| `SPEC.md` | The business requirements, in pure business terms. How the work happens today, what the pilot should do, the records involved, and what is **out of scope**. | The business sponsor (in the course, the head of claims operations) |
| `BRAND.md` | Fonts, colours and look. | Marketing |
| `TECH_STACK.md` | High-level technology choices, so the build is similar for everyone. | Short, set by you |
| `PROCESS.md` | The steps the agent must follow to deliver, including running the checks, and rules such as "never disable the checks" and "keep `STATUS.md` up to date". | You |
| `STATUS.md` | A running record of what exists now. | The agent keeps it updated |
| `CODE_STANDARDS.md` | Short rules: keep it simple, comments only when necessary, be concise, no emojis, avoid overly defensive code, always `uv run`, TypeScript in strict mode. | You, or your team's standards |

Points to take from it:

- **Write the spec for a non-technical reader.** The idea is that a non-technical person could drive the process. The spec says what, not how. The tech stack file gives only high-level direction so results are comparable.
- **State what is out of scope.** The pilot excluded a claims manual, sign-in, real payments and customer messages.
- **A starting skeleton is optional.** The course provides one of folders and "hello world" code so everyone starts from the same place. A coding agent could build it. The skeleton contains no solution.
- **Make it yours.** The lecturer's advice is to change at least the brand file, and ideally the spec or the standards, rather than build exactly what he builds.
- **Use your team's real standards** if you have them. Put them in the standards file.

```mermaid
flowchart TD
    A["Brief: SPEC, BRAND, TECH_STACK"] --> D["Coding agent"]
    B["How to work: PROCESS, CODE_STANDARDS"] --> D
    C["AGENTS.md: start here"] --> D
    D --> E["Code and tests"]
    D --> F["STATUS.md kept up to date"]
    E --> G["Automatic checks on commit"]
```

## Common pitfalls

- **Mixing up the two ADLCs.** Ask which one is meant.
- **A technical spec.** Written as a solution, it constrains the agent and hides the business need.
- **Leaving scope implicit.** List what is out of scope.
- **A stale `STATUS.md`.** The agent should update it as part of the process.
- **Copying someone else's brief unchanged.** Make a change to understand the files.

## Vocabulary

| Term | Meaning |
| --- | --- |
| ADLC | Agentic Development Lifecycle: the process for building agents, or for building software with agents. |
| SDLC | Software Development Lifecycle, the traditional process. |
| Spec-driven development | Directing a coding agent with a specification document. |
| The three Hs | Harness, Hardening, Humans. |
| Skeleton | A minimal starting set of folders and placeholder code. |

## Related

- [Working with coding agents: be the boss](coding-agents-be-the-boss.md)
- [Hardening a repo with automatic checks](hardening-a-repo.md)
- [Harness engineering](harness-engineering.md): the harness for agents you build.
- [Building your own harness, and reviewing it](building-your-own-harness.md): an intent-driven build using these files.
- [What is an FDE?](fde-role-and-roadmap.md)
