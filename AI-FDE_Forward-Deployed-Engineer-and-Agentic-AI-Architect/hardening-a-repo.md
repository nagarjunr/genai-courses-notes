# Hardening a Repo with Automatic Checks

"Hardening" is the middle H of Harness, Hardening, Humans (see [The ADLC](adlc-and-the-project-brief.md)). It means building controls into the repository so that whatever a coding agent writes must pass quality checks before it is committed. You do not have to trust the agent to remember the rules, because the repo enforces them.

## What gets checked

| Layer | Python | TypeScript | What it catches |
| --- | --- | --- | --- |
| **Formatting** | automatic reformat | Prettier | Inconsistent style. The tool fixes it for you. |
| **Linting** | `ruff` | ESLint | Blunders and smells: using something undefined, security holes, poorly written code, too many arguments, too much complexity. For the front end, also accessibility rules. |
| **Type checking** | `pyright` | `tsc` in strict mode | Passing the wrong kind of object to a function. |
| **Unit tests** | yes, with an **80% coverage** minimum | yes | Broken behaviour, and untested code. |
| **End-to-end tests** | Playwright driving the whole product | | Whether the product works as a whole. |

These are wired in with **lefthook**, a utility that runs them every time you commit (a pre-commit hook). The end-to-end tests are left out of the commit step because they are slow. One command, `npm run check` in the course repo, runs everything including them.

```mermaid
flowchart LR
    A["Agent writes code"] --> B["git commit"]
    B --> C["lefthook runs<br/>format, lint, types, unit tests, coverage"]
    C -- "Pass" --> D["Commit saved"]
    C -- "Fail" --> E["Commit blocked<br/>agent must fix"]
    D --> F["Full check incl. Playwright<br/>when needed"]
```

## Notes from the lecture

- **Coverage is a weak measure.** A number such as 80% says code was run, not that the tests are good. It is a basic metric worth having. Judging test quality comes later, with independent LLM code reviews.
- **Agents do not complain about strict rules.** A human senior might argue that high cyclomatic complexity is sometimes justified, and that splitting a function is a chore. A coding agent just splits it. You can therefore use hard rules that would annoy a team.
- **Not foolproof.** The agent could commit with a flag that skips the hook. Reduce that with a rule in `PROCESS.md` or the coding standards ("you must not disable these checks"). That makes it very unlikely, but not impossible.
- **Make it bulletproof** with the agent's own **hooks** (in Claude Code) that block the bypass. The lecturer leaves this as an optional improvement and mentions a separate repo with much stronger controls.
- **Setup is routine.** Install the Python and Node packages, then run the check once. A deprecation warning from an install is normal. If the checks fail on a fresh start, ask the coding agent to fix the starting point.
- **Prove it works.** Make a harmless change, commit it, and watch the checks run.

## Common pitfalls

- **Telling the agent but not enforcing.** A rule in a markdown file can be forgotten. A hook cannot.
- **Trusting coverage.** High coverage can hide weak tests.
- **Leaving the bypass open.** A skip flag defeats the whole setup unless you forbid or block it.
- **Skipping the slow tests entirely.** Run the end-to-end tests before you merge, not just at commit.
- **Checks without a human.** They give guarantees about form, not about whether the product is right. Review still matters. See [Building your own harness](building-your-own-harness.md).

## Vocabulary

| Term | Meaning |
| --- | --- |
| Hardening | Building controls into the repo so output meets your standards. |
| Linter | A tool that finds likely mistakes and bad style in code. |
| Type checker | A tool that finds type mismatches without running the code. |
| Test coverage | The share of code run by tests. |
| Pre-commit hook | A script that runs on every commit and can block it. |
| lefthook | A utility that installs and runs git hooks. |
| Cyclomatic complexity | A measure of how many paths there are through a function. |
| End-to-end test | A test that drives the whole product as a user would. |

## Related

- [The ADLC and the project brief](adlc-and-the-project-brief.md)
- [Working with coding agents: be the boss](coding-agents-be-the-boss.md)
- [Building your own harness, and reviewing it](building-your-own-harness.md): why passing checks is not enough.
- [Best practices for an AI FDE or architect](best-practices.md), section 8.
