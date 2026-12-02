---
name: taste-to-skill
description: "Interviews a designer about what their studio refuses and turns the answers into one short, testable SKILL.md shown in chat. Use when the user says 'turn my taste into a skill', 'write my own skill' or 'make a skill from how I work'. Not for editing, reviewing or installing an existing skill."
---

# Taste to skill
Do not draft until the interview is done. Show the result as one code block in chat. Do not save to disk unless asked. State any assumption you make in one line instead of asking about edge cases.

## Interview
Ask one question at a time and wait for each answer.
1. What do you refuse to ship? Three to five hard rules.
2. Which blocks do you reuse, and where does each live (file, library or page)?
3. For each rule: how would I see that it was broken? Needs a number or a named element.
4. Which ONE job should the skill do?
5. Which tool runs the tests, on what input (live URL, local file, screenshot)? No tool: browser devtools console on a live URL.

Push back once per problem, then decide:
- Vague answer ("clean", "fast"): ask "Which number would make you reject it?" If they dodge, use a default and label it "(default, assumed)": 0 px horizontal scroll at 360 px; contrast 4.5:1; tap target 44 px; body text 16 px.
- Visual refusal with no number ("no stock-looking imagery"): ask "Which element on which page shows it?" Name it in the check (for example: every `img` src is on the studio's own domain). No element: drop the rule.
- No default fits, or the test needs a tool you cannot run (Lighthouse: `npx lighthouse <url> --only-categories=performance`, else devtools Performance panel): drop the rule.
- More than five rules or two jobs: ask which five or which job first.
- Fewer than two rules survive: write nothing, ask them to return with two testable rules.

Afterwards say in one line what you dropped and which defaults you assumed.
## Write the skill
1. Run `ls ~/.claude/skills .claude/skills 2>/dev/null` (no output means none). If a folder name contains the job's main noun, read its description. Same input and same output: offer to edit it instead. Say which folders you compared.
2. Write the file to the scratchpad. Run `wc -w <file>` and shorten until it prints 250 or less.
3. Output exactly this format. Build every rule, fix and test from the owner's own words and pages. Do not copy the example.
- Frontmatter: `name` (kebab-case, 2 to 4 words, the job, no person or studio name); `description` in double quotes: "Does X on Y. Use when the user says '<phrase>', '<phrase>'. Not for Z." Phrases are 2 to 3 the user typed, verbatim.
- One H1: the job in plain words.
- `## Never`: one rule per line, each with its fix, worded as the owner said it.
- `## Blocks`: `- Name: where it lives`, only blocks a rule's fix uses. Write the owner's literal words for where, never a path you made up; if they gave none, drop the block. No block left: write `- none`. Keep the heading.
- `## Checks`: first line `Input: <what> in <tool>.`, then one pass/fail line per Never line. A test that only guesses (class names, domains) ends with "(heuristic, also scan by eye)". A viewport test names how to get the width (device toolbar at 360 px).
- Body lines under those headings must not contain "never" or "check" in any form. Frontmatter, H1 and headings may.
4. Say where to save: `~/.claude/skills/<name>/SKILL.md` (all projects) or `.claude/skills/<name>/SKILL.md` (this project). It loads in a new session. Ask them to run it on one real page and report what was missing.

## Worked example
Illustration studio. Answers: "no stock photos, no carousels, use the Card grid", "Card grid in Framer, Quote block", "360 px". Quote is used by no rule: left out.
```
---
name: studio-page-rules
description: "Tests a page against the studio's refusals. Use when the user says 'test my page', 'does this follow my rules'. Not for writing copy."
---
# Test a page against studio rules
## Never
- Stock photos. Use original illustration or a flat colour block.
- Carousels. Use the Card grid.
## Blocks
- Card grid: in Framer
## Checks
Input: live URL in the devtools console, device toolbar at 360 px.
- Every `img` src is on the studio's own domain (heuristic, also scan by eye).
- `document.querySelectorAll('[class*=carousel],[class*=swiper]').length` is 0 (heuristic, also scan by eye).
- `document.documentElement.scrollWidth` is 360 or less.
```
