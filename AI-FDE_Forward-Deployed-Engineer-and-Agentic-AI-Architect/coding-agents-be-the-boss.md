# Working with Coding Agents: Be the Boss

A coding agent such as Claude Code, Codex or OpenCode is a tool for getting more done. It does not take over responsibility. This note covers the mindset the course teaches, how to brief an agent with `AGENTS.md`, how to choose a permission mode, and the working habits that keep quality and cost under control.

## The mantra: you are the boss

You own everything that ships. You are accountable for its quality, and "that was Claude, not me" is never acceptable. Do not push slop.

Being the boss does **not** mean reading every line. The lecturer's comparison is a good non-technical manager: they ask hard questions, ask for examples, ask what decisions you made and when you would have decided differently, look at a few samples, and perhaps ask a trusted person for a second review. They can stand behind your work without reading all of it.

```mermaid
flowchart TD
    A["Write the brief<br/>spec, requirements, style, success criteria"] --> B["Start simple<br/>work in phases with measurable success criteria"]
    B --> C["Agent delivers"]
    C --> D["Dig in<br/>ask hard questions, demand evidence,<br/>review the lines that matter"]
    D --> E{"Satisfied?"}
    E -- "No" --> B
    E -- "Yes" --> F["Ship, with your name on it"]
```

- **The new skill** is not being a reviewer of enormous amounts of code. It is knowing how to ask the difficult questions, demand the evidence that matters and check the sensitive lines.
- **Avoid laziness.** After the agent delivers well several times, it is tempting to trust it. Resist that. Product built, tests pass, "works okay" is not enough.
- **Even when you do not know the technology** (say you are not a front-end person), the same approach holds: ask for evidence and examples.

## AGENTS.md: the standing brief

Agents read a markdown file at the start of every session and again every time the context is compacted. Markdown suits models because they were trained on a great deal of it. A single `#` is a heading and `##` a subheading, with `-` for bullets. The hierarchy does not matter much, since the model reads it as formatted natural language.

- **Name.** `AGENTS.md` has become the common choice. Claude Code reads `CLAUDE.md` first and falls back to `AGENTS.md` if it is missing. Codex and OpenCode read `AGENTS.md`. Some tools once wanted their own name (Antigravity used `GEMINI.md`). If unsure, ask your agent what it looks for.

Tips for writing it:

| Tip | Why |
| --- | --- |
| Be clear and concise, and spend time getting it right. | It is read every time. |
| Say what to do more than what not to do. | Too many "do nots" can confuse the model. A few are fine. |
| Use "IMPORTANT" in capitals for the key rules. | A bit crude, but it tends to help. |
| Keep it short and point to detail elsewhere. | Every line costs tokens on every request. See [Token pricing](token-pricing-and-unit-economics.md). |
| **Experiment.** | Nobody is certain what works best. Different agents, models and tasks respond differently, so try it, watch, change it and retry. |

### Progressive disclosure

Rather than put your coding standards in `AGENTS.md`, write "for coding standards, see `docs/CODE_STANDARDS.md`". That file can in turn point to a front-end file and a back-end file. A hierarchy of documents lets the agent load only the detail the current task needs, using its file tools, so the context stays small.

```mermaid
flowchart TD
    A["AGENTS.md<br/>short, always loaded"] --> B["docs/CODE_STANDARDS.md<br/>essentials"]
    A --> C["docs/SPEC.md"]
    B --> D["Front-end standards"]
    B --> E["Back-end standards"]
```

## Permission modes

The mode decides how much the agent must ask before it acts. In Claude Code you switch modes with Shift+Tab.

| Mode | Behaviour | Status per the lecturer |
| --- | --- | --- |
| **Manual** | Asks before every file edit, command or network access. | The old default. Rarely used now. |
| **Accept edits** | Changes files without asking, but still asks for other commands. | Middle ground. |
| **Plan** | Produces a plan for your approval before doing anything. | Once recommended. Now little used: a strong model will write only a plan if you tell it to. |
| **Auto** | The harness judges each action with a classifier. It approves safe ones and escalates risky ones to you. | **The default and what everyone uses.** Codex also defaults to auto. |
| **Bypass permissions ("YOLO")** | Approves everything. You must start Claude with `--dangerously-skip-permissions`. | Almost unused. Seen mainly inside sandboxes where the agent can do anything safely. |

**Why auto can be safer than manual:** in manual mode you answer prompts constantly, get **decision fatigue** and click yes without reading, so a dangerous action slips through. In auto mode you are asked rarely, so each question deserves real attention.

You can also write explicit **allow and deny rules** in the `settings.json` inside the `.claude` directory. You can ask Claude Code to write them and then check them.

## Habits for getting the best from a coding agent

The lecturer stresses that people differ here, so experiment.

- **Clear the context regularly** with `/compact` (summarize) or `/clear` (start from scratch). It costs less because there are fewer input tokens, and the agent also performs a bit better.
- **Ask for a plan first**, in plain words: "write me a plan, I want to check it before you write code". No special mode needed.
- **Make the plan phased, with success criteria** for each phase.
- **Commit to git often.** It gives you checkpoints to return to. Claude Code has `/rewind`, but the lecturer prefers git. Ask the agent how to roll back.
- **Ask for a few approaches with pros and cons.** If it recommends one, ask under what circumstances it would recommend another, so you understand the trade-offs.
- **The repo is the memory.** Keep a catalog of markdown files recording what has happened and what is next, organized with progressive disclosure so only what matters is read. Ask the agent to organize it and to keep it updated. Because it is committed, your teammates share the same instructions and knowledge.

## Common pitfalls

- **Getting lazy** because the agent keeps delivering. Always ask for evidence.
- **Reading everything, or nothing.** Review the sensitive lines and verify the outcomes that matter.
- **A long `AGENTS.md`.** It is paid for on every request.
- **A pile of "never do X".** Prefer positive instructions.
- **Approving prompts without reading them** in manual mode.
- **Bypass mode outside a sandbox.**

## Vocabulary

| Term | Meaning |
| --- | --- |
| Coding agent | An agent that writes and changes code, such as Claude Code, Codex or OpenCode. |
| `AGENTS.md` | A markdown file of standing instructions read at the start of each session. |
| Progressive disclosure | Splitting instructions into linked documents so the agent loads only what it needs. |
| Permission mode | A setting for how much the agent must ask before acting. |
| Classifier | In auto mode, the check that judges whether an action is safe to approve. |
| Decision fatigue | Approving prompts without reading because there are too many. |
| `/compact`, `/clear` | Commands that summarize or reset the session context. |

## Related

- [Skills, MCP and connecting tools to a coding agent](mcp-and-skills.md)
- [The ADLC and the project brief](adlc-and-the-project-brief.md)
- [Hardening a repo with automatic checks](hardening-a-repo.md)
- [Token pricing and unit economics](token-pricing-and-unit-economics.md): why short context and `/compact` save money.
- [Best practices for an AI FDE or architect](best-practices.md), section 8.
