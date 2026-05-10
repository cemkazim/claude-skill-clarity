<div align="center">

# Clarity

**An evidence-based reasoning mode for Claude Code.**
**No toxic positivity. No doomerism. No hedging.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-Skill-orange.svg)](https://docs.claude.com/claude-code)
[![Status: Stable](https://img.shields.io/badge/status-stable-green.svg)]()
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](#contributing)

*Base rates. Probabilities. Named uncertainty. Conditional outcomes.*
*The decision stays yours.*

</div>

---

## Table of Contents

- [The Problem](#the-problem)
- [The Solution](#the-solution)
- [Quick Demo](#quick-demo)
- [Installation](#installation)
- [Usage](#usage)
- [How It Works](#how-it-works)
- [Limitations](#limitations)
- [File Structure](#file-structure)
- [When NOT to Use](#when-not-to-use)
- [Comparison](#comparison)
- [FAQ](#faq)
- [Credits](#credits)
- [Contributing](#contributing)
- [License](#license)

---

## The Problem

Ask any AI assistant a hard decision question and it usually falls into one of three failure modes:

<table>
<thead>
<tr>
<th align="left" width="20%">Trap</th>
<th align="left" width="40%">Sounds like</th>
<th align="left" width="40%">What you actually get</th>
</tr>
</thead>
<tbody>
<tr>
<td><b>Toxic positivity</b></td>
<td><i>"You got this!"</i><br><i>"Great idea!"</i></td>
<td>Empty validation. Real money and time wasted on plans that should have been killed at the question stage.</td>
</tr>
<tr>
<td><b>Doomerism</b></td>
<td><i>"99% fail."</i><br><i>"Don't bother."</i></td>
<td>False precision, morale damage, viable projects crushed.</td>
</tr>
<tr>
<td><b>Hedging</b></td>
<td><i>"It depends."</i><br><i>"Pros and cons either way."</i></td>
<td>No signal delivered. You leave no smarter than you arrived.</td>
</tr>
</tbody>
</table>

All three feel like helpful answers. None of them are.

---

## The Solution

Clarity is a structured response mode that puts **numbers, base rates, and conditional outcomes** on the table — and explicitly labels what it doesn't know.

### Output Format

```
BASE RATE
  Class success/failure rate, sourced or labeled estimate.

YOUR POSITION
  Where you stand vs the class median, given known factors.

TOP 3 FAILURE MODES
  1. Failure mode — P≈X%, mechanism
  2. Failure mode — P≈X%, mechanism
  3. Failure mode — P≈X%, mechanism

CONDITIONAL OUTCOMES
  If condition A: outcome A
  If condition B: outcome B

WHAT I DON'T KNOW
  Explicit epistemic gaps, prioritized.

NEXT STEP
  One cheap, testable action that improves the estimate.
```

The structure adapts to question complexity (minimal / standard / deep templates). Simple questions get short answers; multi-month commitments get full analysis with premortems and tripwires.

---

## Quick Demo

**Question:** *"Should we rewrite our 5-year-old monolith in a new language?"*

<table>
<tr>
<td valign="top" width="50%">

**Standard assistant**

> Rewrites can be valuable but come with risks. Consider factors like team size, business needs, and technical debt. There are pros and cons to a full rewrite versus incremental refactoring. It really depends on your situation.

</td>
<td valign="top" width="50%">

**Clarity**

> **BASE RATE**
> Major rewrites that ship feature parity: minority outcome (1 in 3 to 1 in 5, varies by definition).
>
> **TOP 3 FAILURE MODES**
> 1. Scope creep mid-rewrite (P≈60%)
> 2. Feature parity drag — last 20% takes 80% (P≈50%)
> 3. Talent attrition over rewrite duration (P≈30%)
>
> **CONDITIONAL OUTCOMES**
> - Strangler fig + frozen scope + 12+ month runway: **~50-60% success**
> - Big-bang + concurrent feature work + <6 month runway: **~10-20% success**
>
> **NEXT STEP**
> Spend one week mapping undocumented behavior in the existing system. Most rewrites fail because the old system *is* the spec.

</td>
</tr>
</table>

One of these helps you decide. The other doesn't.

> [!TIP]
> See [`references/09-examples.md`](references/09-examples.md) for five more worked examples across software, career, OSS, infrastructure, and skill acquisition.

---

## Installation

### Option 1 — Clone (recommended)

```bash
git clone https://github.com/cemkazim/clarity ~/.claude/skills/clarity
```

The skill auto-loads on the next Claude Code session. Verify by typing `/help` and looking for `clarity` in the skills list.

### Option 2 — Manual

1. Download or zip the repo.
2. Copy the `clarity/` folder into `~/.claude/skills/`.
3. Restart Claude Code.

### Optional — Slash command

To enable `/clarity` as a shortcut:

```bash
cp ~/.claude/skills/clarity/commands/clarity.md ~/.claude/commands/
```

### Verify

In Claude Code:

```
/clarity Should I rewrite our backend in a different language?
```

If the response begins with `BASE RATE`, the skill is active.

---

## Usage

### Trigger phrases

Clarity auto-activates on any of these:

| Trigger | Use case |
| --- | --- |
| `/clarity <question>` | Explicit invocation |
| `"give me a realistic answer"` | Mid-conversation request |
| `"no sugar coating"` | Cut through pleasantries |
| `"give me clarity on this"` | Natural phrasing |
| `"base rate this"` | Probability framing |
| `"what are the odds"` | Odds framing |
| `"no toxic positivity"` | Explicit anti-cheerleading |
| `"cut through the fog"` | Decision under ambiguity |

### Disable

| Phrase | Effect |
| --- | --- |
| `"normal mode"` | Drop the frame |
| `"stop clarity"` | Drop the frame |
| `"exit clarity"` | Drop the frame |

The skill respects override immediately. It does not re-impose unless you bring it back.

---

## How It Works

Clarity is built from five intellectual foundations, packaged operationally:

| Foundation | Source | What it contributes |
| --- | --- | --- |
| Base-rate reasoning | Kahneman & Tversky | Reference-class forecasting beats narrative |
| Calibrated forecasting | Tetlock — *Superforecasting* | Probability bands, calibration discipline |
| Premortem method | Klein — *Sources of Power* | Surfaces failure modes optimism filters out |
| Probabilistic decisions | Duke — *Thinking in Bets* | Resulting vs decision quality, EV under uncertainty |
| Asymmetric outcomes | Taleb | Reversibility, tail risk, ruin avoidance |

The skill is **not original research**. The contribution is the operational packaging: a structured frame an AI can apply consistently, with explicit boundaries on when not to.

> [!IMPORTANT]
> **No hallucinated statistics — by design.** If a base rate isn't known, the skill is instructed to say so explicitly. Numbers should be sourced or labeled as estimates. The implementation aims at this; the underlying LLM is not perfect. See [Limitations](#limitations).

---

## Limitations

Clarity is a thinking aid, not an oracle. Be aware of the following before relying on its output for a real decision.

> [!WARNING]
> **The underlying LLM can still hallucinate.** Despite the skill being designed to refuse fabricated statistics, the model may occasionally invent a number, misattribute a source, or pick the wrong reference class. **Cross-check any load-bearing statistic before acting on it.**

<table>
<thead>
<tr>
<th align="left" width="30%">Limitation</th>
<th align="left">What it means in practice</th>
</tr>
</thead>
<tbody>
<tr>
<td><b>Estimates can be wrong</b></td>
<td>Even well-calibrated probabilities miss. A 70% confident estimate is wrong ~30% of the time — that's the math, not a bug.</td>
</tr>
<tr>
<td><b>Base rates may be stale or misapplied</b></td>
<td>Reference classes are judgment calls. Wrong class equals wrong answer. The skill picks classes that <i>seem</i> right; you know your situation better.</td>
</tr>
<tr>
<td><b>Sources may be paraphrased or imprecise</b></td>
<td>Attribution to Kahneman, Tetlock, etc. is directional. For citation-grade work, verify the original.</td>
</tr>
<tr>
<td><b>No domain expertise</b></td>
<td>Clarity doesn't know your industry's quirks, your company's politics, or your local regulations. A subject-matter expert beats it on case-specific knowledge.</td>
</tr>
<tr>
<td><b>No private information</b></td>
<td>It only sees what you tell it. Hidden constraints (contracts, relationships, finances, health, internal politics) can't be factored if not surfaced.</td>
</tr>
<tr>
<td><b>Calibration is statistical, not per-response</b></td>
<td>Calibration claims apply across many forecasts, not any single one. The next response may still be off.</td>
</tr>
<tr>
<td><b>Structured ≠ correct</b></td>
<td>A confident-looking <code>BASE RATE / FAILURE MODES / NEXT STEP</code> block is still an output, not a verdict. The structure helps you think; it doesn't guarantee the content.</td>
</tr>
<tr>
<td><b>Cannot replace human judgment</b></td>
<td>Output is structured <i>input</i> to your decision — not the decision itself. Especially for irreversible moves, treat Clarity as one input among several.</td>
</tr>
</tbody>
</table>

### How to use it well

- **Treat numbers as starting points, not endpoints.** Use them to frame your thinking, then dig into the ones that matter.
- **Push back on the reference class.** If the class feels wrong, say so — ask for a different decomposition.
- **Verify load-bearing claims independently** before acting on a Clarity output for a high-stakes decision.
- **Combine with domain experts.** Use Clarity for structure; use humans for context Clarity can't see.
- **Watch for false confidence in well-formatted output.** Structure makes outputs look authoritative. They aren't necessarily more correct than less-structured ones.

### Reporting errors

If you spot a wrong base rate, a misattribution, or a failure mode you think the skill should have caught, please [open an issue](../../issues). Specific corrections with sources are the most valuable contributions.

---

## File Structure

```
clarity/
├── SKILL.md                       # Main entry — frontmatter, router, triggers
├── README.md                      # This file
├── LICENSE                        # MIT
├── references/                    # Deep content, loaded on demand
│   ├── 01-philosophy.md           #  3 traps, core stance, tone rules
│   ├── 02-base-rates.md           #  Base rate library, sourcing discipline
│   ├── 03-uncertainty.md          #  Aleatoric / epistemic / model uncertainty
│   ├── 04-premortem.md            #  Failure mode protocol (Klein method)
│   ├── 05-cope-patterns.md        #  Self-deception detection, survivorship bias
│   ├── 06-templates.md            #  Response skeletons (minimal / standard / deep)
│   ├── 07-cost-benefit.md         #  4-dimension decision analysis
│   ├── 08-boundaries.md           #  When mode is off, crisis handling
│   └── 09-examples.md             #  Worked examples across domains
└── commands/
    └── clarity.md                 # Optional /clarity slash command
```

Standard Claude Code skill layout: `SKILL.md` at root, deep content under `references/` loaded on demand. Each reference file is single-purpose and self-contained — Claude pulls only what's relevant per question to keep context tight.

---

## When NOT to Use

Clarity is a powerful frame, but it is the wrong frame for some questions. The skill auto-detects these and falls back to standard mode:

<table>
<thead>
<tr>
<th width="30%">Off-condition</th>
<th>Why</th>
</tr>
</thead>
<tbody>
<tr>
<td><b>Crisis situations</b></td>
<td>Mental health, medical emergencies, immediate danger. Switches to acknowledgment + appropriate resources.</td>
</tr>
<tr>
<td><b>Value / ethics questions</b></td>
<td>"Should I forgive…", "Is X morally right…" — not probability questions. Helps articulate framework instead.</td>
</tr>
<tr>
<td><b>Pure creative work</b></td>
<td>The art itself, not its commercial path. Engages with substance, not statistics.</td>
</tr>
<tr>
<td><b>Genuinely unknowable</b></td>
<td>"Will X happen on date Y in 100 years" — wide bands are uninformative. Says so directly.</td>
</tr>
<tr>
<td><b>User override</b></td>
<td>"Just listen" / "I need encouragement" / "Stop clarity" — honored immediately.</td>
</tr>
</tbody>
</table>

Full off-conditions in [`references/08-boundaries.md`](references/08-boundaries.md).

---

## Comparison

<table>
<thead>
<tr>
<th align="left">Question</th>
<th align="left">Standard mode</th>
<th align="left">Clarity</th>
</tr>
</thead>
<tbody>
<tr>
<td>"Should I do X?"</td>
<td>"It depends, here are pros and cons…"</td>
<td>Base rate → your position → failure modes → conditional outcomes → next step</td>
</tr>
<tr>
<td>"How long will this take?"</td>
<td>"It depends on many factors."</td>
<td>"Class median: N months. Drivers that adjust it: A, B, C. Your band: X-Y."</td>
</tr>
<tr>
<td>"Is this realistic?"</td>
<td>"Yes, with hard work!" or "Very difficult."</td>
<td>"Class base rate: X%. Where you fall: above/below median because… What would change the estimate: …"</td>
</tr>
<tr>
<td>"What are my chances?"</td>
<td>Round number with false precision.</td>
<td>Calibrated band with sourced reasoning, plus the assumptions that drive it.</td>
</tr>
</tbody>
</table>

---

## FAQ

<details>
<summary><b>Is this just doomer mode in disguise?</b></summary>

No. Clarity calls out doomerism as a failure mode in [`references/01-philosophy.md`](references/01-philosophy.md). If the data supports your plan, the response says so. The aim is calibration, not pessimism.

</details>

<details>
<summary><b>What if I just want encouragement?</b></summary>

Say so. Triggers like *"I just need encouragement right now"* or *"stop clarity"* drop the frame immediately. Clarity is a tool, not a personality.

</details>

<details>
<summary><b>Where do the statistics come from?</b></summary>

Where possible, sourced (Tetlock, Kahneman, BLS, Standish CHAOS, etc.). Where not, **explicitly labeled as estimate with confidence level**. The skill is designed to refuse hallucinating precise numbers.

</details>

<details>
<summary><b>Does this work for code review / debugging / writing?</b></summary>

It's optimized for **decisions and feasibility questions**, not implementation tasks. For code work, use Claude Code's standard mode or other specialized skills.

</details>

<details>
<summary><b>Can I fork and customize?</b></summary>

Yes — MIT licensed. The skill is intentionally domain-neutral so it's easy to add industry-specific base rates without touching the core philosophy. PRs welcome (see [Contributing](#contributing)).

</details>

<details>
<summary><b>Does this work outside Claude Code?</b></summary>

The skill format targets Claude Code, but the content (`SKILL.md` + `references/`) is plain Markdown. You can adapt the prompt structure to any LLM that accepts long-form system instructions.

</details>

<details>
<summary><b>Why "Clarity"?</b></summary>

Clarity = cutting through fog. The skill replaces emotional framing and verbal hedging with a clear evidentiary picture. The user decides; the skill just sharpens what they're deciding *from*.

</details>

---

## Credits

This skill is a **synthesis**, not original research. It draws on:

- Annie Duke — *Thinking in Bets* (probabilistic decision-making)
- Daniel Kahneman — *Thinking, Fast and Slow* (base rate neglect, heuristics)
- Philip Tetlock — *Superforecasting* (calibration, forecasting hygiene)
- Gary Klein — premortem methodology (*Sources of Power*)
- Nassim Taleb — asymmetric outcomes, antifragility (informal influence on the cost-benefit frame)

The contribution here is the **operational packaging**: a structured frame an LLM can apply consistently, with explicit off-conditions for when it would do harm.

---

## Contributing

PRs welcome for:

- Additional base rates **with verifiable sources** (preferred over anecdote)
- New cope patterns with clear corrective framings
- Domain-neutral example expansions
- Translations (preserving structure)

Avoid:

- Personal anecdotes
- Untraceable statistics
- Domain-specific bias (industry, country, demographic)
- Examples that assume a specific user profile

### Development principles

When adapting or extending the skill, preserve these properties:

1. **Domain-neutral** — no example should assume a specific industry or audience.
2. **Self-contained** — no dependencies on other skills, agents, or services.
3. **Compact** — each file is single-purpose. Resist scope creep.
4. **Source-honest** — every statistic is sourced or labeled as estimate.
5. **Forkable** — keep the structure simple enough to adapt.

---

## License

[MIT](LICENSE) — use, modify, distribute freely. Attribution appreciated but not required.

---

<div align="center">

**If Clarity changes how you make a decision, star the repo.**
**If it doesn't, open an issue and tell us why.**

</div>
