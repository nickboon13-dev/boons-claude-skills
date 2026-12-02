---
name: skill-clash-check
description: "Finds rules in installed skills that contradict each other and proposes which one wins. Use when pages look inconsistent after adding skills, or when two skills seem to disagree. Not for reviewing a single skill."
---

# Skill clash check

1. **Collect.** List skills from this session's skill list (or `ListSkills`). Rules files to read: `CLAUDE.md`, `docs/design-system.md`, a tokens file. If no rules file exists, say so and skip step 5.
2. **Compare** only numeric or imperative rules (a duration, a size, "never X", "always Y"). Quote both lines word for word.
3. **Scope check.** If a skill's own header limits its scope (for example "Framer templates"), it does not clash outside that scope.
4. **Tiers.** Mine = my tokens and any skill with a house-rules header. Public = everything else. Order: my tokens and never list first, my own skills second, public skills last (they suggest, they do not overrule).
5. **Write the order** into the project rules file and show it to me for a yes before saving.

## Output
A table of real clashes:
`# | Rule A (skill, quote) | Rule B (skill, quote) | What the page does now | Winner`
Then a separate list "Agree" for pairs that do not conflict. Do not invent clashes.

A skill that misquotes another skill is a clash too: quote the source line.
