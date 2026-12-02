# Boons skills for Claude

Small, free skills from [boons.design](https://boons.design), each written for one job and tied to an article on X.

## Use one
Copy a folder from `skills/` into `~/.claude/skills/` (all projects) or `.claude/skills/` in your project. Claude loads it in a new session.

| Skill | What it does |
|---|---|
| [`ai-page-check`](skills/ai-page-check/SKILL.md) | Checks an AI-built page before a client sees it: awkward content, 360 px width, keyboard, fonts. |
| [`design-rules-starter`](skills/design-rules-starter/SKILL.md) | Starts a short design rules file (never list, tokens, components); points to existing docs instead of copying them. |
| [`motion-budget`](skills/motion-budget/SKILL.md) | Audits motion, sets one easing and an effect budget, outputs a plan table. |
| [`one-skill-test`](skills/one-skill-test/SKILL.md) | Tests one new skill: same page before and after, side by side, keep or drop. |
| [`skill-clash-check`](skills/skill-clash-check/SKILL.md) | Finds rules in installed skills that contradict each other and proposes who wins. |
| [`skill-reader`](skills/skill-reader/SKILL.md) | Reads another skill and its scripts before you trust it; output is a hit table. |
| [`taste-to-skill`](skills/taste-to-skill/SKILL.md) | Interviews you about what you refuse and writes one short skill from the answers. |
| [`template-brief`](skills/template-brief/SKILL.md) | Writes a template brief an AI can follow (names, variables, verified rules). Needs layer access. |

These are first versions, tested once each by a fresh Claude on a real case and rewritten from that feedback. Tell me what is missing.

Read a skill before you install it. Each one is a single plain-text file.
