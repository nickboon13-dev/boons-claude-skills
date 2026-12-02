---
name: one-skill-test
description: "Tests ONE design skill on a small static page by screenshotting before and after, then says keep, drop or unsure. Use when the user says 'test this skill', 'try this skill on my page', 'compare before and after with a skill' or 'should I keep this skill'. Not for code review, accessibility-only or logic skills with no visible output, and not for testing two skills in one run."
---

# One skill, one page, before and after

Inputs: a page `<page>` (absolute path to an .html file) and a skill folder or name. Ask once if either is missing. Work only in `<work>` (the folder the user names, else a new folder in the scratchpad); never edit the original.

1. **Capture** (used for before and after). Chrome is `/Applications/Google Chrome.app/Contents/MacOS/Google Chrome` (macOS), else `google-chrome` or `chromium`; none: stop and say so. Shoot each state TWICE, as `<state>_1.png` and `<state>_2.png`:
   `<chrome> --headless --disable-gpu --hide-scrollbars --virtual-time-budget=10000 --window-size=1200,3000 --screenshot=<work>/<state>_1.png file://<page>`
   Ignore stderr warnings; a shot counts if the PNG is over 5 KB. Stable = `ImageChops.difference(a,b).getbbox()` is None. Retry the pair up to 3 times; the first stable pair is `<state>.png`. Then view it in 900 px slices (Pillow crop): scroll-reveal content (.reveal, cards, plans) must be fully visible. If it is faded, retry once with `--virtual-time-budget=20000`.
   **Unusable** (no stable pair, or still faded): do not compare. Fill the table with "not captured", write `Verdict: unsure - capture unusable`, stop.
   Content height = bottom of `ImageChops.difference(im, Image.new('RGB', im.size, im.getpixel((5, im.height-5)))).getbbox()` on an RGB image; taller than 3000: state that assumption.
2. **Skill.** Read the skill's SKILL.md (from the folder, or invoke it by name with the Skill tool). Not found: stop and ask the user to install it. A rule = one bullet, numbered line or sentence of the skill that sets a value.
3. **After.** `cp -R <page's folder> <work>/copy`, then apply rules to `<work>/copy/<page name>` only where the page literally matches. A "card" is any bordered, shadowed or filled box holding text (so `.plan` boxes count); a rule that needs a thing the page lacks is skipped. Unclear rule: skip it. Keep `rule | applied (count) | skipped, because`. Add nothing the skill has no rule for. Run `diff -r` on original and copy (empty: stop, verdict "no visible change"), then capture `after` as in step 1.
4. **Compare.** Count changed pixels without getdata: `d=ImageChops.difference(b,a).convert('L'); n=d.point(lambda v: 255 if v else 0).histogram()[255]`; also print `getbbox()`. Tile search: 400x300 tiles at origins (x*400, y*300) from (0,0); the tile with the highest count wins, ties go to the first in reading order. Crop it from both PNGs at 2x and look at both. Pillow missing: `magick compare -metric AE before.png after.png diff.png`, or view the two PNGs. Optional mobile check: `--window-size=375,3000`. Hover and dark are "not verified" unless the page clearly has them.
5. **Report**, exactly this order and no "-" cells:
   - table `area | before | after | visible at 100%?` with rows layout, type, spacing, motion, copy, and one row per applied rule (as defined in step 2). Area rows: after is "unchanged" and last cell "n/a" if nothing changed. Rule rows: old and new value. "Visible" = seen in the unzoomed screenshot by someone not told where to look: yes, barely or no.
   - the rules list, then `Assumptions:` (any guess, e.g. page height, depth vs structure borders), then `Page issues not caused by the skill:` (clipped, overflowing or squeezed items already in before.png, or "none seen").
   - `Verdict: keep|drop|unsure - <one reason>`. All changes "no" or "barely" means "no visible change", never invent one. Ask "Did you want this change?" if a user is present.

## Worked example

Page `/Users/me/site/index.html`, skill better-ui, files in `/tmp/work/`. Both states stable on attempt 1. Diff bbox (40,300,1160,640), 5395 pixels changed, top tile (400,300).

| area | before | after | visible at 100%? |
|---|---|---|---|
| layout | 3-col grid | unchanged | n/a |
| type | one sans, 3 sizes | unchanged | n/a |
| spacing | 8px scale | unchanged | n/a |
| motion | none | unchanged | n/a |
| copy | headline + 2 CTAs | unchanged | n/a |
| image outline | none | 10% outline | barely |

Rules: `image outline | applied (6) | n/a`, `icon states | skipped | page has no icons`.
Assumptions: content is 2100 px tall, captured fully. Hover not verified.
Page issues not caused by the skill: 3rd card clipped at the right edge.
Verdict: unsure - only a barely visible outline changed.
