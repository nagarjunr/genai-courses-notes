# MCP and Skills: Giving a Coding Agent More Abilities

Two ways to extend what an agent can do without writing the tool plumbing yourself: **MCP** (use someone else's tools) and **skills** (a simple markdown file describing something it can do). This note explains both and shows how to connect an MCP server to Claude Code.

## MCP

MCP is the Model Context Protocol. The textbook definition is "a standard way to connect an AI application to an external system". In practice: **it lets you plug in a tool that someone else wrote.**

Until now you wrote your own tool, a function plus a plain-English description (see [Tool calling](tool-calling.md)). With someone else's tool you would have to bring in their code and write the descriptions yourself. With MCP, the **MCP server** packages the tool *and* the language that describes it, so you connect, and the model can use it straight away. Anthropic described it as "the USB-C port for AI applications". It works the other way round too: you can share a tool you wrote by publishing it as an MCP server.

```mermaid
flowchart LR
    A["Coding agent<br/>or AI application"] -- "MCP" --> S1["MCP server: browser<br/>(Playwright)"]
    A -- "MCP" --> S2["MCP server: Jira"]
    A -- "MCP" --> S3["Your own MCP server"]
```

**Why it won:** not because it is especially clever, but because it was **widely adopted**. It is ubiquitous across coding agents (Claude Code, Codex, OpenCode) and applications such as chat assistants that need integrations. It is the standard way to bolt on someone else's tools.

### Connecting an MCP server to Claude Code

| Task | How |
| --- | --- |
| Add one | `claude mcp add <name> ...` followed by the server's configuration. Or use `/mcp` inside Claude Code and follow the menus. |
| Scope | Adding a scope option (the lecture used `-s`) makes the server specific to the current project and shared with the people working on it. Without it, it is yours across all projects. Check `claude mcp add --help` for the exact option values (my addition). |
| List | `claude mcp list`, or `/mcp` to see, add or remove. |
| Log in | Some servers, such as one for Jira, need a login. Use `/mcp` inside Claude Code and follow the steps. |

Codex and OpenCode have equivalent commands.

### Example: Playwright

Playwright is an MCP server from Microsoft built on a browser-automation library. It can run a Chrome browser, fill fields, click and take screenshots. Giving it to Claude Code lets the agent **drive a browser and test the product it builds**, so it can check its own work. Running `claude mcp list` should show it as connected.

## Skills

A **skill** is a simpler, cleaner idea aimed at coding agents: a markdown file that describes something the agent can do. It has a **header**, and the agent reads only the header. It reads the rest of the file **only if it decides it needs it** for the task. That is [progressive disclosure](coding-agents-be-the-boss.md#progressive-disclosure) built into the format.

For many common jobs, such as learning how to make a PowerPoint or a spreadsheet, a skill is an easier route than MCP. They are complementary: MCP connects to external systems and tools, skills teach the agent a procedure.

| | MCP | Skills |
| --- | --- | --- |
| What it is | A standard protocol and server that exposes tools | A markdown file with a header |
| Good for | Connecting to someone else's tools or services | Teaching a repeatable task |
| Loaded | The tool descriptions are given to the model | Only the header, until the agent needs more |

## Common pitfalls

- **Treating MCP as clever technology.** Its value is that everyone supports it.
- **Forgetting the scope.** A server added at user scope is not shared with teammates.
- **Connecting servers you do not trust.** A tool server can read data and act. (my addition: treat tool output as untrusted, see [Best practices](best-practices.md))
- **Skills as a replacement for MCP.** They solve different problems.

## Vocabulary

| Term | Meaning |
| --- | --- |
| MCP | Model Context Protocol, a standard way to connect an AI application to external tools and data. |
| MCP server | A package that exposes tools together with the language that describes them. |
| Playwright | A browser-automation library, available to agents as an MCP server. |
| Skill | A markdown file describing a task, read in stages by a coding agent. |

## Related

- [MCP architecture: host, client, server and transports](mcp-architecture.md): MCP in your own agent, and the two transports.
- [Tool calling](tool-calling.md): writing your own tool.
- [Working with coding agents](coding-agents-be-the-boss.md)
- [Harness engineering](harness-engineering.md)
