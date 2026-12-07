---
name: spacing-audit
description: "Counts every spacing value, section padding and font size on one static HTML/CSS page, snaps them to one spacing scale on a 4 and 8 base, three section steps per breakpoint and about ten font sizes, and writes spacing-plan.md with a change log of every old value, before anything is edited. Use when a page 'looks fine but feels slightly off', when asked to tidy spacing, audit gaps or padding, check the type scale, or find near-duplicate font sizes. Not for colour, contrast or font choice, not for motion, not for multi-page sites in one run, and not for design tools without a CSS or value export (then ask for a pasted list of values)."
---

# Spacing audit

Works on ONE page (the path given; else `index.html`), or on a pasted list of values copied from a design tool's inspector. Count before you change anything. Edit nothing except `spacing-plan.md` until the user confirms. Anything unclear: state your assumption in section 1 of the plan and go on.

## 1. Count
1. Files = the page, each `<link rel=stylesheet>` it names, `@import`s inside those, and `<style>` blocks. Ignore the rest of the repo.
2. Spacing values (margin, padding, gap):
   `grep -ohE "(margin|padding)(-[a-z-]+)?\s*:[^;}]*|(row-|column-)?gap\s*:[^;}]*" FILES | grep -oE "[0-9.]+(px|rem)" | sort | uniq -c | sort -rn`
   Font sizes: `grep -ohE "font-size\s*:[^;}]*" FILES | grep -oE "[0-9.]+(px|rem)" | sort | uniq -c | sort -rn`
   Convert rem at 16 px unless the root sets another size (say which). `0` and `auto` are not values. Each number inside `clamp()` counts once; note the clamp. No grep: read the files and say "manual count".
3. Section padding: for each `<section>` (plus hero and footer), write its top/bottom padding per breakpoint (no media query = desktop; read the `@media` blocks for tablet and phone). Count the distinct top/bottom combinations per breakpoint.
4. Font sizes in styles: count `font-size` declarations that use a variable or shared class vs a raw number. Raw numbers repeated on many selectors are the biggest win: say how many.
5. Owner rules: if `CLAUDE.md`, `README` or `DESIGN*.md` define a spacing or type scale, use that scale instead of the defaults below and say so.

## 2. Decide (per value, never per element)
- **Spacing scale:** 4, 8, 12, 16, 24, 32, 40, 48, 64, 80, 96; above 96 use the section steps. Snap each off-scale value to the nearest step. Tie: the step its group already uses most, else the smaller one.
- **Groups first:** a value used by one kind of element (all cards use 28) moves as one group to one new step. "14 px, used 194 times" is one decision, not 194.
- **Optical exceptions:** inside small things (buttons, pills, badges, tags) an off-scale value may stay. List it as "kept, optical". Layout spacing always goes on the scale.
- **Section steps:** three per breakpoint, small, medium, large. Defaults: desktop 96, 160, 200; phone 64, 96, 120. Tablet has no default: propose three steps from the scale between the two and mark it as an assumption. Each section gets one step, the same at top and bottom, unless it deliberately overlaps the next one (say which). The section right above the footer gets at least the medium step at the bottom.
- **Font sizes:** aim for about ten, with a steady ratio between them. Merge near-duplicates (1 or 2 px apart, like 16 and 17) into the more-used one. Every size becomes a variable or style; no raw sizes left on selectors.
- **Skipped on purpose:** any section you leave off the scale is named with the reason.

## Output: spacing-plan.md in the page's folder (if not writable: the cwd; if that fails, print it)
1. Assumptions
2. Count: distinct spacing values (with use counts), section padding combinations per breakpoint, distinct font sizes and near-duplicate pairs, font sizes in styles vs raw. One line verdict: more than about ten distinct spacing values means this is the "slightly off".
3. The system: spacing scale, section steps per breakpoint, type scale.
4. Change log: `old value | uses | group (where) | new step | reason`. One row per value, so one section can be undone without undoing everything.
5. Section table: `section | breakpoint | old top/bottom | new step`
6. Font table: `old size | uses | new size | style name`
7. Left off the scale: `value | where | why`
8. Paste-ready CSS: `:root` variables for the spacing scale, section steps and type scale.
9. Expected result: distinct spacing values before and after.

End with: "Confirm, or tell me what to change?" Make no code edits before the answer.

## After confirmation
Apply in batches (spacing groups, then section padding, then font sizes). After each batch, check the page at desktop and phone width (headless Chrome screenshot if available, else say "not checked visually") and stop if anything breaks or overlaps. Recount at the end and report before and after.

## Example
Page: 5 sections, 19 distinct spacing values, 8 section padding combinations on desktop, 13 font sizes with 3 near-duplicate pairs (16/17, 22/24, 46/48), 2 of 41 font-size declarations use a variable. Verdict: slightly off.
| 28px | 22 | .card padding, .card gap | 24 | nearest step, whole card group moves together |
| 14px | 9 | .btn padding-block | 14 | kept, optical (button) |
| Pricing | desktop | 120/88 | M 160/160 | above the footer: at least medium at the bottom |
