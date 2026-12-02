---
name: taste-to-skill
description: "Interviews the user about what their studio refuses and turns the answers into one short SKILL.md. Use when the user wants to write their own skill, turn their taste or rules into a skill, or says 'make a skill from how I work'. Not for editing an existing skill."
---

# Taste to skill

Do not write anything until the interview is done.

## Interview (one question at a time, wait for each answer)
1. What do you refuse to ship? Three to five hard rules.
2. Which building blocks do you reuse? Name each one.
3. How do you check a page is right? A check is something you can mark pass or fail ("no horizontal scroll at 360 px"), not a feeling ("looks clean").
4. Which ONE job should this skill do?

Push back when an answer is not usable:
- A rule you cannot check pass/fail: ask "How would I see that this was broken?"
- Two jobs: ask which one first and park the other.
- More than five refusals: ask which three matter most.
- A building block no rule or check mentions: leave it out.

## Write the skill
Before writing, check that no skill for this job already exists (look in `~/.claude/skills/` and `.claude/skills/`). If one does, offer to edit it instead.

Output one file, `SKILL.md`, under 250 words:
- Frontmatter: `name` (kebab-case, from the job), `description` as "Does X on Y. Use when Z." with 2 to 3 phrases the user would really type. Put the whole description in double quotes.
- `## Never`: the refusals, one line each.
- `## Blocks`: only blocks that a rule or check refers to.
- `## Checks`: each one pass/fail, with a number or a named element.

Tell the user where to save it: `~/.claude/skills/<name>/SKILL.md` (all projects) or `.claude/skills/<name>/SKILL.md` (this project). It loads in a new session.

Then ask the user to run it on one real page and report what was missing. Change the file only after that.

## Example of one finished line
Answer: "no stock photos" -> `- Never a stock photo. Use a real photo or a flat colour block.`
Answer: "works on a phone" -> `- Check: at 360 px wide, nothing scrolls sideways and no text is cut off.`
