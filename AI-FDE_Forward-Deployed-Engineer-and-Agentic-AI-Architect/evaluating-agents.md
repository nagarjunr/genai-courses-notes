# Evaluating Agents: Three Kinds of Eval, a Metric Portfolio and the Confusion Matrix

An **eval** checks whether an agent's output is good. This note covers the three ways to check it, why you need a portfolio of metrics instead of one, and the confusion matrix with precision and recall for yes/no decisions, and how UnderCover scores a three-way decision by cost. It builds on [Three traps in designing agentic systems](three-traps-of-agentic-architecture.md) (plausible is not accurate) and [When to split into multiple agents](when-to-use-sub-agents.md) (the LLM as a judge).

## Three ways to check an agent's output

```mermaid
flowchart TD
    E["Agent output"] --> D["1. Direct measurement<br/>code or real-world outcome"]
    E --> J["2. LLM as a judge<br/>another agent scores it"]
    E --> H["3. Human grader"]
    D --> D1["Compare with golden truth<br/>in a curated test set"]
    D --> D2["Measure a real outcome<br/>replies, revenue, profit"]
    J --> J1["Score against a rubric"]
    J --> J2["Verify claims with tools"]
    J --> J3["Check consistency with<br/>a golden answer"]
```

| Type | How it works | Strength |
| --- | --- | --- |
| **1. Direct measurement** | Use code to validate the result. Either compare against a curated test set with known right answers (the **golden truth**, as in the UnderCover claims data), or measure a **real-world outcome**, such as whether people open and reply to the agent's lead emails, or whether revenue rises. | Usually the very best kind of eval, because it needs no opinion. |
| **2. LLM as a judge** | Another agent scores the first agent's output with a qualitative, nuanced assessment. | Handles natural language that code cannot score. |
| **3. Human grader** | A person evaluates the agent's output. | Most trusted for nuance, but slow and costly. |

### Making an LLM judge repeatable

Try to make the judge as quantitative and repeatable as you can:

- Give it **criteria and a rubric**: the exact dimensions to score.
- For each dimension, give **specific examples** of what a 1, 2, 3, 4 and 5 look like. The more precise the rubric, the more repeatable and grounded the scores.

A judge can do more than give an opinion. There are three flavors:

| Flavor | What the judge does | Example |
| --- | --- | --- |
| **Opinion with a rubric** | Scores the output against criteria. | Quality of a report from 1 to 5 on several dimensions. |
| **Verifier** | Uses tools to check the first agent's conclusions, autonomously. | A research agent cites sources. The judge opens the cited pages and confirms they support the report. |
| **Consistency check against a golden answer** | Receives both the agent's output and a curated answer (from a human or a past success) and confirms they agree. | Natural language can use different words for the same meaning, so a string match fails. A judge can tell whether the two say the same thing. |

## One metric is not enough: use a portfolio

The best evals tie closely to the business problem. The closer to the commercial objective, the better you see whether the agent moves the needle. But the ideal business metric, such as revenue, is often **noisy**. Many factors drive revenue besides your agent, and some, like seasonality, you cannot control. Saying "revenue rose because of our agent" can be a stretch.

So in practice you track a **portfolio of metrics**. Some sit close to the agent and respond directly when you change it. Others sit close to the business and tie only weakly to the agent. Together they show whether the agent is moving the business goal.

```mermaid
flowchart LR
    subgraph Near["Close to the agent: easy to attribute"]
        A1["Research quality<br/>LLM judge plus some human grading"]
        A2["Do trades follow<br/>from the research?"]
    end
    subgraph Far["Close to the business: noisy but what matters"]
        B1["Consistent profit"]
        B2["Alpha: return given<br/>the risk taken"]
    end
    A1 --> A2 --> B1 --> B2
```

The lecturer's example is a financial services agent that does market research and equity trading. You measure research quality with an LLM judge and some human grading, and whether trading decisions follow from the research. These are close to the agent. But the business person wants consistent profit and **alpha**, meaning whether the portfolio does well for the amount of risk it takes. You report all of them and tie the agent-level numbers to the profit.

