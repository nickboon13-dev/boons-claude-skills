---
name: motion-budget
description: "Audits the animation on one static HTML/CSS page (easing, durations, hover, reveal and count-up effects, reduced-motion support) against a budget of 25% of its sections, and writes plan.md saying which effects stay, change or go. Use when asked to review, tidy or add animation, motion, hover or scroll-reveal effects, or to check a page's motion budget or reduced-motion support. Not for tuning one hover or one easing value, not for multi-page audits, not for Framer or app code."
---

# Motion budget

Works on ONE page file (the path given; if none, `index.html`). Edit nothing except `plan.md`.

## 1. Find the motion
1. Files = the page, each `<link rel=stylesheet>` and `<script src>` it names, and any `@import` inside those CSS files. Ignore the rest of the repo.
2. Run: `grep -nE "cubic-bezier|transition|animation|@keyframes|IntersectionObserver|setInterval|requestAnimationFrame|:hover|prefers-reduced-motion|hover: hover|white-space" FILES` (`rg -n` with the same pattern is fine if installed). If neither runs, read the files.
3. Owner rules: `F=$(ls | grep -E '^(CLAUDE\.md|README)'); [ -n "$F" ] && grep -n -i -E "motion|animat|easing|token|hover|reveal" $F || echo none`. Obey what it says; if none, say so.
4. Curves: every `cubic-bezier(...)` and keyword (`ease`, `linear`...) is a curve. A transition or animation with no curve = `ease (implicit)`; JS interval or rAF stepping = `js-linear`. List each with its use count. Durations: list distinct values.
5. Token: use the project's token file if it has an easing or duration token (list other curves as "To migrate", do not edit). If none: the most-used curve is the token; on a tie (or all used once) take the hero's curve, else the first in the file. Write it as `--ease`, plus `--dur: .4s`, in the CSS.

## 2. Budget
- Sections = `<section>` elements in `<body>`. A hero or footer that is not a `<section>` counts as one more section, in the total and in use; state that assumption. Budget = ceil(0.25 x total). In use = sections or hero/footer with at least one kept effect.
- Effect types, counted once per section: hover, reveal, count-up, load animation, marquee, parallax. Map a selector to a section by its class or id in the HTML. Unmatched = "unmapped", not counted.
- Meaning test (decide, do not hedge): hover keeps only on something clickable; count-up keeps only if the HTML marks the number as changed (old price struck through, "new", "now"), else remove; scroll reveal on below-the-fold content = "new content", keep; any load animation on above-the-fold content = says nothing, remove (assume a hero fade of one element is the one exception); zoom-on-load or decorative loop = remove.
- Over budget: remove first what says nothing, then the section with most types, then the lowest on the page; keep the hero last.
- Targets for kept effects: duration .2-.4s (hover .2s, reveal .4s, count-up max .8s), `--ease`, reveal = fade + translateY of 16px or less. Reduced-motion fallback: reveal shows at once, count-up shows the final number, marquee stops, hover changes colour only.

## 3. Reduced motion
Count uncovered units not inside `@media (prefers-reduced-motion: reduce)` or `no-preference`, or a JS `matchMedia` check. Unit = one selector group with its state pair (`.reveal` plus `.reveal.in` = 1). A JS effect (count-up, IntersectionObserver reveal) = 1 unit, its CSS pair not counted again. Count `:hover` rules outside `@media (hover: hover)` separately. If an effect is gated by a JS class, state your assumption.
Nearby problems (flag only, never counted): `transition: all`; a count-up that hides the real value until it finishes; `white-space: nowrap` that can overflow a card.

## Output: write plan.md in the page's folder (fallback: print it)
1. Assumptions  2. Audit (files, curves with counts, durations, To migrate)  3. Budget (sections, budget, in use)
4. Keep / change: `section | effect | what it says | duration | easing | reduced-motion fallback`
5. Remove: `section | effect | reason`  6. Gaps: the two counts  7. Nearby problems
End with: "Confirm, or tell me what to change?" and make no code edits before the answer.

## Example
7 `<section>`s plus a hero div: total 8, budget 2; Pricing, Hero, Logos have effects, so 3 in use, 1 over.
| Pricing | price count-up | price just changed (struck-through old price) | .6s | --ease | show final number |
| Logos | marquee | says nothing (remove, over budget) | | | |
Gaps: 12 hover rules outside `hover: hover`; 3 motion units uncovered.
