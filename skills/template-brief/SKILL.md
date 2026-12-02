---
name: template-brief
description: "Writes a template brief an AI can follow: clearly named layers, editable variables, short true rules. Use when preparing a Framer or similar template for customers or for AI editing. Needs layer access (Framer MCP or an export); otherwise ask for a layer list."
---

# Template brief

**Requires** layer access: the Framer MCP (read layers, rename, create variables) or a layer list from me. If neither, stop and ask.

1. **Names.** Rename by role in sentence case: `Hero headline`, `Pricing card 1`. Never `Text 14`. Output a table: `old name | new name | confidence`.
2. **Variables.** Expose text, numbers and images as named variables so a buyer edits from the panel. If copy is typed straight into layers, list it as a to-do. Do not state it as a rule.
3. **Rules.** Write a short list of rules and mark each `verified` or `unverified`. Remove anything out of date; a rule that is not true today is a known gap.
4. **Test.** Ask an AI to add one page using only the brief. Pass = no guess outside the brief. Log each guess, fix the brief, test again.

## Output
- `brief.md` with sections: Pages, Names, Variables, Rules, Known gaps.
- `names-changed.md`: the table from step 1.

Do not use for a template with no variables and no layer access.

## Example brief (shortened)
```
## Names: Hero headline, Hero image, Pricing card 1-3
## Variables: heroHeadline (text), plan1Price (number)
## Rules: Prices come from variables (verified). Cards use one component (unverified).
## Known gaps: Footer links are typed into layers.
```
