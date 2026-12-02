---
name: motion-budget
description: "Audits or adds animation on a page with one easing, a few duration tokens and an effect budget, so every motion means something. Use when adding or reviewing animation, hover, scroll or reveal effects on a whole page. Not for tuning a single hover."
---

# Motion budget

## 1. Audit what exists
Grep `cubic-bezier`, `transition`, `animation` and any motion library. List the curves and durations in use. Reuse the most-used curve; do not add a new one. If none exist, use these defaults and put them in the project's token file:
- `--ease: cubic-bezier(.22, 1, .36, 1)`
- fast 150-200 ms (hover), normal 400-700 ms (reveal), slow 800-1000 ms (page change)

## 2. Count the budget
Count the `<section>`s inside `<main>` (the hero counts as one; header, footer and dialogs do not). Budget = 25% of that, rounded up. One effect = one distinct motion type on one section. List sections that already exceed it.

## 3. Propose, then ask
Do not ask first. Propose which sections get an effect and what each one means, then ask me to confirm. Every motion must say something: lift = clickable, count-up = a number just changed, slide = came from there. Decorative motion that says nothing is removed or listed as over budget.

## 4. Accessibility
- `@media (prefers-reduced-motion: reduce)`: no transforms or parallax; keep opacity fades only.
- `@media (hover: hover)`: wrap every hover effect, so touch never depends on it.

## Output
`plan.md` with a table: `section | effect | what it says | duration | easing | reduced-motion fallback`. Edit code only after I confirm.

## Example row
`Pricing | numbers count up | price just changed | 600 ms | --ease | show final number`