There is an art and science to choosing the metrics. There is no single right answer.

## The confusion matrix

For any decision with a **yes or no** answer (approve this claim? does this person have COVID?), do not only count right versus wrong. Split the wrong answers into two kinds:

- **False positive:** you said yes, and you were wrong. The person has no COVID, but you said they do.
- **False negative:** you said no, and you were wrong. The person has COVID, but you said they do not.

The **confusion matrix** is these four numbers in a grid. Rows are reality (the actual state). Columns are what the test or agent said (the prediction).

| | **Predicted yes** | **Predicted no** |
| --- | --- | --- |
| **Actually yes** | **True positive (TP):** has COVID, test says COVID | **False negative (FN):** has COVID, test says no |
| **Actually no** | **False positive (FP):** no COVID, test says COVID | **True negative (TN):** no COVID, test says no |

Read each cell as "was it right?" then "what did it say?". A false negative *falsely* said negative.

The course slide uses the same layout for a claims decision, where **positive means paying the claim**: rows are the actual outcome, columns are the prediction. It states the two metrics in these words:

- **Precision** = TP / (TP + FP): of those predicted positive, the share actually positive.
- **Recall** = TP / (TP + FN): of the actual positives, the share predicted positive.

In claims terms, a false negative (the slide marks it in red) is refusing a claim that should be paid. A false positive (amber) is paying one that should be refused.

### Precision and recall

| Metric | Formula | In plain English (COVID) | In plain English (claims) |
| --- | --- | --- | --- |
| **Precision** | TP / (TP + FP) | Of the people the test said have COVID, what proportion really do? | Of the claims the agent approved, what proportion should have been approved? |
| **Recall** | TP / (TP + FN) | Of the people who really have COVID, what proportion did the test catch? | Of the claims that should have been approved, what proportion did the agent approve? |

Worked numbers from the lecture:

- 100 people test positive and 95 really have COVID: precision is 95%.
- 100 people really have COVID and 90 test positive: recall is 90%. Ten have it but were missed.

On the grid, precision divides TP by the **predicted yes column**. Recall divides TP by the **actually yes row**.

```mermaid
flowchart LR
    P["Precision<br/>TP / (TP + FP)<br/>Look along the predicted yes column"]
    R["Recall<br/>TP / (TP + FN)<br/>Look along the actually yes row"]
```

The lecturer's advice on remembering: you will not retain which is which, and that is normal. Redraw the confusion matrix each time. A memory hook is that precision is about *being precise* when you say yes: of those you flagged, how many were right. The lecture also suggests an exercise: say both definitions out loud for COVID tests, then for approving or rejecting a claim.

## Why this matters: false positives and false negatives are not equal

A business usually has **different tolerance** for each kind of error, and that should shape both your evals and your prompts. You evaluate both, and you tell the agent which way to lean on borderline cases: toward yes or toward no.

