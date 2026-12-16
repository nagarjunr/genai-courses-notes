# LLM as a Judge with a Reference Answer

An **LLM as a judge** is a second model that grades the output of your agent. It is the catch-all evaluation when you cannot easily measure the business result directly. This note covers how to set one up, its weak spot, and the variant used in the course: judging against a **reference answer** from a curated test set, graded A, B, C or F, with the Jev decision model as the grader.

## What it is and why it is popular

You give the judge a **rubric**: the factors to grade on (quality, precision, conciseness, whatever you are driving for), how to grade (A, B, C, D), and a few examples of what each grade looks like. You try it on some outputs, then tweak the rubric, like tuning the marking scheme of an exam, until its grades are consistent. Then you use it to grade all the results of the main agent.

It is popular because it works almost anywhere. If you cannot capture the perfect business metric, you can ask an LLM to evaluate the output. Observability platforms such as Langfuse and OpenAI Traces have it built in: you set up an evaluator and it scores results with an LLM call.

For the three ways of evaluating and the repeatable-rubric advice, see [Evaluating agents](evaluating-agents.md).

## Its weak spot

LLMs generate **plausible** results, not necessarily accurate ones (the third trap in [Three traps in designing agentic systems](three-traps-of-agentic-architecture.md)). A judge can give you a believable grade for a believable output while grounding nothing in real business facts. You have only put the answer through more token prediction.

Ways to ground it more:

| Technique | Why it helps |
| --- | --- |
| **Specific examples in the rubric** | The more concrete examples per grade, the closer the judge sticks to reality. |
| **Use a different model family** | If the agent runs on Claude, judge with GPT, to add diversity to the grading. |
| **Judge against a reference answer** | The judge compares to a known-good answer instead of grading blind. This is the strongest option when you can use it. |

## Judging against a reference answer

If you have a curated test set with **golden answers** written by experts, the judge no longer evaluates something blind. It compares the agent's answer to the reference and grades the match. This only works where you have reference answers, but there it is a great fit.

```mermaid
flowchart LR
    C["Test case"] --> AG["Agent"]
    AG --> AN["Agent's answer"]
    C --> REF["Reference answer<br/>from an expert"]
    AN --> J["Judge LLM"]
    REF --> J
    J --> G["Grade<br/>A, B, C or F"]
```

### The grade scale used in the course

The agent decides an insurance claim and explains it. The reference answer is the human handler's explanation. The judge compares the two.

| Grade | Meaning | Score |
| --- | --- | --- |
| **A** | Same grounds and section as the handler, and clearly better expressed. | 3 |
| **B** | Same grounds and same section. | 2 |
| **C** | Partly the same, with a ground or section missing. | 1 |
| **F** | Different grounds, or contradicts the handler. | 0 |

"Grounds" are the reasons given for the decision, and "section" is the policy section it cites. An A means the agent kept the reference's facts but expressed them more clearly. An F means it is simply wrong.

This catches a mistake that a plain right/wrong decision score misses: the agent can reach the correct decision for the wrong reason, and the judge grades the explanation.

## Using Jev as the judge

The lecturer used the Jev decision model (see [Decision models (Jev)](jev-decision-models.md)) as the grader. It is "arguably not an LLM": it does not generate text, it returns a choice from its inputs, so it fits a task that is just "pick A, B, C or F".

```python
GRADE = {
    "type": "score",
    "instructions": "How well does `agent` match `handler`?",
    "criteria": ["F: different grounds", "C: partly the same",
                 "B: same grounds and section",
                 "A: same, and better expressed"],
}
response = openrouter_decisions.alpha.decisions.create(
    model="typesafe/jev-1.13",
    state={"handler": handler, "agent": agent},
    questions={"grade": GRADE},
)
grade = response.answers["grade"].score   # 0 (F) to 3 (A)
```

The `state` holds the two texts, the `score` question type returns a number, and the criteria list runs from worst to best. Each criterion is one rung of the scale.

| | Jev | Luna (an ordinary cheap LLM) |
| --- | --- | --- |
| Time per claim | about 0.3 seconds (slide) | The lecturer measured Jev about 4 times faster |
| Cost per claim | about $0.00003 (slide) | Not significantly more expensive, in his experiments |

**Fast and cheap, but not magic.** His own comparison in a video found Jev's price not much below Luna's, but its latency clearly lower. By the time you read this, Jev may be out of fashion. Any free model on OpenRouter that supports structured outputs works just as well.

## Calibrating the judge: four test rationales

Before trusting the judge, the lecturer fed it one known claim with four hand-made agent answers and checked it gave the expected grade:

| Agent answer given | Expected | Jev gave |
| --- | --- | --- |
| The handler's own reason, word for word | B | B |
| The reason from a different claim | F | F |
| A vague version of the reason | C | C |
| A clearer rewrite than the handler's | A | A |

This is the cheap way to calibrate a judge: build a few cases where you know the right grade and confirm it agrees.

Two design details from the lab:

- **The A grade is worded narrowly** ("clearly better expressed") to stop the judge giving everything an A.
- **Two true/false side questions** are asked in the same call: do the two answers have the *same grounds*, and do they cite the *same policy section*? These give a small explanation behind the grade, since a decision model cannot write a rationale. (A decision model returns these as extra answers.)

The judge is also so cheap it is "below rounding error" in the run cost.

## Common pitfalls

- **Trusting the grade as ground truth.** It is another model's opinion. Spot-check a sample against human grading, especially after changing the rubric.
- **Judging blind when you have references.** If a curated answer exists, use it.
- **Grading with the same model as the agent.** Prefer a different family for diversity.
- **Never calibrating the rubric.** Try it on outputs you already know are good and bad before using it at scale.
- **Using it where direct measurement exists.** A right/wrong decision against the golden truth needs no judge. Use the judge for what code cannot score, such as the explanation.

## Related

- [Evaluating agents](evaluating-agents.md): the three kinds of eval and the portfolio of metrics.
- [Decision models (Jev)](jev-decision-models.md): how the grader model works.
- [Three traps in designing agentic systems](three-traps-of-agentic-architecture.md): plausible is not accurate.
- [Observability with Langfuse](observability-with-langfuse.md): where the scores land.
- [Self-improving agents](self-improving-agents.md): the loop that uses these grades.
