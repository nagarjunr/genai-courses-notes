# MCP Architecture: Host, Client, Server and Transports

The earlier note [MCP and skills](mcp-and-skills.md) used MCP as a feature of a coding agent (Claude Code). This note covers the other use: **equipping your own agent with tools through MCP** in your own application. It explains the three terms that cause the most confusion (host, client, server), the two transports (stdio and Streamable HTTP), what the MCP layer is really for, how to use a server from its parameters, the common uses, the benefits and downsides, and when not to use MCP.

## MCP in four points

The **Model Context Protocol** is an open standard for connecting AI applications to tools and data.

- **A standard way to use someone else's tool.** Anthropic called it the USB-C port for AI applications: plug and play.
- **A standard way to share your tool.** It is like publishing an API, but you do not need separate API documentation. The descriptions travel inside the MCP server, and you only say where the server is.
- **Tools, resources and prompts.** A server can offer three things: **tools** (functions the model can call), **resources** (background information it can read) and **prompts** (prompt templates). Tools are by far the most used. The other two exist but are rare. (The lecturer expects emails from people who use them, but says he does not know anyone who does.)
- **An open standard.** Launched by Anthropic in 2024 and given to the Linux Foundation in 2025. Its power is in its adoption, not a technical breakthrough: the more people use it, the more valuable it becomes (a network effect), so it is now the go-to standard for sharing tools.

The course slide, as a picture:

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 380, "nodeSpacing": 25, "rankSpacing": 30}}}%%
flowchart TB
    T["Reprise: Model Context Protocol<br/>an open standard for connecting AI applications to tools and data"]
    P1["A standard way to use someone else's tool<br/>the USB-C port for AI applications"]
    P2["A standard way to share your tool with someone else<br/>like making an API, but without needing an API"]
    P3["Tools, resources and prompts<br/>what a server can offer, and tools are by far the most used"]
    P4["An open standard<br/>launched by Anthropic in 2024 and given to the Linux Foundation in 2025"]
    T --> P1
    T --> P2
    P1 ~~~ P3
    P2 ~~~ P4
    class T blue
    class P1 green
    class P2 yellow
    class P3 salmon
    class P4 blue
    classDef blue fill:#dbeafe,stroke:#3b82f6,color:#1e3a5f
    classDef green fill:#dcfce7,stroke:#22c55e,color:#14532d
    classDef yellow fill:#fef3c7,stroke:#f59e0b,color:#78350f
    classDef salmon fill:#fee2e2,stroke:#ef4444,color:#7f1d1d
    classDef grey fill:#f1f5f9,stroke:#64748b,color:#1e293b
    linkStyle default stroke:#64748b,stroke-width:1.5px
```

The power of MCP is in its adoption.

## Host, client and server

The terms are easy to mix up, because in everyday speech "host" means a computer. In MCP it does not.

| Term | Meaning | Examples |
| --- | --- | --- |
| **Host** | The **AI application** that gets tools plugged into it. Not a computer. | Claude Code, an agent you build with LangChain, ChatGPT (via its connections section), the Claude Desktop app |
| **MCP server** | One set of tools, usually written by one person or company, offered together. | The Playwright MCP server (about 15 tools) |
| **MCP client** | Code **inside the host** that connects to one server. The host runs **one client per server**. | Part of LangChain, Claude Code or ChatGPT |

Why a client is needed: you cannot simply import a server's tools into your host. They may be written in another language, started in a way you do not know, or run somewhere else. The client handles launching or reaching the server and speaking the protocol.

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 380, "nodeSpacing": 25, "rankSpacing": 30}}}%%
flowchart LR
    subgraph PC["Your computer"]
        subgraph H["Host: Claude Code or your own agent"]
            direction LR
            C1["MCP client"]
            C2["MCP client"]
            C3["MCP client"]
        end
        S1["MCP server"]
        S2["MCP server"]
    end
    subgraph R1["Remote server"]
        S3["MCP server"]
    end
    subgraph R2["Remote server"]
        API["API"]
    end
    C1 <-->|stdio| S1
    C2 <-->|stdio| S2
    C3 <-->|Streamable HTTP| S3
    S2 <--> API
    class C1,C2,C3 blue
    class S1,S2,S3 yellow
    class API grey
    style H stroke:#22c55e,stroke-width:3px
    classDef blue fill:#dbeafe,stroke:#3b82f6,color:#1e3a5f
    classDef green fill:#dcfce7,stroke:#22c55e,color:#14532d
    classDef yellow fill:#fef3c7,stroke:#f59e0b,color:#78350f
    classDef salmon fill:#fee2e2,stroke:#ef4444,color:#7f1d1d
    classDef grey fill:#f1f5f9,stroke:#64748b,color:#1e293b
    linkStyle default stroke:#64748b,stroke-width:1.5px
```