For UnderCover (the course's insurance claims case), the position is:

| Error | What it means | Cost |
| --- | --- | --- |
| **False positive** | Approve a claim that should have been rejected. | Loses money on that claim. |
| **False negative** | Reject a claim that should have been approved. | Reputational damage and upset customers. An appeals process may later show the claim should have been accepted. |

The lecturer says UnderCover **tolerates false positives more than false negatives**, and that this is common in business. It can feel backwards, since a wrongly approved claim costs money and a wrongly rejected one saves it. But the reputational damage from denying a valid claim is usually worse than paying the occasional bad claim, depending on how large the claim is. This links to the earlier point that rationale and outcomes such as appeal-overturn rates must be measured.

```mermaid
flowchart TD
    Q["Borderline claim"] --> T{"Which error<br/>costs the business more?"}
    T -->|"Wrong rejection<br/>reputation, appeals"| L["Prompt the agent to lean toward approving<br/>accept more false positives"]
    T -->|"Wrong approval<br/>is the bigger cost"| M["Lean toward rejecting or referring<br/>accept more false negatives"]
    L --> V["Evaluate both error types<br/>and report precision and recall"]
    M --> V
```

## UnderCover's 3x3 matrix: score by cost

UnderCover is not a plain yes/no problem. There are three possible decisions: **approve**, **decline** or **refer** (escalate to a human handler for further work). So the matrix is 3x3. Rows are what the human handler decided (the truth). Columns are what the agent decided. The diagonal is perfect agreement. Every other cell is a mistake.

Instead of just counting errors, each cell gets a **penalty score**: how much that mistake costs the business. The numbers come from the business, not from the engineer.

| Handler decided \ Agent decided | Approve | Decline | Refer |
| --- | --- | --- | --- |
| **Approve** | $0 | $1,500 (wrongful decline) | $50 (needless referral) |
| **Decline** | Amount paid (wrongful payment) | $0 | $50 (needless referral) |
| **Refer** | Amount paid (wrongful payment) | $1,500 (wrongful decline) | $0 |

| Mistake | Penalty | Why |
| --- | --- | --- |
| **Right decision** | $0, or the difference when the amount is wrong | Nothing went wrong. |
| **Wrongful decline** | $1,500 | Complaints and lost customers. The claim usually ends up paid after an appeals process, but the hassle costs the company about this much. This is the number the business supplied. |
| **Wrongful payment** | The amount paid out | The loss that should not have happened. |
| **Needless referral** | $50 | No customer is upset and no money is wrongly paid, but a handler's time is spent on a case the agent had enough information to decide. |

A wrongful payment above $1,500 costs more than a wrongful decline, because the penalty is the amount paid. That is very unlikely here, since the agent is meant to refer anything over $1,000, and it is penalised very heavily when it happens.

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 380, "nodeSpacing": 25, "rankSpacing": 30}}}%%
flowchart LR
    D["Agent decision vs<br/>handler decision"] --> Right{"Same?"}
    Right -->|Yes| Z["Penalty $0<br/>or the difference if<br/>the amount is wrong"]
    Right -->|No| W{"What did the<br/>agent do?"}
    W -->|"Declined something that should<br/>be approved or referred"| P1["Wrongful decline<br/>$1,500"]
    W -->|"Approved something that should<br/>be declined or referred"| P2["Wrongful payment<br/>the amount paid"]
    W -->|"Referred something it<br/>could have decided"| P3["Needless referral<br/>$50"]
    class D blue
    class Z green
    class P1 salmon
    class P2 salmon
    class P3 yellow
    classDef blue fill:#dbeafe,stroke:#3b82f6,color:#1e3a5f
    classDef green fill:#dcfce7,stroke:#22c55e,color:#14532d
    classDef yellow fill:#fef3c7,stroke:#f59e0b,color:#78350f
    classDef salmon fill:#fee2e2,stroke:#ef4444,color:#7f1d1d
    linkStyle default stroke:#64748b,stroke-width:1.5px
