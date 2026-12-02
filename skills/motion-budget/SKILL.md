---
name: motion-budget
description: "Audits one page's animation (easing curves, durations, hover, scroll and reveal effects, reduced-motion support) against a budget of 25% of its sections, and writes a plan.md proposing which effects stay, change or go. Use when asked to add, review or tidy animation, motion, hover, scroll or reveal effects on a page, or to check motion against a budget or reduced-motion rules. Not for tuning a single hover or one easing value, and not for sites without HTML/CSS/JS source files."
---

# Motion budget

Needs: a POSIX shell with `rg` or `grep -E`, and read access to the project. If neither runs, read the files directly and count by hand. Use only POSIX syntax: repeat `--exclude-dir=X` per folder (no `{a,b}` brace expansion), and pass the file list as arguments (no shell loops over unquoted variables).

## 0. Scope and rules
- Page: the file path the user gives. If none is given, ask; in a non-interactive run use `index.html` only.
- Owner rules: do not read all of `CLAUDE.md`/`README*`. Run `grep -n -i -E "motion|animat|easing|token|hover|scroll|reveal|transition" CLAUDE.md README*` and read those passages. A rule that names a token file, a value or an owner-designed effect overrides this skill. Owner-designed effects are kept, count toward the budget, and are marked "owner rule" in plan.md.

## 1. Audit what exists
1. Build the file list: the page, every `<link rel=stylesheet>` and `<script src>` it references, and files reached by `@import`. Ignore everything else (`node_modules`, `dist`, `build`, `.next`, translated or generated copies, `deploy`, `docs`, copies and alternate versions). State the list in plan.md.
2. Search only that list, plus inline `style=` and `<style>`/`<script>` blocks on the page:
`rg -n "cubic-bezier|transition|animation|@keyframes|IntersectionObserver|requestAnimationFrame|gsap|framer-motion|lenis" FILE1 FILE2 ...` (fallback: `grep -nE` with the same pattern).
3. Curves: `cubic-bezier(...)` values and the keywords `ease`, `ease-in`, `ease-out`, `ease-in-out`, `linear` each count as a curve. List each with its use count.
4. Tokens: follow the project's existing token file and its existing durations. If curves exist, the most-used one becomes `--ease`; list the others under "To migrate" and do not edit them before confirmation. Only if no curve, duration or token file exists: `--ease: cubic-bezier(.22, 1, .36, 1)`, `--dur-fast: 180ms` (hover), `--dur-normal: 500ms` (reveal), `--dur-slow: 900ms` (page change), in a new `motion-tokens.css`.

## 2. Count the budget
- Sections: the `<section>` elements directly in `<main>` (hero counts; header, footer, dialogs do not). If there are none, use the direct children of `<main>` or `<body>` and state that assumption. Budget = ceil(0.25 x count).
- Map an effect to a section: take the selector's class or id, find the element in the page HTML, use its enclosing section. If the selector matches in several sections, count it in each. If it matches nothing, list it as "unmapped" and do not count it.
- Global effects (loader, page transition, header, fixed menu or widget, cookie banner, smooth-scroll library) belong to no section. They do not use the budget; list them under "Global" and apply the meaning rule in step 3.
- Effect types (fixed list; count each type once per section): hover, reveal (fade, slide, rise, word split and stagger are all "reveal"), count-up, load animation, marquee, parallax. A section is "in use" if it has at least one type.
- If sections in use exceed the budget, rank the surplus: (1) effects with no meaning first, (2) then sections with the most effect types, (3) then the lowest on the page. The hero and owner-rule sections are the last to be marked surplus. State the ranking order used.

## 3. Propose, then ask
Every motion must say something: lift = clickable, count-up = a number just changed, slide = came from there, fade-in = content is new, zoom-on-load = nothing (remove). A motion with no meaning is removed.
Write the proposal to plan.md first, then end plan.md and the reply with the line "Confirm, or tell me what to change?". In a non-interactive run stop there and make no code edits.

## 4. Accessibility
Unit = one CSS rule block (a selector list is one rule). Counts:
- Hover gaps: rules containing `:hover` that are not inside `@media (hover: hover)`.
- Motion gaps: rules with `transition`, `animation` or a transform that are not covered. Covered = (a) the same selector is neutralised in `@media (prefers-reduced-motion: reduce)` (transform and parallax off, opacity fade allowed), (b) the rule sits in `@media (prefers-reduced-motion: no-preference)`, or (c) the JS motion checks `matchMedia('(prefers-reduced-motion: reduce)')` first. A reduce block that lists only some selectors covers only those. A rule gated by a JS-set class (for example `html.anim`) is covered only if that class is set after a reduced-motion check; otherwise count it as a gap and say so.
Do not fix gaps before confirmation.

## Output
Write `plan.md` in the project root (or the folder the user names). If it is not writable, write it to `$TMPDIR/plan.md` and say where, or print it in the reply. Sections, in this order:
1. Assumptions: every judgment call (section selector, unmapped effects, gate classes, owner rules).
2. Audit: file list, curves with counts, "To migrate", "Global".
3. Budget: section count, budget, sections in use.
4. Kept or new effects: `section | effect | what it says | duration | easing | reduced-motion fallback`
5. Remove or over budget: `section | effect | reason`
6. Accessibility gaps: the two counts.

## Worked example
`index.html` has 8 sections in `<main>`; budget = ceil(0.25 x 8) = 2. Pricing, Hero, Logos and Footer-CTA have effects: 4 in use, 2 over budget (Logos and Footer-CTA carry the no-meaning effects).

| section | effect | what it says | duration | easing | reduced-motion fallback |
|---|---|---|---|---|---|
| Pricing | numbers count up | price just changed | 500 ms | --ease | show final number |
| Hero | headline fades in | content is new | 500 ms | --ease | no change (opacity only) |

| section | effect | reason |
|---|---|---|
| Logos | marquee | says nothing, over budget |
| Footer-CTA | zoom on load | says nothing, over budget |

Accessibility gaps: 12 hover rules outside `@media (hover: hover)`; 3 motion rules not covered. Assumption: `html.anim` is set without a reduced-motion check, so its 2 rules count as gaps.