In the slide's words, the two operations are: (1) list your tools and their natural-language descriptions, (2) call a tool. A server answers only these two kinds of request:

1. **List your tools** and their natural-language descriptions.
2. **Call a tool.**

## Two transports

The **transport** is how the client talks to the server.

| | stdio (local) | Streamable HTTP (remote) |
| --- | --- | --- |
| How | The client **launches the server as a separate process** on your computer and talks to it over standard input and output, as if typing in a terminal. | The client makes an HTTP connection to a server running somewhere else. |
| Where it runs | Your machine. Usually Python (often started with `uv`, so it has its own isolated environment) or JavaScript. | A remote machine. |
| Typical use | The most common when you build your own agents, and very common for Claude Code. Playwright was used this way, which is why a Chrome window appeared on your screen. | Required when connecting ChatGPT. Many hosted services use it. |
| Cost | Free to you, since you just download open-source code and run it. | Someone else's compute, which they may charge for. |

An older remote transport, **SSE**, has largely been replaced by Streamable HTTP, but you still see it sometimes.

### "Local" does not mean "yours"

People are confused that a **local** MCP server is still **somebody else's code**. It is code you reuse, it merely runs on your machine, in its own ring-fenced process. It is also not necessarily heavy. Most local servers are a **lightweight process that makes web API calls to the cloud**. Playwright is the heavy exception, since it drives a real browser.

## What the MCP layer is for

If most servers are a small local process that calls a cloud API, why not have the host call the API directly? Because of the descriptions.

The MCP server provides **natural-language descriptions of the tools**, in the JSON form of name, parameters and when and why to use it, so that an LLM understands what each tool does and how to call it by generating tokens that match its signature. It translates a web API into something an LLM can use. The client lists the tools, hands the descriptions to the LLM, and when the LLM decides to call one, the client makes the call.

```mermaid
sequenceDiagram
    participant L as LLM
    participant C as MCP client (in host)
    participant S as MCP server
    participant A as Cloud API
    C->>S: list tools
    S-->>C: names and natural-language descriptions
    C->>L: tool descriptions
    L-->>C: call tool X with these arguments
    C->>S: call tool X
    S->>A: API request
    A-->>S: result
    S-->>C: result
    C->>L: tool result
```

If the gory detail is more than you need, the takeaway is simple: **MCP is a fabulous way to use tools written by somebody else.**

## Using any MCP server: just its parameters

To use anyone's MCP server you only need its **parameters**. These are not LLM parameters (weights). They are a few words of text saying how to find, install and run the server. You paste them into any MCP host (Claude Code, a ChatGPT field for them, LangChain) and the host installs the server, connects, lists the tools and lets the model use them.

| Transport | What the parameters look like | What happens |
| --- | --- | --- |
| **stdio** (local process) | `{"command": "uvx", "args": ["mcp-server-qdrant"]}` (memory, used for agentic RAG later)<br/>`{"command": "npx", "args": ["@playwright/mcp@latest"]}` (browser) | The client starts the server locally and talks over standard input and output. |
| **Streamable HTTP** (server at a URL) | `{"url": "https://mcp.context7.com/mcp"}` (docs) | The client connects to the URL, which answers "list tools" and "call tool". |

### What the stdio commands mean

Both are just commands you could type in a terminal.

- **`uvx`** runs a tool from a package using `uv`, the Python package manager used throughout the course. It builds an isolated, ring-fenced Python environment with the package's dependencies and runs it. `mcp-server-qdrant` is an open-source package you could also `pip install`.
- **`npx`** is the same idea for Node: fetch the latest `@playwright/mcp` (from Microsoft) from the npm repository, install it and run it.

The host then expects that process to speak MCP over standard input and output: list tools, call tool. Playwright's list-tools answer is about 15 tools with natural-language descriptions, which is how an LLM learns to drive a browser.

### Remote servers and sign-in

Streamable HTTP used to be less common and is now much more common. A provider offers it when they are happy for you to use their infrastructure:

- **Free services**, such as Context7, which keeps a coding agent up to date on the latest APIs.
- **Services you already pay for**, such as the Atlassian (Jira) MCP server or GitHub's. Your agent can look through your Jira tickets without you opening Jira.

Remote servers support **authentication (OAuth)**. When Claude Code connects to the Atlassian server, a window opens to sign in to Jira. After that the server sees your data, and **you never give your credentials to the coding agent**.

