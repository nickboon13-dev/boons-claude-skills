# Boons skills for Claude

Small, free [Claude Code skills](https://docs.claude.com/en/docs/claude-code/skills) from [boons.design](https://boons.design), the studio of Nick Boon, an independent designer in Rotterdam. Each skill does one job, is a single plain-text `SKILL.md`, and says in its description when Claude should use it and when not.

## Who it is for

Designers and front-end builders who work with Claude Code on websites and templates and want repeatable checks and briefs, for example "check this page at phone width before a client sees it" or "audit the animation on this page". Nothing here is a framework or a build step: you copy a folder and Claude reads it.

## The skills

| Skill | What it does |
|---|---|
| [`ai-page-check`](skills/ai-page-check/SKILL.md) | Checks one built static HTML page at 320 px width before a client sees it: horizontal overflow (also with a very long heading or a missing image), keyboard focus rings, and the font that actually renders. Needs headless Chrome. |
| [`design-rules-starter`](skills/design-rules-starter/SKILL.md) | Writes one short `DESIGN-RULES.md` (never rules, real token names, at most 8 components) and lists every raw colour, size, radius, shadow and motion value that bypasses the tokens. Needs a shell with `grep`. |
| [`five-line-brief`](skills/five-line-brief/SKILL.md) | Writes a five-line brief and a short decision sheet before any page code, then runs a swap test and a squint test on the built page. |
| [`motion-budget`](skills/motion-budget/SKILL.md) | Audits the animation on one static HTML/CSS page against a budget of 25% of its sections and writes a `plan.md` with a ready reduced-motion CSS block. Edits nothing else. |
| [`one-skill-test`](skills/one-skill-test/SKILL.md) | Tests one design skill on a small page by screenshotting before and after, then says keep, drop or unsure. Needs headless Chrome. |
| [`skill-clash-check`](skills/skill-clash-check/SKILL.md) | Finds rules in your installed skills (and your project rules file) that contradict each other and proposes which one wins. |
| [`skill-reader`](skills/skill-reader/SKILL.md) | Reads a downloaded skill folder for risky instructions (commands, network calls, hidden steps) before you install it and ends with KEEP GOING or STOP. |
| [`spacing-audit`](skills/spacing-audit/SKILL.md) | Counts every spacing value and font size on one static page and writes a `spacing-plan.md` that snaps them to one scale. Edits no code until you confirm. |
| [`taste-to-skill`](skills/taste-to-skill/SKILL.md) | Interviews you about what you refuse to ship and turns the answers into one short, testable skill, shown in chat. |
| [`template-brief`](skills/template-brief/SKILL.md) | Turns a template's layer export (JSON or a pasted list) into a `brief.md` with proposed layer names and variables, so a buyer or an AI can edit the template. |

## Install

You need [Claude Code](https://claude.com/claude-code). Pick the skills you want and copy their folders:

```bash
git clone https://github.com/nickboon13-dev/boons-claude-skills.git
cp -R boons-claude-skills/skills/ai-page-check ~/.claude/skills/
```

- `~/.claude/skills/<name>/SKILL.md` makes a skill available in all your projects.
- `.claude/skills/<name>/SKILL.md` inside a project makes it available in that project only.

Start a new Claude Code session so it loads the skill. You can then ask for the job in plain words ("check this page at phone width") or call the skill by its name.

## Read before you install

A skill is instructions that Claude follows, some of them run shell commands. Read a skill before you use it; each one here is one short file. `skill-reader` (above) does that reading for any skill you download; [`examples/`](examples/README.md) has a small fixture skill with risky lines and the output a correct run should give, so you can see it work before you trust it.

## Status

First versions, maintained by one person. Each skill was tested with Claude on a small self-made test site and rewritten after that feedback; they have not been tested widely. `five-line-brief` and `spacing-audit` are newer and have not had that test round yet. See [CONTRIBUTING.md](CONTRIBUTING.md); issues and suggestions are welcome in the [issue tracker](https://github.com/nickboon13-dev/boons-claude-skills/issues).

## Licence

[MIT](LICENSE), © 2026 Nick Boon (Boons.design). Use, change and share freely; keep the licence notice.
