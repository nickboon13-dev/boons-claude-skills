---
name: design-rules-starter
description: "Starts or updates one short design rules file (tokens, components, hard don'ts) so Claude builds pages that do not drift. Use when setting up a design system or Claude project, or when pages drift from the intended look. If a maintained design-system doc already exists, add only a pointer file."
---

# Design rules starter

## 0. Discover first
Look for existing rules before writing: `CLAUDE.md`, `docs/`, a tokens file (`tokens.css`, `:root` variables, `tailwind.config`). 
- If a maintained source exists, do NOT copy its values. Write a pointer file that links to it and adds only what is missing. Copied values drift.
- If nothing exists, continue.

## 1. Write `DESIGN-RULES.md`
Put it in the project root, or the path the user names. Max 40 lines. If a value is missing, write `TODO(ask): <what>` and list the open questions at the end. Do not stop to ask in the middle.

Order inside the file:
1. **Never** (3 to 5 rules). Pick them from deviations you actually see in the code (raw hex outside the tokens file, off-scale font sizes, a second card style), not from general taste. One line each.
2. **Tokens**: names an agent can read (`--space-section`, not `--s7`). Colour, type, spacing. Name the token file; do not list every value.
3. **Components**: one per job (one card, one button, one section wrapper). Name and purpose, max 8.

## 2. Check
When the user shows a page or code, list each deviation as `file:line, rule broken`. Find them with grep for raw hex colours and px font sizes outside the tokens file.

Output: the rules file, then the deviation list. Nothing else.

## Example
```
## Never
1. No hex or rgb() outside assets/tokens.css
2. No font size outside the --fs-* scale
3. No second card style; add a variant to Card
## Tokens: assets/tokens.css (colour --ink, --muted; type --fs-*; space --space-*)
## Components: Card (a project), Button (one action), Section (page block)
```
