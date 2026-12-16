# What Is a Forward Deployed Engineer? The Role and the Roadmap

"FDE" is the course's target job title, and the term has more than one meaning. This note gives the history of the title, what it means today, and the roadmap the course uses to get you ready: three skill sets and two kinds of experience.

## Where the term comes from

| When | Who | Meaning |
| --- | --- | --- |
| About 2006 to 2007 | Palantir (the term was coined by its CTO) | An employee **embedded at a client**, taking Palantir's platform, customizing it to the client's problems and taking it live. Nothing to do with AI. |
| 2025 to 2026 | OpenAI | AI engineers who work for a frontier lab and are **deployed to a customer's site** to get AI live using the lab's models. In 2026 OpenAI launched a separate organization to embed FDEs in organizations "working on complex problems in demanding environments". |
| Today, in practice | The wider industry | Loosely, **any applied AI engineer** who solves business problems with AI: selecting, applying and deploying LLMs and agents, perhaps on a client site, perhaps just working with clients. |

So a job ad that says FDE can mean the narrow OpenAI-style role (employed by a lab, placed at an end client) or the broad one (any customer-facing applied AI engineer).

## The short answer

The lecturer's view: it is a **new fancy name for something you may already know**: a software consultant or solutions consultant. It is a **customer-facing engineer in the field of AI**. In one phrase, an **AI solutions architect**, which is the older name for what is now called an FDE.

## The roadmap: three skill sets and two kinds of experience

```mermaid
flowchart TD
    A["Skill set 1: AI Engineering<br/>Week 1"] --> B["Skill set 2: AI Architecture<br/>Week 2"]
    B --> C["Skill set 3: Forward Deployed Engineering<br/>Week 3"]
    D["Experience 1: a portfolio of real<br/>business problems solved with LLMs and agents"] --> E["AI FDE ready"]
    F["Experience 2: partnership with<br/>customers, internal or external"] --> E
    C --> E
```

| Skill set | What it is | Week | Topics and technologies |
| --- | --- | --- | --- |
| **AI Engineering** | Selecting, applying and optimizing LLMs and agents for a task. | 1 | Choosing models, agent frameworks, the ADLC, open-source and local models, context engineering, harness engineering. LangChain, Claude Code, Claude Agent SDK. |
| **AI Architecture** | Designing large-scale AI systems that are accurate, scalable, secure and resilient. | 2 | Evals, observability, agentic RAG, memory, MCP, durable state, agent swarms, self-improvement (even recursive). LangGraph, Langfuse. |
| **Forward Deployed Engineering** | Taking a customer's idea to a proven AI solution in production. The "AI solutions architecture" part. | 3 | Customer discovery, API and MCP gateways, the enterprise context layer, production deployment, cloud infrastructure, operational handover and adoption. AWS AgentCore and other cloud platforms. A mix of business and technical topics at a senior level. |

### The three weeks at a glance

The course's "Everything you can do" slide lists the topics and technologies for each week. Week 3 was shown as "coming right up".

```mermaid
flowchart LR
    subgraph W1["Week 1: AI Engineering"]
        direction TB
        T1["Agent loops and tools, frontier LLMs, model selection, agent frameworks,<br/>coding agents, the ADLC, open-source and local models, token cost,<br/>context engineering, harness engineering"]
        K1["Tech: OpenAI SDK, OpenRouter, LangChain, Claude Code, Claude Agent SDK"]
    end
    subgraph W2["Week 2: AI Architecture"]
        direction TB
        T2["System design, agent architecture, evals and observability, cost and speed trade-offs,<br/>agentic RAG and memory, MCP, durable state, human in the loop, swarms, self-improvement"]
        K2["Tech: Langfuse, Qdrant / vector db, MCP, LangGraph, Supabase"]
    end
    subgraph W3["Week 3: Forward Deployed Engineering"]
        direction TB
        T3["Customer discovery, governance and compliance, security and guardrails,<br/>API and MCP gateways, enterprise context layer, enterprise integrations,<br/>cloud infrastructure, production deployment, operational handover, adoption"]
        K3["Tech: serverless, AWS AgentCore Gateway, Policy, Memory and Runtime"]
    end
    W1 --> W2 --> W3
    style W1 fill:#e6f4ea,stroke:#9bc5a8
    style W2 fill:#fff4d6,stroke:#e0c26a
    style W3 fill:#fde8e0,stroke:#e3a592
```

Week 3 is the only week built on one cloud: its technologies are **serverless** and four **AWS AgentCore** services (Gateway, Policy, Memory, Runtime). The week 3 topics are about half business (discovery, governance, handover, adoption) and half technical (security, gateways, context layer, deployment).

Skills alone are not enough. You also need two kinds of **experience**.

### Experience 1: solve real business problems with LLMs or agents

Show a portfolio of projects that solve a real commercial problem.

- **Best:** deliver a real LLM or agent project for a customer or your employer, such as an agentic RAG project.
- **Second best:** build something yourself in your own time that solves a real commercial problem. Put it on GitHub and post about it.
- **Make it your own.** The course builds a large commercial project. The lecturer advises changing it, for example applying it to a different business area you know well, adding your own take, and describing what you did and learned.
- **Visibility helps.** Posting about the work and supporting other learners' posts raises the profile of everyone's work.

### Experience 2: partner with customers

Work directly with customers, internal or external. It **does not need to be an AI project**. Any time you worked with users counts, as long as you can show you:

- gathered their requirements,
- built something that addresses them,
- proved it, perhaps with evaluations,
- collected feedback, and
- made sure it was adopted.

If you are in a large company, delivering to another team counts as a customer.

## What the job market shows

The lecturer reviewed **316 job postings from 184 employers** worldwide:

| Requirement | Share of postings |
| --- | --- |
| Needs AI engineering | 88% |
| Needs AI architecture | 79% |
| Needs forward deployed engineering | 95% (the remaining 5% were in the same area without using the phrase) |
| Needs solving real-world business problems | 88% |
| Needs delivery to end customers or internal customers | 78% |
| Needs **all five** areas | 41% |
| Needs **exactly four** | 48% |

Note on the last two rows: the lecture said 41% needed all five and 48% "at least four". The course resources page later corrected this: **48% needed four of the five areas and 41% needed all five**, so the two figures do not overlap (about 89% need four or more). Treat the figures as approximate. The point is that these five areas broadly cover what an FDE role asks for.

## Common pitfalls

- **Assuming FDE means one thing.** Check whether an ad means a lab-employed embedded engineer or any customer-facing applied AI engineer.
- **Collecting skills without proof.** Skills need a portfolio and real customer partnership behind them.
- **Waiting for the perfect employer project.** A self-built project that solves a real business problem is the fallback.
- **Treating customer experience as AI-only.** Any customer partnership counts.

## Vocabulary

| Term | Meaning |
| --- | --- |
| FDE (Forward Deployed Engineer) | An engineer embedded with, or working closely with, a customer to get a solution live. |
| Applied AI engineer | An engineer who uses AI to solve business problems. |
| AI solutions architect | The older name for the broad FDE role. |
| AI engineering, AI architecture, FDE | The three skill sets in the roadmap, one per week. |
| ADLC | Agentic Development Lifecycle: building code and agents with agents. |

## Related

- [Best practices for an AI FDE or architect](best-practices.md): section 9 on getting ready for the role.
- [Comparing models: trade-offs, the Pareto frontier and plots](comparing-models-pareto-plots.md): the FDE habit of testing models on the customer's task.
- [Index of notes](README.md): the course roadmap by week.
