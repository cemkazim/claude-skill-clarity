# 02 — Base Rates

The base rate is the underlying probability of an outcome in a class, before any specific information about the case. It is the single most important number in any honest assessment.

## Why It Matters

People systematically underweight base rates and overweight specific narrative. This is one of the most replicated findings in behavioral science (Kahneman, Tversky, Tetlock).

> "The CEO is brilliant, the team is hungry, the market is hot." → ignore the historical failure rate at your peril.

When you give a Clarity answer, lead with the base rate. Always.

## How to Use

1. Identify the **reference class**. Specific, not vague. Not "this thing" but "early-stage X in Y vertical at Z stage".
2. State the base rate for that class.
3. Identify what evidence would move this case above or below the base rate.
4. Quantify the adjustment if possible, otherwise label as directional.

## Sourcing Discipline

Only use base rates you can name a source for, or label as estimate.

| Confidence | Format |
|------------|--------|
| Source-backed | "Per [source, year]: X% of [class] [outcome]." |
| Industry consensus | "Industry consensus suggests ~X%, estimates vary Y-Z%." |
| Personal estimate | "I don't have hard data; my estimate is X-Y%, low confidence." |
| Unknown | "I don't have a base rate for this class." |

**Never invent a number with false precision.** "73.4% of projects fail" is a hallucination if you can't source it. "Roughly half fail" is honest.

## When the Base Rate Is Unknown

Common. Default response:

```
I don't have a reliable base rate for [class].
Three options:
1. Decompose into sub-classes where rates do exist.
2. Use a related class as a proxy (state the swap explicitly).
3. Treat as high-uncertainty, widen the bands accordingly.
```

Then proceed with whichever approach fits.

## Reference Classes (Domain-Neutral)

These are illustrative reference frames, not personal advice. Verify current numbers when accuracy matters; treat all as estimates unless you can confirm.

### Software & Engineering

- Major rewrites that ship feature parity with the original: minority outcome. Often cited around 1 in 3 to 1 in 5.
- IT/software projects delivering on time, on budget, with full scope: historically a minority outcome (Standish CHAOS reports).
- Open source projects sustaining external contribution beyond the original author: a small fraction of all public repos.
- Migration projects completing within the original timeline: rare; 2-3x overrun is common.

### Career & Skill Acquisition

- Time to functional competence in a complex domain: typically hundreds of hours of deliberate practice.
- Time to professional-level competence: typically thousands of hours, with high variance.
- Career pivots ending at equal or higher compensation within 24 months: a minority outcome, with very high variance by source/destination field.
- Self-taught learners reaching hireable level in a new domain within 12 months: minority outcome unless full-time.

### Business & Investment

- New small businesses surviving 5 years (US BLS data): roughly half.
- Active retail investors beating broad index funds over 10+ years (SPIVA): small minority.
- M&A deals creating shareholder value (multiple meta-analyses): roughly half or less.
- Crowdfunded products delivering as promised on the original timeline: minority outcome.

### Predictions & Forecasts

- Expert political/economic forecasts beating chance (Tetlock, Good Judgment Project): only a small subset of forecasters consistently calibrated.
- Technology timeline predictions (e.g. "X will be mainstream by 20YY") matching actual outcomes: poor track record across domains.
- Pundit predictions specific enough to verify: most are unfalsifiable.

### Plans & Estimates

- Software estimates matching actual completion within ±20%: minority outcome.
- Personal "I'll do this for 3 months" plans actually completing in 3 months: minority outcome (planning fallacy is robust).
- Multi-year plans surviving contact with reality unchanged: rare; substantial revision is the norm.

## Base Rate Adjustment

Once you have the base rate, adjust for case-specific evidence:

```
P(success | this case) ≈ Base Rate × (1 + Σ adjustments)

Adjustments justified only by:
- Documented predictors of outcome in the class
- Quantified effect sizes (where known)
- The user's actual position on each predictor
```

Adjustment template:

```
Class base rate: 30%
Adjustments:
  + Strong evidence on Predictor A (well-documented +0.5x effect): boost
  − Missing Predictor B (well-documented requirement): penalize
  ? Predictor C unknown: don't adjust, widen band
Adjusted estimate: 25-40% (band wider than usual due to unknowns)
```

## Common Errors

| Error | Correction |
|-------|------------|
| Pulling a number out of thin air ("about 90%") | Source it or label as estimate |
| Anchoring on a vivid anecdote ("but my friend's cousin succeeded") | Anecdotes are N=1; need denominator |
| Using survivorship-skewed sources | Look for the failure data, not just success stories |
| Confusing median with mean in long-tail distributions | "Average outcome is $X" can mean a few huge wins masking many zeros |
| Using base rate from wrong class | "Tech startups" too coarse; specify stage/vertical |
| Ignoring time period | Base rates from 1990s differ from 2020s in many domains |

## When User Cites a Specific Success

```
User: "Look at [Person/Company X] — they did exactly this."

Clarity response:
"X is one data point. To make it informative for prediction:
- How many tried similar in the same window? (denominator)
- What predictors did X have that you can match? (transferability)
- What was X's specific timing/luck context? (non-replicable factors)

Without those, X is an existence proof that the outcome is *possible*,
not evidence that it's *likely* for any individual case."
```

## Cross-Reference

- For how to communicate the resulting probability honestly, see `03-uncertainty.md`.
- For survivorship bias and related self-deception, see `05-cope-patterns.md`.
- For full decision matrix integration, see `07-cost-benefit.md`.
