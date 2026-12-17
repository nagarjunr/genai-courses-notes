# Responsible AI: Six Pillars, Privacy and Accountability

Responsible AI is another topic that could fill a course. For an FDE the key point is simple: **consider it, and build it into the project plan**. It is a likely interview question ("what is responsible AI, and what matters to an FDE?"). This note covers the six pillars, then privacy and accountability in more detail.

## Six pillars

```mermaid
flowchart LR
    S["<b>Safety</b><br/>Guardrails on output"]
    F["<b>Fairness and bias</b><br/>Test at every stage, from evals<br/>and data curation onward"]
    SE["<b>Security</b><br/>Scoped access, injection"]
    P["<b>Privacy</b><br/>What you send to the provider"]
    T["<b>Transparency</b><br/>Explainability and observability"]
    A["<b>Accountability</b><br/>A human is always responsible"]
    S ~~~ F ~~~ SE ~~~ P ~~~ T ~~~ A
    style S fill:#e3f0fa,stroke:#86b6dc
    style F fill:#fde8e0,stroke:#e3a592
    style SE fill:#fff4d6,stroke:#e0c26a
    style P fill:#e6f4ea,stroke:#7fbf93
    style T fill:#f6e5f0,stroke:#cf93b8
    style A fill:#e3f0fa,stroke:#86b6dc
```

What matters is that **all six have been considered**. Where one affects your project, it needs an **owner**, its issues **identified up front and signed off**, so that it does not become a showstopper later. Budget and plan for these activities **during the project and after go-live**.

- **Safety and alignment.** See [Safety guardrails](safety-guardrails.md).
- **Fairness and bias.** Depends on the project but is often very important. Have comprehensive plans to **test for and account for bias at every stage**, even up front in the evals and the data curation. It affects everything. Ask which teams in the firm are best placed to analyse the solution for bias and sign off the results.
- **Security.** Goes hand in hand with safety and privacy. See [Agent security](agent-security-three-risks.md).
- **Privacy.** See below.
- **Transparency.** Partly **explainability**, which used to be a bigger problem: LLMs now explain themselves well with reasoning traces. It still matters, and goes hand in hand with observability.
- **Accountability.** See below.

Also ask: who is in charge of privacy at the company, and are they involved at the right stages?

## Privacy

When you use LLM APIs or products:

1. **Prompts are sent to the external company.** Everything in the context window goes to the model provider.
2. **Know the training policy.** Consumer chat products may train on conversations; business APIs typically do not. Mainstream labs such as OpenAI, Anthropic and Google do not share or train on data from paid enterprise accounts, or any paid account. Their policies are documented, and your information security team should check them. These companies are SOC 2 certified and independently audited.
3. **Minimize personal data.** Send only what the task needs; redact or anonymize the rest as appropriate. If you do not need names, and certainly not social security numbers, do not send them. Guardrails, and even a decision model such as [Jev](jev-decision-models.md), can check that nothing unwanted leaves.

Some companies run models on their own hardware (the open-weight options from Week 1, for example vLLM on Runpod or on-premises). Most call out to the cloud.

### Treat it as a technical dependency

Treat the context window like data sent to **any** third party, **but no worse**. If you would normally trust a SOC 2 certified vendor with data, a SOC 2 certified LLM provider is the same.

Some people worry illogically because LLMs feel human, as if they are learning and remembering what you say. They are stateless; you resend everything each call. If other teams push back, remind them it is a technical dependency like any other, as with Workday for HR and pay data, or Microsoft for email. Run the usual **information security review**: the third party, the contract, the vendor risk and the data sent, then make a **risk management decision**.

The different worry, that agents might **leak private data from your own databases**, is a **security** issue (the "lethal trifecta"). See [Agent security](agent-security-three-risks.md).

## Accountability

**A human is always accountable for the quality and the ultimate outcomes.** In practice:

- **A human in the loop wherever appropriate.** Approval steps for consequential actions, unless leadership has accepted the risk.
- **An audit trail, alerting and flagging,** to monitor and quickly correct issues and raise them to the right people.
- **Clear ownership.** The LLM is the tool, not the owner. You can never blame the LLM.

### "But what about hallucinations?"

If you are a **user** of ChatGPT or Claude Code and it hallucinates, you can be upset. As an AI architect or FDE you are **not a user, you are building with AI**: a business solution on models that you know predict likely tokens. Making those tokens align with the business objective is your job. If they are misaligned, you are accountable, not the token predictor. In practice that means building controls and safeguards, testing, and checks that validate the evidence and annotations behind an LLM's decision. The project leader is accountable for the whole team doing it properly.

This is why the FDE is in demand: someone must use the LLM to reach the goal **and** be accountable for the outcome. If we did not need that, we would just use the LLM.

## Common pitfalls

- **Treating responsible AI as someone else's topic.** Each relevant pillar needs an owner and a sign-off in the plan.
- **Testing for bias only at the end.** Build it into evals and data curation.
- **Fearing the provider's training on your paid data without checking.** Read the documented policy; run the security review.
- **Sending personal data you do not need.** Minimize and redact.
- **Blaming the LLM.** Accountability stays with the people building and running the solution.

## Related

- [Governance of an AI project](ai-project-governance.md)
- [How much autonomy to give an agent](how-much-autonomy-to-give-an-agent.md)
- [Observability with Langfuse](observability-with-langfuse.md)
- [Decision models (Jev)](jev-decision-models.md)
- [Handover and adoption](handover-and-adoption.md)
- [Best practices](best-practices.md)
