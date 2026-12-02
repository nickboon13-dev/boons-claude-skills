---
name: design-rules-starter
description: "Writes one short DESIGN-RULES.md (Never rules, real token names, at most 8 components) for a web project and lists every raw colour, font size, spacing, radius, shadow and motion value that bypasses the tokens. Use when the user says 'set up design rules', 'my pages drift', 'make a design system file' or 'check this project against the design system'. Not for redesigns, new components, accessibility audits or non-web projects."
---

# Design rules starter

Needs a shell with `grep -E`, `sed`, `sort`, `uniq`. No shell: read the files and write `check was manual` in Assumptions. When something is unclear, do not ask: pick the simplest reading and state it in one line, `Assumptions: <what you assumed>`.

## 1. Discover
Read `CLAUDE.md` and `README`. Token files = `*.css` declaring `--*` in `:root`, or `tailwind.config*`.
- If CLAUDE.md or a README-linked doc holds design rules, write a POINTER file: line 1 names that doc and the token files, then Never, Tokens, Components. Do not copy its rules or values.
- Otherwise write a full file.

## 2. Write `DESIGN-RULES.md` (max 40 lines)
Location: project root. If the user or task names another output folder, write there and say so in Assumptions.
1. **Never**: 2 to 5 rules, one line each, max 100 characters, only for deviations step 3 finds (e.g. `No hex or rgb() outside css/tokens.css`).
2. **Tokens**: file, then families with counts, sorted by count desc then name A-Z, first 6, then `+N more` (N = families not shown). Family = text between `--` and the next `-` (`grep -ohE '^\s*--[a-z]+' file` or read `:root`). No spacing or type tokens: `Gap: no <x> tokens`.
3. **Components**: max 8, one per job. Count exact class tokens in the HTML:
   `grep -rhoE --include='*.html' 'class="[^"]*"' <path> | sed 's/class="//;s/"$//' | tr ' ' '\n' | sort | uniq -c | sort -rn`
   Include a token if it carries its own styling (a CSS rule `.token{` exists) and count >= 2. Also always include the one main action class (btn, button, cta) even at count 1. Skip helpers (reveal, count). A plural (`cards`) is its own token, not `card`. Over 8: highest count first, ties A-Z.

## 3. Scan
Scope: the given path, else the project. Exclude token files, `.git`, `node_modules`, `dist`, `build`, vendor, and folders named old, legacy, archive, backup, proto. Unsure = include and say so.
Run each on `*.css`, `*.html`, `*.js` (quote globs), with `-o` so every match is its own output line:
- A colour: `grep -rnoE --include='*.css' --include='*.html' --include='*.js' '#[0-9a-fA-F]{3,8}([^0-9a-zA-Z_-]|$)|rgba?\(|hsla?\(' <path>`
- B size and space: same flags, `'(font-size|padding|margin|gap)[^;}]*[0-9.]+(px|rem|em)'`
- C radius and shadow: same flags, `'(border-radius|box-shadow)[^;}]*[0-9.]+(px|rem|em|%)'`
- D motion: same flags, `'(transition|animation)[^;}]*([0-9.]+m?s([^a-z-]|$)|cubic-bezier\(|[ :](ease|linear)[ ;}])'`

Drop token-file lines, comment lines and `href="#`. A match is a deviation unless its value is `var(--...)` (fallback ignored); `0` is fine. A raw value equal to a token value still counts. `${` values: report `dynamic, not counted: N`.
A hit = one match, not one line. A row = one file:line; N = matches on that line (the CSS may be minified). Selector = text before the nearest `{` left of the match on that line, else `inline`.

## Output (fixed order, nothing else)
1. The rules file.
2. `Scanned:` files. `Excluded:` paths. `Assumptions:` lines.
3. Rows under each rule (A to D, grouped into the Never rules), most hits first, ties by file then line: `file:line, N hits, selector, first example`. Max 40 per rule, then `+R more rows`. Full list goes to `DESIGN-DEVIATIONS.md` next to the rules file; if writing fails, print totals per file.
4. `Fix first:` the one file with the most hits (sum of N), then each distinct raw value there as `value -> var(--token)`. Exact value match in the token file: that token. No exact match: the nearest token of the same family plus `(nearest)`. No token of that kind: `no token`. Never invent a token name.
## Example
```
# DESIGN-RULES.md (full file)
## Never
1. No hex or rgb() outside css/tokens.css
2. No raw font-size or spacing px; use --fs-* and --space-*
## Tokens: css/tokens.css (space 4, fs 3, +5 more)
## Components: card (project), btn (action), plan (price)
Scanned: css/site.css, index.html
Excluded: css/tokens.css
Assumptions: none
Never 1
- css/site.css:6, 5 hits, .hero, background:#2b59ff
Never 2
- css/site.css:9, 4 hits, .card, gap:24px
Fix first: css/site.css, #2b59ff -> var(--accent), 24px -> var(--space-3), 14px -> var(--fs-2) (nearest), #888 -> no token
```
