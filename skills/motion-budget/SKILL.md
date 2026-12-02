---
name: motion-budget
description: "Audits the animation on one static HTML/CSS page (easing, durations, hover, reveal, count-up and load effects, reduced-motion support) against a budget of 25% of its sections, and writes plan.md with what stays, changes or goes, plus a ready reduced-motion CSS block. Use when asked to review, tidy or add animation, motion, hover or scroll-reveal effects, or to check a page's motion budget or reduced-motion support. Not for tuning one hover or one easing value, not for multi-page audits, not for Framer or app code."
---

# Motion budget

Works on ONE page file (the path given; else `index.html`). Edit nothing except `plan.md`. Anything unclear: state your assumption in section 1 of plan.md and go on.

## 1. Find the motion
1. Files = the page, each `<link rel=stylesheet>` and `<script src>` it names, and `@import`s inside those CSS files. Ignore the rest of the repo.
2. Run: `grep -nE "cubic-bezier|transition|animation|@keyframes|IntersectionObserver|setInterval|requestAnimationFrame|:hover|prefers-reduced-motion|hover: hover|white-space" FILES` (`rg -n` with the same pattern is fine). If neither runs, read the files.
3. Owner rules: `F=$(ls | grep -E '^(CLAUDE\.md|README)'); [ -n "$F" ] && grep -n -i -E "motion|animat|easing|token|hover|reveal" $F || echo none`. Obey them; if none, say "no owner rules".
4. Curves: each `cubic-bezier(...)` or keyword (`ease`, `linear`...) is a curve; no curve = `ease (implicit)`; JS stepping = `js-linear`. List each with its use count, plus distinct durations.
5. Token: use the project's easing/duration tokens if present (other curves go under "To migrate", do not edit). If none: the most-used curve is `--ease` (tie: the hero's, else the first in the file), plus `--dur: .4s`.

## 2. Budget
- Total = `<section>`s in `<body>` + the hero (first block after the header, class or id `hero`, or holding the `<h1>`) + a `<footer>`, each only if not already a `<section>`. The header/nav never counts. Budget = ceil(0.25 x total).
- Effect types, once per section: hover, reveal, count-up, load, marquee, parallax. Map a selector to a section by class/id in the HTML; unmatched = "unmapped", not counted.
- Meaning test (decide, never hedge): hover stays only on something clickable; count-up stays only if the HTML marks the number as changed (struck-through old price, "new", "now"), else it goes; reveal on below-the-fold content stays; zoom-on-load, loops and parallax go; load animation stays only on the hero, for ONE element (the h1 or its wrapper), once, max .6s, fade + translateY of 16px or less, delay max .2s; any other load animation goes.
- Cut order when still over budget: rank sections by number of kept effects (most first), ties: hero, then page order; sections below the budget line lose all effects. Say the rank in the plan.
- Targets for kept effects: hover .2s, reveal .4s, count-up max .8s, `--ease`, never `transition: all`. Reduced motion: reveal shows at once, count-up shows the final number, marquee stops, hover changes colour only.

## 3. Reduced motion
Count uncovered units: effects not inside `@media (prefers-reduced-motion: reduce)` or `no-preference`, or a JS `matchMedia` check. Unit = one selector group with its state pair (`.reveal` + `.reveal.in` = 1); a JS effect = 1 unit. Count `:hover` rules outside `@media (hover: hover)` separately. Flag only, never count: `transition: all`; a count-up that hides the real value until it ends; `white-space: nowrap` that can overflow.

## Output: plan.md in the page's folder (if not writable: the cwd; if that fails, print it)
1. Assumptions  2. Audit (files, curves with counts, durations, To migrate)  3. Budget (total, budget, in use, section rank)
4. Keep/change table: `section | effect | what it says | duration | easing | reduced-motion fallback`
5. Remove table: `section | effect | reason`  6. Gaps: the two counts
7. Nearby problems  8. Paste-ready CSS: tokens if new, plus `@media (prefers-reduced-motion: reduce)` covering every kept effect's real selectors
End with: "Confirm, or tell me what to change?" Make no code edits before the answer.

## Example
Page: hero div, 3 `<section>`s, footer: total 5, budget 2. Hero (h1 fade .9s, button hover) and Work (card reveal) rank first; Plans (reveal, count-up) is third, so it goes.
| Hero | h1 load fade | first impression, one element | .6s | --ease | show at once |
| Work | card reveal | new content below the fold | .4s | --ease | show at once |
| Plans | count-up | no change marker, and rank 3 of 3 | | | |
8: `@media (prefers-reduced-motion: reduce){.hero h1{animation:none}.reveal{opacity:1;transform:none;transition:none}}`