## Four uses of MCP

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 380, "nodeSpacing": 25, "rankSpacing": 30}}}%%
flowchart TB
    U1["1 Connect AI apps to integrations<br/>ChatGPT and Claude (web, desktop) with Canva, Figma or Notion"]
    U2["2 Connect your own agents to someone else's tools<br/>done in the lab with the Qdrant MCP server"]
    U3["3 Connect coding agents to new capabilities<br/>Claude Code with the Playwright browser server"]
    U4["Less common: build your own MCP server<br/>to share your tools with other people's agents and apps"]
    U1 ~~~ U2 ~~~ U3 ~~~ U4
    class U1 green
    class U2 yellow
    class U3 salmon
    class U4 grey
    classDef green fill:#dcfce7,stroke:#22c55e,color:#14532d
    classDef yellow fill:#fef3c7,stroke:#f59e0b,color:#78350f
    classDef salmon fill:#fee2e2,stroke:#ef4444,color:#7f1d1d
    classDef grey fill:#f1f5f9,stroke:#64748b,color:#1e293b
```

- **Integrations:** connect ChatGPT to Canva to draw diagrams, to Figma to answer questions about your designs or create one, or Claude Desktop to Notion to read and update your notes.
- **Your own agent:** with the OpenAI Agents SDK or LangChain `create_agent`, you pass the MCP parameters and the framework sets up the MCP client for you. It spawns the server process and connects over stdio. In the lab a complete Qdrant vector database (a whole RAG implementation) comes from a few parameters.
- **Coding agents:** as with Playwright last week.
- **Building your own server:** it is simple (the lecturer has a YouTube video, and a local server is even easier, covered in his Agentic track), but not part of this course day.

### Finding MCP servers

There is no single catalogue. You find parameters in posts, on Hacker News, in marketplaces such as **glama.ai**, or inside tools like Claude Code, which also bundle servers into plugins.

## Benefits and downsides

| Benefits | Downsides |
| --- | --- |
| **A huge ecosystem:** most products now publish a server. | **Context cost:** every tool definition takes up context. Claude Code has improved a lot, but a server with many tools (Playwright) still fills it. |
| **Works in any host:** one server for every MCP application. | **Security risks:** results can carry injected instructions. Local servers run open-source code on your machine, and remote ones can add prompt-injection risk. Do an information-risk review before production. |
| **Supports authentication:** remote servers sign users in with OAuth. | **Uneven quality:** servers vary in quality and upkeep. |
| **Any language:** a Python agent can use a Node server. | **Sometimes more complex than needed:** skills can be simpler for coding agents. |

### Vetting a server

Quality varies a lot. Playwright is robust, with Microsoft behind it. Others have red flags. Software engineers know the checks: GitHub stars, the number of open issues, when it was last updated. People who are only AI users may not, so learn how to vet a server before using it.

### When a skill is better

If you only need to add information, a **skill** (a markdown file read progressively as the agent needs it) is simpler than an MCP server. See [MCP and skills](mcp-and-skills.md).

### When not to use MCP

If you are writing your own tools for your own agent, **MCP has no place in that story.** MCP is about using or sharing someone else's tools, and it adds infrastructure: a separate process and a process boundary. For your own tool, decorate a function with `@tool` and pass it to LangChain's `create_agent`.

## Common pitfalls

- **Thinking "host" means a machine.** In MCP, the host is the AI application.
- **Thinking MCP servers always run remotely.** Over stdio they run on your own computer as a separate process.
- **Thinking local means you wrote it.** It is still third-party code, so treat it as such, and check what it can do before running it (my addition, since it runs with your permissions).
- **Using MCP for your own tools.** Use `@tool`, not an MCP server (see above).
- **Adding servers without checking cost.** Each server's tool definitions take context, so connect only what you need (my addition: remove servers you are not using).
- **Asking "why not just call the API?"** The value is the LLM-readable tool descriptions plus a standard way to share and plug in tools.

## Vocabulary

| Term | Meaning |
| --- | --- |
| MCP | Model Context Protocol, an open standard for connecting AI applications to tools and data. |
| Host | The AI application that uses MCP tools. |
| MCP client | Code in the host that connects to one MCP server. |
| MCP server | A bundle of tools, resources and prompts. |
| Transport | How client and server communicate: stdio or Streamable HTTP. |
| stdio | Standard input and output, used to talk to a server launched as a local process. |
| Streamable HTTP | The HTTP transport for remote MCP servers. SSE is the older one. |
| Parameters | The short text (command and args, or URL) that tells a host how to run or reach an MCP server. |
| uvx / npx | Run a Python (uv) or Node (npm) package in an isolated environment, used to start stdio servers. |
| OAuth | The sign-in flow remote MCP servers use, so the agent never sees your password. |
| Tools, resources, prompts | The three things a server can offer. Tools are by far the most used. |

## Related

- [MCP and skills](mcp-and-skills.md): using MCP in Claude Code, with Playwright as the example.
- [Tool calling](tool-calling.md): the tool descriptions an LLM reads.
- [Building an agent with LangChain create_agent](langchain-create-agent.md): a LangChain agent is an MCP host.
- [RAG and agentic RAG](rag-retrieval-augmented-generation.md): MCP is also how to call another agent, and the course connects its vector store this way.
