# Safety guardrails

Security stops attacks. **Safety** makes sure the agent's responses are as expected and suitable before they reach an end user. The tool for it is **guardrails**: checks on model input and output.

```mermaid
flowchart LR
    IN["User or tool input"] --> IG["Input checks<br/>PII, API keys"] --> M["LLM / agent"] --> OG["Output checks<br/>LLM validator, coded checks"] --> OUT["End user"]
    OUT -. "flag a bad response" .-> FL["Review and follow up"]
    FL -. "new golden test cases" .-> T["Testing and audits"]
    T -.-> OG
    style IG fill:#fdf0c8,stroke:#c9a640,color:#4a3d10
    style OG fill:#fdf0c8,stroke:#c9a640,color:#4a3d10
    style M fill:#d6ecf5,stroke:#5a9bb5,color:#1f3a4a
    style FL fill:#fbddd3,stroke:#d08a72,color:#4a2a20
    style T fill:#e2f0d9,stroke:#8fb87a,color:#26401a
```

## Four kinds of guardrail

1. **An LLM validator.** A second model checks each response before it goes out. Very common. Small models fine-tuned for this are fast and cheap, and a [decision model such as Jev](jev-decision-models.md) also works well.
2. **Coded checks.** Plain code on the final text. The crude example is a list of banned words. More useful ones look for personal data (national ID numbers, personal phone numbers) or secrets.
3. **Flagging in the platform.** A button for end users to mark a bad or inappropriate response, plus an operational process to review flags. Watch the flag rate: a rise after a release is a signal to respond.
4. **Comprehensive testing and audits.** Before go-live and continuously through observability. Test responses for quality and content type, and test the LLM validators themselves against **golden test data** that you keep extending with the problems that get flagged.

## Apply them to inputs too

Checks are not only for what the user sees. Use the same checks on what goes **into** an LLM: a national ID number should never reach the model, and neither should an API key (for example a string starting `sk-proj-`). Check both directions for such patterns. This supports the privacy rules in [Responsible AI](responsible-ai.md).

## Common pitfalls

- Relying on the model's own judgement alone for output, with no coded check as a last line.
- Never testing the validator. It is an LLM too and needs golden data.
- A flag button with no one reviewing flags.
- Guardrails on output only, not on input.

## Related

[The lethal trifecta](the-lethal-trifecta.md) · [Agent security: three risks](agent-security-three-risks.md) · [Responsible AI](responsible-ai.md) · [Decision models (Jev)](jev-decision-models.md)
