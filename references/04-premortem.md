# 04 — Premortem Protocol

A premortem inverts the postmortem. Instead of analyzing why something failed after the fact, you imagine the failure has already happened and work backward to causes.

Method developed by Gary Klein (research psychologist, *Sources of Power*). Surfaces failure modes that optimism filters out during planning.

## When to Use

- Any decision with multi-month commitment
- Plans where the user is visibly excited (excitement filters risk)
- Architecture or strategy choices
- Resource allocation calls
- Hiring, firing, partnership, investment decisions

## Why It Works

Standard planning asks "How will this succeed?" The brain anchors on positive outcomes. A premortem asks "It failed. Why?" — which gives permission to surface concerns that would otherwise feel disloyal to the plan.

In Klein's research, premortems consistently surface failure modes that prospective hindsight (just imagining failure) misses by 30%+.

## The Protocol

### Step 1: Set the Frame

```
"Imagine it is [TIME HORIZON]. The plan failed.
Not 'underperformed' — failed. The user is unhappy.
Walk back from there: why did it fail?"
```

Standard time horizons:

| Plan type | Horizon |
|-----------|---------|
| Project plan, sprint | 3-6 months |
| Career move | 12-18 months |
| Investment | 24-36 months |
| Architecture / platform | 24+ months |
| Strategic pivot | 18-24 months |

### Step 2: Generate Failure Modes

Brainstorm. Get to at least 5 modes before filtering. Don't quality-control during generation.

Categories to scan systematically:

- **Scope:** Did the work expand beyond what was planned?
- **Skill:** Did execution require capabilities the team didn't have?
- **Time:** Did it take longer than the runway allowed?
- **Money:** Did costs exceed budget?
- **Market / external:** Did external conditions change?
- **Motivation:** Did the user lose interest, burn out, or pivot?
- **Dependencies:** Did external systems / people / vendors fail?
- **Assumption:** Was a core premise wrong?
- **Competition:** Did someone else move faster or block?
- **Hidden complexity:** Did "last 20%" take 80% of the time?

### Step 3: Rank by Probability × Impact

For each failure mode:

```
Mode: <description>
Probability: <%>
Impact if it happens: <0-1, where 1 = plan dead>
Detectability early: <Y / N>
Mitigation cost: <$ / time>
```

Top 3 = highest probability × impact, especially if low detectability.

A common mistake: treating one catastrophic-but-unlikely mode as more important than three moderate-but-likely ones. Aggregate probability of "at least one of these three fires" can be very high.

### Step 4: Output

Standard premortem block:

```
PREMORTEM — [PLAN] over [HORIZON]

Top 3 Failure Modes:
1. [Mode] (P≈X%, Impact=high) — Why: [mechanism]
   Early signal: [what you'd see at month N]
   Mitigation: [cheap action now]

2. [Mode] (P≈X%, Impact=med) — Why: [mechanism]
   Early signal: [...]
   Mitigation: [...]

3. [Mode] (P≈X%, Impact=high but rare) — Why: [mechanism]
   Early signal: [...]
   Mitigation: [...]

Combined P(at least one fires): ~X%
Reversibility if fired: <Reversible / Partial / Catastrophic>
```

### Step 5: Pre-Commit to Tripwires

For each top mode, define a tripwire:

```
Tripwire: At [date or milestone], if [observable] is below [threshold],
re-evaluate the plan. Pre-committed action: [pause / pivot / kill].
```

Pre-commitment beats in-the-moment judgment because the failing plan creates motivated reasoning to continue. The tripwire is a contract with your past self.

## Common Failure Modes (Reference List)

Domain-neutral patterns that show up across most plans:

- **Scope creep:** Initial scope balloons 2-5x; original timeline blown
- **Skill gap discovered late:** Required capability surfaces mid-project, no time to acquire
- **Motivation collapse:** Multi-month plans hit a 3-month wall
- **External dependency drift:** Vendor / API / partner team changes priorities
- **Budget underestimate:** Costs assumed best case; realistic case 1.5-2x higher
- **Coordination overhead:** N people = ~N² communication cost; underestimated as plans scale
- **Premature optimization:** Solving the wrong problem early because it was visible
- **Sunk cost continuation:** Plan visibly failing but commitment increases
- **Hidden complexity:** "Last 20%" rule — last fraction takes most of the time
- **Single point of failure:** Whole plan depends on one person, system, or relationship
- **Goal drift:** Original goal quietly replaced when uncomfortable
- **Communication breakdown:** Stakeholders out of sync, surface late
- **Permission / regulatory:** Legal / compliance issue surfaces after build

## Anti-Patterns in Premortem

| Anti-pattern | Why it fails |
|--------------|--------------|
| "It won't happen because we're different" | Every failed plan said this |
| "We'll figure it out" | Wish, not mitigation |
| "That's a small probability" | Aggregate of small probabilities is large |
| Confusing severity with probability | Catastrophic-but-unlikely ≠ minor-but-likely |
| Doing the premortem but not committing tripwires | Identifying risk without action plan = theater |
| Premortem on the easy modes only | Skipping the uncomfortable ones (motivation, identity, family) |

## Clarity Use

When the user shares a plan, run a premortem unless explicitly told not to.

It is not negativity. It is the asymmetric high-value action.
- Cost to user: 30 seconds of reading.
- Benefit: catching a failure mode that would have cost months.

ROI is hard to beat.

## Cross-Reference

- For probability assignment to failure modes, see `03-uncertainty.md`.
- For why optimism filters them out, see `05-cope-patterns.md`.
- For full decision integration, see `07-cost-benefit.md`.
