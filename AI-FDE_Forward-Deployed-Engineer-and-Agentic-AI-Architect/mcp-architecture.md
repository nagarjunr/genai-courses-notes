# MCP Architecture: Host, Client, Server and Transports

The earlier note [MCP and skills](mcp-and-skills.md) used MCP as a feature of a coding agent (Claude Code). This note covers the other use: **equipping your own agent with tools through MCP** in your own application. It explains the three terms that cause the most confusion (host, client, server), the two transports (stdio and Streamable HTTP), and what the MCP layer is really for.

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
    classDef blue fill:#0e86a8,stroke:#0a5f78,color:#ffffff
    classDef green fill:#1fd1a1,stroke:#12997a,color:#06241c
    classDef yellow fill:#ffc455,stroke:#c99020,color:#2b1d00
    classDef salmon fill:#f2735a,stroke:#b9472f,color:#ffffff
    classDef grey fill:#6f8f9c,stroke:#4a6570,color:#ffffff
    linkStyle default stroke:#5fa8b3,stroke-width:2px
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
    style PC fill:#0b2c33,stroke:#1c4a55,color:#9fe8d0
    style R1 fill:#0b2c33,stroke:#1c4a55,color:#9fe8d0
    style R2 fill:#0b2c33,stroke:#1c4a55,color:#9fe8d0
    style H fill:#0b2c33,stroke:#1fd1a1,stroke-width:3px,color:#9fe8d0
    classDef blue fill:#0e86a8,stroke:#0a5f78,color:#ffffff
    classDef green fill:#1fd1a1,stroke:#12997a,color:#06241c
    classDef yellow fill:#ffc455,stroke:#c99020,color:#2b1d00
    classDef salmon fill:#f2735a,stroke:#b9472f,color:#ffffff
    classDef grey fill:#6f8f9c,stroke:#4a6570,color:#ffffff
    linkStyle default stroke:#5fa8b3,stroke-width:2px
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

## Common pitfalls

- **Thinking "host" means a machine.** In MCP, the host is the AI application.
- **Thinking MCP servers always run remotely.** Over stdio they run on your own computer as a separate process.
- **Thinking local means you wrote it.** It is still third-party code, so treat it as such, and check what it can do before running it (my addition, since it runs with your permissions).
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
| Tools, resources, prompts | The three things a server can offer. Tools are by far the most used. |

## Related

- [MCP and skills](mcp-and-skills.md): using MCP in Claude Code, with Playwright as the example.
- [Tool calling](tool-calling.md): the tool descriptions an LLM reads.
- [Building an agent with LangChain create_agent](langchain-create-agent.md): a LangChain agent is an MCP host.
- [RAG and agentic RAG](rag-retrieval-augmented-generation.md): MCP is also how to call another agent, and the course connects its vector store this way.
