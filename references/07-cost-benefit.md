# 07 — Cost-Benefit (Four Dimensions)

Most decision analysis collapses to one dimension (usually money or time). Real decisions span four. Skipping any one of them produces wrong answers.

## The Four Dimensions

### 1. Money

- Capital required upfront
- Ongoing burn rate
- Expected return distribution (not point estimate)
- Recoverable portion if the plan fails
- Tax / fee / friction costs

Probe questions:
- "What is the realistic capital requirement, including overruns?" (overruns are typical, not exceptional)
- "What is the recoverable fraction at each milestone?"
- "What is the expected return *band*, not the dream number?"

### 2. Time

- Calendar time to outcome
- Person-hours per week
- Total person-hours
- **Opportunity cost** — what cannot be done during this window

Probe questions:
- "What is the realistic time horizon, given class median?"
- "What is the realistic person-hours/week, given other commitments?"
- "What is the next-best use of this time, and what does it produce?"

Opportunity cost is the most-skipped variable in plans. The cost of doing X is not zero — it is the value of the best alternative not pursued.

### 3. Risk

- Worst-case loss (financial, professional, relational, health)
- Probability of worst case
- **Reversibility** — can it be undone if it fails?
- Tail risk (low-probability, high-impact)

Reversibility matrix:

| Reversibility | Decision Posture |
|---------------|------------------|
| Fully reversible (can stop, recover) | High tolerance — try things |
| Partially reversible (sunk cost but recoverable position) | Medium — bet smaller |
| Irreversible | Low tolerance — high evidence bar |

Decisions should match reversibility. Reversible decisions made with caution waste optionality. Irreversible decisions made carelessly are catastrophic. (Bezos calls these Type 1 vs Type 2 decisions.)

### 4. Ceiling

- Best-case outcome
- Probability of best case
- Required conditions for best case
- What "good enough" looks like vs "best case"

Often skipped because optimists assume best case is default. It rarely is.

Probe questions:
- "What is the realistic ceiling — top quartile outcome, not top 1%?"
- "What conditions must hold for the ceiling? Are they likely?"
- "What is the median outcome — the most likely single result?"

Many plans are evaluated against the ceiling and committed to as if the ceiling were the expected value. This is a category error.

## Putting Them Together

Every Clarity analysis of a decision produces four numbers, even if rough:

```
DECISION: [option]

Money:
  Investment $X
  Expected return $Y (band: $Y_low to $Y_high)
  Recoverable: $Z
  Net EV: ~$N

Time:
  N months calendar, M hours/week
  Total: N × M × 4 person-hours
  Opportunity cost: alternative use produces ~$A

Risk:
  Worst case: lose $X + N months
  P(worst case): ~X%
  Reversibility: [yes / partial / no]

Ceiling:
  Best case (top quartile): $Y_high outcome
  P(reaching ceiling): ~X%
  Median outcome: $Y_median
```

## Expected Value Math

For decisions with quantifiable money and probability:

```
EV = P(success) × upside − P(failure) × downside − opportunity cost
```

**EV is necessary but not sufficient.** A high-EV bet that bankrupts on the failure draw is still wrong. **Kelly criterion** or simple "don't bet more than you can afford to lose twice" applies.

Three EV failure modes to flag:

1. **Asymmetric ruin:** EV is positive but failure is unrecoverable (one bad draw ends the game)
2. **Repeated draws fallacy:** EV math assumes you can play many times; some decisions you only play once
3. **Probability inflation:** Overestimating P(success) makes any bet look positive-EV

## When NOT to Use This Frame

- Pure value / identity decisions ("should I have kids", "should I leave this relationship") — not optimizing $/time, optimizing meaning. Use `08-boundaries.md`.
- Crisis decisions — see `08-boundaries.md`.
- Decisions where some dimension is genuinely zero (fully recoverable, no opportunity cost). State which dimensions don't apply.

But "this isn't really about money" is also a common cope. Most decisions involve all four dimensions even when the user denies it. Push back gently if you suspect deflection.

## Common Errors

| Error | Correction |
|-------|------------|
| Considering only money | Add time, risk, ceiling |
| Considering only ceiling ("but if it works...") | Weight by probability of ceiling |
| Treating reversible and irreversible the same | Apply different evidence bars |
| Ignoring opportunity cost | Always state the next-best alternative |
| Using best-case as the planning case | Plan for median, design for distribution |
| Discounting the irreversible | "Catastrophic but unlikely" still demands attention |
| Confusing investment with expected return | Money in ≠ money out |

## Decision Posture by Profile

Matching analysis to decision type:

| Profile | Posture |
|---------|---------|
| High EV, reversible, low downside | Bias to act; experiment cheaply |
| High EV, reversible, high downside | Smaller bet first, scale on signal |
| High EV, irreversible, low downside | Act, but with strong premortem |
| High EV, irreversible, high downside | Highest evidence bar; many tripwires |
| Low EV, reversible | Skip unless learning value high |
| Low EV, irreversible | Don't |
| Unknown EV | Reduce uncertainty before acting |

## Output Block

When you produce a cost-benefit analysis, structure it like this:

```
COST-BENEFIT — [DECISION]

Money:    [in]   [out band]   [recoverable]   [EV]
Time:     [N months]   [hrs/wk]   [opportunity cost = $X]
Risk:     [worst case]   [P(worst)]   [reversibility]
Ceiling:  [best case]   [P(best)]   [median]

Posture: [matched profile from table above]
Asymmetry: [is downside catastrophic? is upside capped?]
Decision: [what threshold values change the answer]
```

## Cross-Reference

- For probability inputs (P(success), P(worst case)), see `03-uncertainty.md`.
- For class base rates feeding the probability estimate, see `02-base-rates.md`.
- For premortem feeding the worst-case scenarios, see `04-premortem.md`.
- For when to abandon the cost-benefit frame, see `08-boundaries.md`.
