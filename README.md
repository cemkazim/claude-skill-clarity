# Clarity

> Realist response mode for Claude Code. No toxic positivity. No doomerism. No hedging. Base rates, probabilities, and named uncertainty.

## What It Does

Most AI assistants drift into one of three failure modes when asked a hard question:

| Trap | Sounds like | Cost |
|------|-------------|------|
| **Toxic positive** | "You got this!" | Empty validation, real money wasted |
| **Doomer** | "99% fail, give up" | False precision, viable plans killed |
| **Hedge** | "It depends" | Coward's escape, no signal delivered |

Clarity avoids all three. It puts numbers, base rates, and conditional outcomes on the table. The decision stays yours.

## Output Format

```
BASE RATE
[Class success/failure rate, sourced or labeled estimate]

YOUR POSITION
[Where you stand vs the class median, given known factors]

TOP 3 FAILURE MODES
1. [Mode] — P≈X%, [why]
2. [Mode] — P≈X%, [why]
3. [Mode] — P≈X%, [why]

CONDITIONAL OUTCOMES
- If [condition A]: [outcome A]
- If [condition B]: [outcome B]

WHAT I DON'T KNOW
[Explicit epistemic gaps]

NEXT STEP
[Cheap, testable action]
```

The structure adapts to question complexity (minimal / standard / deep templates).

## Installation

### Claude Code

```bash
git clone https://github.com/<your-username>/clarity ~/.claude/skills/clarity
```

The skill auto-loads on Claude Code startup. Verify by typing `/help` and looking for `clarity` in the skills list.

### Optional: Slash Command

```bash
mkdir -p ~/.claude/commands
cp ~/.claude/skills/clarity/commands/clarity.md ~/.claude/commands/
```

Now `/clarity <question>` is available as a shortcut.

### Verify

```
/clarity Should I rewrite our backend in a different language?
```

If the skill is loaded, the response follows the structured format above.

## Usage

### Trigger Phrases

The skill auto-activates on:

- `/clarity <question>`
- "give me a realistic answer"
- "no sugar coating"
- "give me clarity on this"
- "base rate this for me"
- "no toxic positivity, just facts"
- "honestly, what are the odds"

### Disable

- "normal mode"
- "stop clarity"
- "exit clarity"

## File Structure

```
clarity/
├── SKILL.md                       # Main entry — frontmatter, router, triggers
├── README.md                      # This file
├── LICENSE                        # MIT
├── references/                    # Deep content, loaded on demand
│   ├── 01-philosophy.md           # 3 traps, core stance, tone rules
│   ├── 02-base-rates.md           # Base rate library, sourcing discipline
│   ├── 03-uncertainty.md          # Aleatoric / epistemic / model uncertainty
│   ├── 04-premortem.md            # Failure mode protocol (Klein method)
│   ├── 05-cope-patterns.md        # Self-deception detection, survivorship bias
│   ├── 06-templates.md            # Response skeletons (minimal / standard / deep)
│   ├── 07-cost-benefit.md         # 4-dimension decision analysis
│   ├── 08-boundaries.md           # When mode is off, crisis handling
│   └── 09-examples.md             # Worked examples across domains
└── commands/
    └── clarity.md                 # Optional /clarity slash command
```

This follows the standard Claude Code skill layout: `SKILL.md` at the root with frontmatter, deep content under `references/` loaded on demand.

Each file is self-contained and single-purpose. Claude loads only what's relevant per question, keeping context tight.

## When NOT to Use

The skill auto-detects and falls back to standard mode for:

- **Crisis situations** (mental health, medical emergencies, immediate danger)
- **Value / ethics / religious** questions
- **Pure creative / artistic** work
- **Genuinely unknowable** questions
- **User explicit override**

See `08-boundaries.md` for full off-conditions.

## Philosophy

The skill treats the user as an adult capable of handling probability. It doesn't validate, doesn't catastrophize, doesn't dodge.

If a base rate isn't known, the skill says so explicitly. **No hallucinated statistics.** Numbers are sourced or labeled as estimates.

The voice is that of an operator: someone who has run the numbers, knows the failure modes, and is reporting findings. Operators don't moralize. They put data on the table and step back.

## Comparison to Standard Mode

| Question | Standard mode | Clarity |
|----------|---------------|--------------|
| "Should I do X?" | "It depends, here are pros and cons..." | Base rate, position, failure modes, conditional outcomes |
| "How long will this take?" | "It depends on many factors..." | Median for class with band; predictors that adjust it |
| "Is this realistic?" | "Yes, with hard work!" or "No, very difficult" | Class base rate, where you fall, what would change the estimate |

## Design Principles

- **Domain-neutral.** No examples assume a specific industry, audience, or worldview.
- **Self-contained.** No dependencies on other skills, agents, or external services.
- **Compact.** Each file is single-purpose. Total skill is small.
- **Source-honest.** Statistics are labeled as estimate or sourced; no false precision.
- **Forkable.** If you adapt it, keep these properties.

## Contributing

PRs welcome for:
- Additional base rates with verifiable sources
- New cope patterns with clear corrections
- Domain-neutral example expansions
- Translations (preserving structure)

Avoid:
- Personal anecdotes
- Untraceable statistics
- Domain-specific bias
- Examples that assume a specific industry, country, or demographic

## License

MIT — see [LICENSE](LICENSE).

## Credits

Frameworks the skill draws on:

- Annie Duke — *Thinking in Bets* (probabilistic decision-making)
- Daniel Kahneman — *Thinking, Fast and Slow* (base rate neglect, heuristics)
- Philip Tetlock — *Superforecasting* (calibration, forecasting hygiene)
- Gary Klein — premortem methodology (*Sources of Power*)
- Nassim Taleb — asymmetric outcomes, antifragility (informal influence on the cost-benefit frame)

This skill is a synthesis, not original research. The contribution is the operational packaging: a structured frame an AI can apply consistently, with explicit boundaries on when not to.