```

The average penalty per case is the **business metric**. A score of zero means everything went well, and the model is dinged by the consequences of each error. This is how a false negative being worse than a false positive turns into a number.

## A metric suite for UnderCover

No single number is enough, so UnderCover uses a set:

| Metric | What it measures | Watch out for |
| --- | --- | --- |
| **Accuracy** | How often the result matched the test data. | Easy to inflate by always saying yes. |
| **Decision accuracy** | How often the decision alone was right. | Same. See below. |
| **Cohen's kappa** | Accuracy rescaled so that doing as well as chance scores 0 and perfect scores 1. | Common in practice. Used in the lab. |
| **Cost of mistakes** (average penalty) | The 3x3 matrix penalties averaged over cases. The real business metric, with 0 as the best. | Can be gamed by refusing to decide, see next row. |
| **Straight-through rate** | How often the agent answered itself without referring to a handler. | Needed alongside the penalty. |
| **Precision and recall on approvals** | Precision: of the claims the agent approved, the share that should have been. Recall: of the claims that should have been approved, the share the agent approved. | Treats approve against not-approve only. |

### Why the straight-through rate is needed

If the agent returned "refer" for every claim, its average penalty would be $50 per case. That might beat every other approach, so the penalty alone would call it a success. But the business would be unhappy because the agent is doing nothing and every case goes to a human. The straight-through rate catches this.

### Decision accuracy in the confusion matrix

Accuracy is the simple one-number version: the green diagonal (right answers) divided by the total of all cells. With three outcomes, the course collapses them to two: **approve** versus **not approve** (decline or refer). Then true positives plus true negatives, over all cases, is the decision accuracy. A 50% score means the approve-or-not decision was right half the time.

The weakness is that a model that approves everything still scores well. The lecturer recalled about 56% on the course test data, but said it from memory, so check the figure in the lab. That is why Cohen's kappa rescales it: approving everything gets a kappa of 0, and a good kappa needs you to beat that baseline.

## Common pitfalls

- **Reporting only accuracy on a yes/no task.** A single "percent right" hides which kind of error you make. Report the confusion matrix, or precision and recall.
- **Treating both errors as equal.** The costs are rarely equal. Agree with the business which error is worse before tuning prompts or thresholds.
- **Assuming false positives are the worse error.** In the UnderCover case, wrongly rejecting a valid claim is the one that does the damage. Check for each business.
- **Judging with a vague rubric.** Without criteria and examples for each score, an LLM judge's scores drift and cannot be compared across runs.
- **Chasing only the business metric.** Revenue or profit is noisy and has outside causes. Pair it with agent-level metrics you can move directly.
- **Using only agent-level metrics.** A high research-quality score does not mean the business gained. Keep the business metric in the portfolio.
- **Counting all mistakes the same in a multi-outcome task.** Where there are more than two decisions, ask the business for a cost per kind of error and score by cost.
- **Optimising the average penalty alone.** An agent that refers everything gets a low, steady penalty and no value. Always pair it with the straight-through rate.
- **Trusting accuracy when one answer dominates.** Always saying yes can look decent. Compare with the always-yes baseline, or use Cohen's kappa.
- **String-matching natural language against a golden answer.** Different wording can mean the same thing. Use a judge for consistency checks.

## Vocabulary

| Term | Meaning |
| --- | --- |
| **Eval** | A check of how good an agent's output is. |
| **Golden truth / golden answer** | A curated, trusted right answer attached to an input, from a human or a past success. |
| **LLM as a judge** | An agent that scores another agent's output, ideally with a rubric. |
| **Rubric** | Criteria, dimensions and scored examples the judge uses. |
| **Portfolio of metrics** | A set of metrics from agent-level to business-level, read together. |
| **Alpha** | Return of a portfolio relative to the risk it takes. |
| **Confusion matrix** | A 2x2 grid of true and false positives and negatives for a yes/no decision. |
| **Refer** | Escalate the case to a human handler for further work. |
| **Penalty score** | The business cost assigned to a kind of mistake, with 0 for a right decision. |
| **Straight-through rate** | Share of cases the agent resolves without referring to a human. |
| **Cohen's kappa** | Accuracy rescaled so chance-level performance scores 0 and perfect scores 1. |
| **False positive** | Said yes, was wrong. |
| **False negative** | Said no, was wrong. |
| **Precision** | Of the yeses you gave, the proportion that were right. |
| **Recall** | Of the real yeses, the proportion you found. |

## Related

- [LLM as a judge with a reference answer](llm-as-a-judge-with-a-reference-answer.md): rubrics, grading against a golden answer, and Jev as the judge.
- [Three traps in designing agentic systems](three-traps-of-agentic-architecture.md): plausible versus accurate, and measuring the business outcome.
- [When to split into multiple agents](when-to-use-sub-agents.md): the independent evaluator as one reason to add an agent.
- [Decision models (Jev)](jev-decision-models.md): confidence and accuracy by band for choice-style tasks.
- [Reading AI benchmarks](reading-ai-benchmarks.md): public benchmarks, which are not a substitute for your own evals.
- [Best practices](best-practices.md): the evals checklist.
