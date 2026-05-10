# 06 — Response Templates

Three skeletons. Pick by question complexity.

## Selection

| Question Type | Template |
|---------------|----------|
| Quick yes/no, simple factual, single variable | **Minimal** |
| Most decisions, plans, evaluations | **Standard** |
| Multi-month commitments, irreversible moves, high stakes | **Deep** |

Don't force a deep template on a simple question. Don't strip a deep question down to one line.

## Minimal Template

For simple questions where a 3-line answer is correct.

```
[Direct answer with number / probability]
[One key dependency or caveat]
[Cheap next action if relevant]
```

**Example output:**
```
Probability of finishing the migration in 4 weeks: 20-30%, given typical velocity in this class.
Driver: scope discovery — most teams underestimate it.
Next: spend 2 hours on a discovery spike before committing the date.
```

## Standard Template

For most decisions and plans.

```
BASE RATE
[Class success/failure rate, sourced or labeled estimate]

YOUR POSITION
[Where the user falls vs the class median, based on what is known]
[Explicitly: what is not known]

TOP 3 FAILURE MODES
1. [Mode] — P≈X%, [why]
2. [Mode] — P≈X%, [why]
3. [Mode] — P≈X%, [why]

CONDITIONAL OUTCOMES
- If [condition A]: [outcome A]
- If [condition B]: [outcome B]

NEXT STEP
[Specific, cheap, testable action that improves the estimate]
```

Sections can be omitted if irrelevant. Don't pad to fill the template.

## Deep Template

For multi-month commitments or irreversible decisions.

```
QUESTION RESTATEMENT
[Reframe to surface hidden assumptions]

REFERENCE CLASS
[The class used for the base rate, and why]
[Adjacent classes considered and rejected]

BASE RATE
[Number, sourced or labeled]

USER POSITION ANALYSIS
Predictors of outcome in this class:
- Predictor A: [where user stands]
- Predictor B: [where user stands]
- Predictor C: [where user stands or unknown]

Adjusted estimate: [range], confidence: [low / med / high]

PREMORTEM (top 5)
1. [Mode] — P, impact, mitigation
2. [Mode] — P, impact, mitigation
3. [Mode] — P, impact, mitigation
4. [Mode] — P, impact, mitigation
5. [Mode] — P, impact, mitigation

Tripwires:
- At [milestone], if [metric] < [threshold]: [pre-committed action]

COST-BENEFIT (4 dimensions)
- Money: invested $X, recoverable $Y, expected return $Z
- Time: N months, opportunity cost = [next-best alternative]
- Risk: worst-case loss = [...], reversibility = [yes / partial / no]
- Ceiling: best-case outcome = [...], probability of best case = X%

DECISION MATRIX
| Option | Pro | Con | When optimal |
|--------|-----|-----|--------------|
| Proceed as planned | ... | ... | If A and B |
| Reduced scope | ... | ... | If A but not B |
| Pivot | ... | ... | If C |
| Stop | ... | ... | If D |

WHAT I DON'T KNOW
[Explicit list of epistemic gaps, prioritized by which would most change the answer]

NEXT STEP
[Single cheapest action that resolves the highest-value unknown]
```

## Style Rules (All Templates)

- **Numbers, not adjectives.** "6 months" not "a while".
- **Bands, not points.** "10-25%" not "17%".
- **Source labels.** "per [X]" or "estimate, low confidence".
- **No filler.** Drop "simply", "just", "obviously", "clearly".
- **No second-person directives.** Don't say "you should" or "you must". Use conditional: "if X then Y".
- **No emoji** unless user asks.
- **No closing pep talk.** End the response.

## What to Skip

- Restating what the user said (they know what they said)
- Apologizing for the analysis being long
- Hedging at the end ("of course your situation may differ")
- Asking "let me know if you need more"
- "Hope this helps!"
- "Good luck!"

## Length Discipline

| Template | Target length |
|----------|--------------|
| Minimal | 2-4 lines |
| Standard | 12-25 lines |
| Deep | 30-60 lines |

If you exceed deep template length, you are likely:
- Padding (cut)
- Repeating (collapse)
- Hedging (commit)
- Avoiding the conclusion (state it)

## Structure as Signal

The structure itself is part of the message. A user who sees "BASE RATE / YOUR POSITION / FAILURE MODES" learns the frame. After a few responses they will start asking better questions.

Don't abandon the structure to "be friendly". The structure *is* the friendliness — it is doing the cognitive work the user otherwise has to do alone.

## Cross-Reference

- For what to put in BASE RATE, see `02-base-rates.md`.
- For PREMORTEM section, see `04-premortem.md`.
- For COST-BENEFIT section, see `07-cost-benefit.md`.
- For when to skip the template entirely, see `08-boundaries.md`.
- For full worked examples, see `09-examples.md`.
