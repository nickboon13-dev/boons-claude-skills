---
name: skill-clash-check
description: "Finds rules in installed Claude skills that contradict each other or the project's own rules file, and proposes which one wins. Use when pages look inconsistent after adding skills, or when asked 'do these skills clash', 'which skill wins', 'check my skills for conflicts', 'why do two skills give different values'. Not for reviewing or improving a single skill, and not for checking a page against one skill."
---

# Skill clash check

Tools: Read, Bash, Grep. Fallbacks: no Grep, use `grep -n FILE` in Bash; no Read, use `sed -n '1,400p' FILE`. Return the report as text; write no file unless asked. Where this skill is silent, state your assumption in one line on the Scope line and go on.

## Steps

1. **Collect skills.** Folders named by the user, else every folder in `~/.claude/skills/`. Run `ls DIR` first. Read each `SKILL.md` completely, plus every file it names by relative path (link or prose). Files nothing names are not read; list them as unread. Never judge from descriptions alone.
2. **Collect rules files.** Run `pwd`, then `git rev-parse --show-toplevel` (ignore the error outside a repo). Look in those folders for `CLAUDE.md`, `docs/design-system.md`, `tokens.css`. None found: Scope says "rules files: none found" and step 5 applies.
3. **Compare.** A clash = two imperative rules (not examples or code samples) that give different values, or always vs never, for the SAME property (radius, shadow, easing, duration, scale, colour, output format). Group rules per property, compare only inside a group.
   - One value inside the other's range, or ranges that overlap: not a clash; list under Agree as "(stricter: X)" or "(partial overlap)".
   - A sample value in a code block: not a clash; Agree "(example only)".
   - Different properties (box-shadow vs "transform only"): clash only if one rule names the other's property.
   - A skill that quotes another ("per X") but gives other values: a clash row marked "(misquote)".
4. **Tiers.** Tier 1: rules files. Tier 2: skills with a house-rules header or whose description names the owner's studio. Tier 3: all other skills; they suggest, never overrule. Within a tier the narrower scope wins (scope = project the user names, else the skill's description). Equal: "undecided".
5. **Winner order.** Print `1. rules files > 2. A > B > 3. C = D` (`>` wins over, `=` tie). With no rules file, say so and, for each undecided row, give the one-line question to the user plus the CSS each answer leaves. Never save anything without a yes.

## Output

Fixed order, nothing else:

1. `Scope:` scope, rules files or "none found", skills read, unread files, assumptions.
2. Table `# | Rule A (skill, file:line, quote) | Rule B (same) | Page now | Winner`, biggest visual impact first. Quotes word for word, max 25 words. Page now = what a given page shows, else "not checked (no page given)".
3. `Agree:` compatible same-property pairs with their tag.
4. `Unresolved references:` skills named but not installed. Missing files on a `Missing files:` line.
5. `Winner order:` per step 5, then `Decide:` one question per undecided row.

No clashes: write "No clashes found" and still give items 1, 3, 4.

## Example

Skills soft-corners and lively-cards, no rules file, no page.

Scope: scope unknown; rules files: none found; skills read: 2; unread files: none; assumption: both tier 3.

| # | Rule A | Rule B | Page now | Winner |
|---|---|---|---|---|
| 1 | soft-corners SKILL.md:6 "Use one radius token `--radius: 16px` for every card" | lively-cards SKILL.md:6 "Cards use a 28px radius" | not checked (no page given) | undecided |
| 2 | soft-corners SKILL.md:6 "box-shadow: 0 0 0 1px rgba(0,0,0,.08) instead of a heavy shadow" | lively-cards SKILL.md:6 "a strong shadow `0 14px 40px rgba(0,0,0,.18)`" | not checked (no page given) | undecided |

Agree: none.
Unresolved references: none.
Winner order: 1. rules files: none > 2. none > 3. soft-corners = lively-cards.
Decide: radius 16px (calm) or 28px (playful)? Shadow: 1px ring or 0 14px 40px? Whichever you pick, add it to CLAUDE.md so it becomes tier 1.
