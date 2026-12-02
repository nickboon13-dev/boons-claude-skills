---
name: design-rules-starter
description: "Writes one short DESIGN-RULES.md (hard Never rules, real token names, at most 8 components) for a web project and lists where the code breaks those rules. Use when the user says 'set up design rules', 'my pages drift', 'make a design system file', 'check this project against the design system' or starts a Claude project for a site. Not for visual redesigns, new components or accessibility audits."
---

# Design rules starter

Tools: a shell with `grep -E`, `sed`, `date`, and file read access. If no shell works, read the CSS, HTML and JS files directly and write "check was manual" in the output. State every assumption you make in an `Assumptions:` line in the output; never guess silently.

## 0. Discover first
Read `CLAUDE.md`, `README`, `docs/` and find the token files: any `*.css` file that declares `--*` custom properties in `:root`, or `tailwind.config*`.
- Maintained source = CLAUDE.md or a doc/tokens file that holds design rules, names itself source of truth, or is pointed to by CLAUDE.md or README, and was changed in the last 90 days (reference: `date +%F`; file date: `git log -1 --format=%cs -- <file>`, without git the modified date). If any maintained source exists, write a POINTER file (1a), even if it is only CLAUDE.md. Never write a full file then. Otherwise write a full file (1).
- Do not repeat rules the source already states. List only rules you can verify in the code that it does not state.

## 1. Write `DESIGN-RULES.md`
Put it in the project root or the path the user names. Max 40 lines for this file alone (blank lines and headings count; the deviation list does not). Do not stop to ask; write `TODO(ask): <what>` for each missing value.
1. **Never**: 3 to 5 rules, one line each, taken from deviations the scan finds, not from taste. Fewer is allowed in a pointer file: write only the rules the scan breaks and add `Only N rules broken today.`
2. **Tokens**: the token file(s) and families. Family = text between `--` and the next `-` in `grep -nE '^\s*--[a-z]' <file>`; group prefixes with one job (`--type-`, `--text-`, `--fs-`) on one line. List the 6 largest families with counts, then `+N more`. Use real prefixes only; example names are illustrative. No tokens for a family you expect (e.g. spacing): `Gap: no spacing tokens` plus a TODO(ask).
3. **Components**: one per job (card, button, section wrapper), name and purpose, max 8. Count elements whose `class` contains the component's root class, in the scanned files only. A helper class shared by several components (pill, step) is not a component. If more than 8 qualify, take the 8 most used and write `Full list: <path>`.

Finish with `## Open questions` (one TODO(ask) per line; omit if none).

### 1a. Pointer file
Line 1: one sentence with the paths of the source docs and token files, plus "do not copy values". Then the same three parts. Tokens names only files and families; Components links to the source list and names at most 8.

## 2. Check
Scope: the whole project if a project path was given; only that page or file if one was given. First line of the list: `Scanned:` the files; second line: `Excluded:` the paths left out; third: `Assumptions:`.

Exclude: all token files found in step 0 (the rule is "declares tokens", not "is named tokens.css"), `.git`, `node_modules`, `dist`, `build`, vendor folders, paths in `.gitignore`, generated output (first line says generated), stale copies and prototypes (folders named `*-version`, `old`, `legacy`, `archive`, `backup`, `proto`, `prototype`). Everything else counts, including per-case palettes; if unsure whether a folder is live, include it and say so in Assumptions.

Commands (quote globs for zsh), then drop comment lines (`grep -vE ':[0-9]+:[[:space:]]*(//|/\*|\*)'`; trailing comments are still counted) and `href="#`:
- `grep -rnE --include='*.css' --include='*.html' --include='*.js' '#[0-9a-fA-F]{3,8}([^0-9a-zA-Z_-]|$)|rgba?\(|hsla?\(' <path>`
- `grep -rnE --include='*.css' --include='*.html' --include='*.js' 'font-size:[[:space:]]*[0-9.]+(px|rem|em)|font:[^;]*[0-9.]+(px|rem)' <path>`

Counting rules: a hit is a deviation unless the value is `var(--...)`; in `var(--x, #fff)` the fallback is ignored. Any other `font-size` is a deviation, even if it equals a token value. Values with `${` or string-built parts are not counted; report them as `dynamic, not counted: N lines`. Minified or template lines: one row per line, N = number of hits on it. If `package.json` has a `lint` script, run `npm run lint` and quote its totals on a separate `Project lint:` line, never merged with yours; if it fails, say so.

## Output
The rules file, then the deviation list, nothing else. Rows: `file:line, rule broken, N hits, first example`, grouped under the rule, sorted by hits descending. Print at most 40 rows per rule, then `+R more rows, H hits`. Write the full list to `DESIGN-DEVIATIONS.md` next to the rules file and name it; if writing fails, print totals per file instead.

## Example
```
# DESIGN-RULES.md  (full file, 14 lines)
Source of truth: none found, so values are listed here.
## Never
1. No hex or rgb() outside assets/tokens.css
2. No font size outside the --fs-* scale
3. No second card style; add a variant to Card
## Tokens: assets/tokens.css (colour 12: --ink, --muted; type 8: --fs-*; +1 more)
Gap: no spacing tokens
## Components: Card (a project), Button (one action), Section (page block)
## Open questions
TODO(ask): spacing scale (4/8 base?)

Scanned: assets/site.css, index.html, work.html
Excluded: assets/tokens.css, dist/
Assumptions: old/ treated as stale copy
Never 1
- assets/site.css:2, rule 1, 11 hits, #1a1a1a
- index.html:48, rule 1, 1 hit, style="color:#fff"
Never 2
- assets/site.css:2, rule 2, 4 hits, font-size:.8125rem
```
