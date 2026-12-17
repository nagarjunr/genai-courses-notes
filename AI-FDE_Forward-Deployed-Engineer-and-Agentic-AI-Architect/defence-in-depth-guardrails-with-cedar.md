# Defence in depth: guardrails in three layers, with Cedar

A control worth having is worth having **in more than one place**. The example: it must not be possible to pay out more than **$1,000** on a claim. That one rule is enforced in three layers, so that if one layer misses it, another catches it. This follows the idea that limits belong in code and APIs, not only in a prompt (see [Agent security: three risks](agent-security-three-risks.md)).

```mermaid
flowchart LR
    A["<b>The agent</b><br/>Model check<br/>what goes into the model<br/>or comes out of it"] -- "MCP tool calls<br/>signed with SigV4" --> G["<b>AgentCore Gateway</b><br/>Cedar Policy<br/>no payout over $1,000<br/>only the tools it needs"] -- "HTTPS calls<br/>with the API key" --> U["<b>The app</b><br/>API key and limit<br/>calls need the key<br/>a second $1,000 limit"]
    style A fill:#d6ecf5,stroke:#5a9bb5,color:#1f3a4a
    style G fill:#fdf0c8,stroke:#c9a640,color:#4a3d10
    style U fill:#e2f0d9,stroke:#8fb87a,color:#26401a
```

| Layer | Control | Strength | Weakness |
| --- | --- | --- | --- |
| **Model** | Checks on what goes into and comes out of the model (see [Safety guardrails](safety-guardrails.md)). | Catches intent and context, and can explain. | Probabilistic: it can be fooled. |
| **Gateway policy** | A Cedar rule: forbid the payout tool when the amount is over $1,000, and expose only the tools the agent needs. | Deterministic, central, covers every agent that uses the gateway. | Only sees what crosses the gateway. |
| **The app** | Calls need the API key, and the app enforces its own $1,000 limit. | The last line: holds even if the gateway is bypassed or misconfigured. | Sits where the action happens, so each app must implement it. |

The cheapest layer to rely on is the one nearest the action. The most flexible is the model. Use all three.

## What a Cedar policy looks like

**Cedar** is an open-source language for describing rules about who may do what to which resource. The lecturer notes AgentCore lets you write policies in plain language and turns them into Cedar. This one forbids the payout tool above $1,000:

```cedar
forbid(
  principal is AgentCore::IamEntity,
  action == AgentCore::Action::"undercover-app___pay_claim",
  resource == AgentCore::Gateway::"<gateway arn>"
) when {
  context.input.amount.greaterThan(decimal("1000.00"))
};
```

Reading it: for any IAM-authenticated caller, forbid the `pay_claim` action on this gateway, when the `amount` input is greater than 1000.00. The action name is the target name plus the operation ID (see [AgentCore Gateway](agentcore-gateway.md)).

**Log only first, then enforce.** Start a new policy in a mode that only logs what it would block, check the log for false positives, and only then switch to enforcement.

## Common pitfalls

- Enforcing a limit in the prompt or the gateway alone.
- Switching a new policy straight to enforcement without watching what it would have blocked.
- A gateway limit and an app limit that disagree. Keep the numbers in one place or test both.
- Forgetting the allow side: expose only the tools each agent needs.

## Vocabulary

- **Defence in depth:** several independent controls, so one failure does not break safety.
- **Cedar:** an open-source policy language from Amazon.
- **Principal, action, resource:** the who, what and on-what of a Cedar rule.
- **`forbid ... when`:** a Cedar rule that denies when its condition holds.

## Related

[AgentCore Gateway](agentcore-gateway.md) · [Safety guardrails](safety-guardrails.md) · [Agent security: three risks](agent-security-three-risks.md) · [How much autonomy](how-much-autonomy-to-give-an-agent.md)
