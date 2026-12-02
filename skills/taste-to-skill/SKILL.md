---
name: taste-to-skill
description: "Interviews the user about what their studio refuses and turns the answers into one short SKILL.md, shown in chat. Use when the user says 'turn my taste into a skill', 'write my own skill' or 'make a skill from how I work'. Not for editing or reviewing an existing skill."
---

# Taste to skill

Do not draft the SKILL.md until the interview is done. Show the finished file in chat as one code block. Do not save it to disk unless the user asks.

## Interview (one question at a time, wait for each answer)
1. What do you refuse to ship? Three to five hard rules.
2. Which building blocks do you reuse? Name each one and say where it lives (file, library or page).
3. What pass/fail test shows each rule is kept? Example: "no horizontal scroll at 360 px". Not: "looks clean".
4. Which ONE job should this skill do?
5. Which tool runs those tests, and on what input (live URL, local file, screenshot)? With no tool, use browser devtools on a live URL or local file.

Push back when an answer is not usable:
- No pass/fail test: ask once, "How would I see that this was broken?"
- A vague number ("fast", "small"): ask once, "Which number would make you reject it?" If they dodge, use a default and label it "(default, assumed)": horizontal scroll 0 px at 360 px; text contrast 4.5:1; tap target 44 px; body text 16 px; Largest Contentful Paint 2.5 s. No default fits: drop the rule.
- Metrics like Largest Contentful Paint or layout shift need Lighthouse (`npx lighthouse <url> --only-categories=performance`) or the devtools Performance panel. If neither is available, drop the rule. Never write a test you cannot run.
- Two jobs: ask which one first and park the other.
- More than five rules: ask which five matter most.
- A building block no rule or test mentions: leave it out.
- Fewer than two rules survive: stop, write no file, ask the user to return with two testable rules.

After the interview, tell the user in one line which rules or blocks you dropped and why, and which defaults or assumptions you used.

## Write the skill
First list the folder names in `~/.claude/skills/` and `.claude/skills/`. A missing or empty folder counts as none. Ignore the words page, site, web, design, layout, skill, check, review, build. Read the description line of each folder whose name shares another word with the job. If a description names the same input and the same output, offer to edit that skill instead; otherwise continue. Say in one line which folders you compared.

Write the file to the scratchpad, run `wc -w` on it and shorten until it prints 250 or less. The count covers everything: frontmatter, H1, code lines. Give one file, `SKILL.md`:
- Frontmatter: `name` (kebab-case, 2 to 4 words describing the job, no studio or person name). `description` in double quotes as "Does X on Y. Use when the user says 'phrase one', 'phrase two'. Not for Z." Quote 2 to 3 phrases the user typed in the interview, verbatim.
- One H1: the job in plain words.
- `## Never`: the rules, one line each.
- `## Blocks`: one line per block as `- Name: where it lives`.
- `## Checks`: first line `Input: <what> in <tool>.` Then one pass/fail line per Never line, each with a number or a named element.

Body lines under the three `##` headings must not contain the words never or check, in any form (Checks, checked), any case. The frontmatter, the H1 and the three headings may.

Then tell the user where to save it: `~/.claude/skills/<name>/SKILL.md` (all projects) or `.claude/skills/<name>/SKILL.md` (this project). It loads in a new session. Ask them to run it on one real page and report what was missing. Change the file only after that.

## Example lines
Answer: "no stock photos" -> under `## Never`: `- Stock photo. Use a real photo or a flat colour block.`
Answer: "header and footer are shared" -> under `## Blocks`: `- Site header: components/Header.tsx`
Answer: "works on a phone" -> under `## Checks`: `- At 360 px wide, nothing scrolls sideways and no text is cut off.`
