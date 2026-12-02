---
name: skill-clash-check
description: "Finds rules in installed Claude skills that contradict each other or the project's own rules files, and proposes which one wins. Use when pages look inconsistent after adding skills, or when asked 'do these skills clash', 'which skill wins', 'check my skills for conflicts', 'why do two skills give different values'. Not for reviewing or improving a single skill, and not for checking a page against one skill."
---

# Skill clash check

Tools: Read (offset/limit), Bash (`ls`, `pwd`, `git rev-parse --show-toplevel`), Grep. If Grep is missing, use `grep -n` in Bash. If Read is missing, use `sed -n 'START,ENDp' FILE`. Return the report as text in the reply; write no file unless the user asks.

## Steps

1. **Collect.**
   - Skills: read each named skill's `SKILL.md` and every file it links, from `~/.claude/skills/<name>/` (or the path the user gives). A file is linked if SKILL.md or another read file names its relative path, in a Markdown link or in prose. Files in the folder that nothing names are not read; list them on the Scope line. No skills named: use every folder in `~/.claude/skills`. Read whole files, paging with offset/limit above 2000 lines. Never rely on descriptions alone.
   - Rules files: look for `CLAUDE.md`, `docs/design-system.md` and a tokens file (`tokens.css` or similar) in `pwd` and in the git root. If `pwd` is not in a git repo, check `pwd` only. If no file exists, the Scope line says "rules files: none found".
2. **Compare.** A clash is two rules (imperative lines, not code samples or examples) that set different values or opposite directions (always/never) for the SAME property or behaviour (same easing slot, duration slot, property list, output format). List each skill's rules per topic (easing, duration, stagger, scale, blur, allowed properties, colour, hover, reduced motion, output format), then compare inside a topic only. Decision rules:
   - Value of one rule lies inside the other's range (blur <= 4px vs under 20px): not a clash; write it under Agree as "(stricter: X)".
   - Ranges overlap partly (0.16-0.4s vs under 300ms): not a clash; Agree as "(partial overlap)".
   - One side is only an example or sample value (`scale(1.05)` in a code block): not a clash; Agree as "(example only)".
   - A loosely related pair (box-shadow transition vs "transform/opacity only") is a clash only if one rule names the other's property.
   Quote both lines word for word, max 25 words, `file:line` (a span is `file:12-14`; a table cell: quote the cell text, write `|` as `\|`).
3. **Scope.** Scope = the project or page the user names. If none, write "scope: unknown" and treat all rules as in scope. A skill's own scope comes from its description and headers (Framer-only is narrower than Framer plus the studio's site). A line that redirects one topic elsewhere ("In Framer use Framer's own transitions") limits only that topic. If scope decides a winner, say so in the Winner cell.
4. **Tiers.** Tier 1 = the rules files and tokens from step 1. Tier 2 = skills with a house-rules header or section, or whose description names the owner's studio or templates. Tier 3 = all other skills; they suggest, never overrule. Inside a tier the narrower scope wins; if equal, ask the user, or in a non-interactive run write "undecided" in Winner.
5. **Winner order.** Format: `1. rules files > 2. A > B > 3. C = D`, where `>` means wins over, `=` means undecided tie. If a rules file exists, show the proposed lines and wait for a yes before saving there. Otherwise, or in a non-interactive run, only print it in the report.
6. **Misquote check.** When a skill says it follows or quotes another skill ("rules from X", "per X"), find the source line in X. If the values differ, add a row: Rule A = the quote as written, Rule B = the source line, Winner = by steps 3-4 (not automatically the source), plus "(misquote)". Independent skills that merely differ are handled by step 2.

## Output

Fixed order, nothing else:

1. `Scope:` one line: scope, rules files found or "none found", skills read, unread files.
2. Table of clashes, highest visible impact first: `# | Rule A (skill, file:line, quote) | Rule B (skill, file:line, quote) | Page now | Winner`. Page now = what you read in a page or file the user gave; else "not checked (no page given)". Never invent it.
3. `Agree:` one line per same-topic pair that is compatible, with the tag from step 2.
4. `Unresolved references:` skill names (not file paths) that a read file delegates to or links but that are not installed. Missing linked files go on a separate `Missing files:` line.
5. `Winner order:` from step 5.

No clashes: write "No clashes found" and still give items 1, 3, 4. Do not invent clashes.

## Example

Input: "check framer-motion-principles against emil-design-eng". Scope: Framer templates.

Scope: Framer templates; rules files: none found; skills read: 2; unread files: none.

| # | Rule A | Rule B | Page now | Winner |
|---|---|---|---|---|
| 1 | framer-motion-principles SKILL.md:41 "hover 200ms ease-out" | emil-design-eng SKILL.md:88 "hover 150ms ease" | not checked (no page given) | framer-motion-principles (tier 2, Framer scope) |

Agree: blur <= 4px vs under 20px (stricter: 4px); both require reduced-motion fallbacks.
Unresolved references: better-motion (linked by better-ui, not installed).
Winner order: 1. rules files > 2. framer-motion-principles > emil-design-eng > 3. better-ui.
