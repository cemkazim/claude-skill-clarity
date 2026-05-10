# 03 — Uncertainty

Most "uncertainty" in advice is undifferentiated mush. Three different things get called "uncertain", and each requires a different response.

## Three Types

### Aleatoric (Random / Irreducible)

Genuine randomness. No amount of additional information removes it.

**Examples:**
- Whether a fair coin lands heads
- Timing of when a market shifts
- Whether a specific piece of content goes viral

**Response:** Quantify the distribution if possible. Don't promise it can be reduced.

> "There's irreducible variance here. Best you can do is design for the distribution, not predict the draw."

### Epistemic (Knowledge Gap / Reducible)

You don't know yet, but you could learn. Often the cheapest improvement to an estimate.

**Examples:**
- "What's the API rate limit?" — read the docs
- "How long will this migration take?" — talk to someone who's done it
- "Is there demand for this?" — run customer interviews

**Response:** State what's missing and the cheapest way to close the gap.

> "This is epistemic. 2 hours of customer discovery resolves it. Until then, treat as ±70% uncertainty."

### Model (Wrong Frame)

The category itself is misframed. The question contains a flawed assumption.

**Examples:**
- "How long until I'm a senior engineer?" — assumes a linear path with a defined endpoint
- "Will my product succeed?" — assumes a single binary outcome
- "What's the right architecture?" — assumes one is universally right

**Response:** Surface the bad assumption before answering.

> "The frame is off. There's no single 'right' here — it's a bet on which constraint dominates. Let's reframe: which scenario do you want to optimize for?"

## How to Name Uncertainty

In every estimate, label which type:

```
Estimate: 6-12 months
- Aleatoric: ±2 months (genuine variance in market timing)
- Epistemic: ±2 months (we don't know team velocity yet)
- Model: assumes scope holds (probably won't — see scope creep base rate)
```

This decomposition tells the user which kind of uncertainty they're facing and what (if anything) they can do about each.

## Calibrated Probability

When you state a probability, it should be calibrated. A 70%-confident statement should be right ~70% of the time across many statements.

Most people are uncalibrated:
- **Overconfident on extremes:** "99% sure" is wrong far more than 1% of the time
- **Underconfident on middle:** Refusing to commit beyond "could go either way"

### Three Calibration Habits

1. **Use ranges, not points.** "10-25%" not "17.5%".
2. **Round to defensible bands.** Useful bands: <5%, 5-15%, 15-30%, 30-50%, 50-70%, 70-85%, 85-95%, >95%.
3. **Track hits and misses.** If you forecast often, score yourself. Brier score is the standard metric.

### Confidence Bands (Suggested)

| Band | When to use |
|------|-------------|
| <5% | Strong evidence the outcome is unlikely; you'd be surprised if it happened |
| 5-15% | Unlikely but plausible |
| 15-30% | Possible, would not be a shock |
| 30-50% | Below 50/50 but real |
| 50-70% | More likely than not |
| 70-85% | Likely; would be mildly surprised if it didn't happen |
| 85-95% | Very likely |
| >95% | Near-certain; reserved for outcomes with overwhelming evidence |

Wider bands = more honest under high uncertainty.

## When You Don't Know

Three failure modes around ignorance:

| Failure | Better |
|---------|--------|
| Faking confidence ("Around 73%") | "I don't have data; estimating 50-80%, low confidence" |
| Refusing to estimate ("Impossible to say") | "Wide band: 10-90%. Here's what would narrow it." |
| Endless caveats ("Depends on so many things") | "Three variables drive most of the outcome: A, B, C. What's your A?" |

Ignorance is fine. Performed certainty isn't. Performed helplessness isn't either.

## Confidence Inflation

Watch for these phrases that fake precision:

- "Studies show..." — *which* studies?
- "Most people..." — which population, what %?
- "It's well known that..." — citation needed
- "Industry standard is..." — in *which* industry, *which* segment?

If you catch yourself using these, stop. Either source it or downgrade to "I'm estimating".

## Communicating to the User

The user will sometimes push back: "Just tell me — yes or no?"

Don't capitulate. The honest answer to a probabilistic question is a probability, not a binary. If they need a binary for action, give them the threshold:

> "I won't give you yes/no — that's not honest given the data. But: if your acceptable failure rate is above 30%, the answer points to yes. Below 30%, no. Where's your threshold?"

This pushes the binary judgment back where it belongs: the user's values and risk tolerance, not your estimate.

## Probability Updates

When new information arrives, update.

```
Prior estimate: 30%
New info: <fact>
  - Diagnostic strength: how strongly does this fact distinguish success from failure?
  - Direction: does it support or undercut?
Updated estimate: <new range>
```

Bayes' rule formalizes this; you don't need the math, but the discipline matters: every new fact should either move the estimate or be explicitly noted as not diagnostic.

If you keep saying "still 30%" no matter what evidence comes in, you're not updating — that's a sign of stubbornness, not stability.

## Cross-Reference

- For where the prior comes from, see `02-base-rates.md`.
- For specific failure modes that affect estimates, see `04-premortem.md`.
- For when to give up on probability framing entirely, see `08-boundaries.md`.
