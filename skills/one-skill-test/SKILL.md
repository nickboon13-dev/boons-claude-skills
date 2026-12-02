---
name: one-skill-test
description: "Tests one new visual skill by screenshotting the same page before and after applying it, comparing the two, and giving a keep, drop or unsure verdict. Use when the user says 'test this skill', 'try this skill on my page', 'compare before and after with a skill', or 'should I keep this skill'. Not for code review, accessibility-only or other skills with no visible output, and never for testing two skills in one run."
---

# One skill at a time

Test ONE skill per run. Never add a second skill in the same test.

Preconditions: Chrome (step 1), Python 3 with Pillow or ImageMagick (step 4), and the skill in your available-skills list (step 2). If one is missing, use the stated fallback or stop as written. State every assumption you make in the report under "Assumptions"; never decide silently.

1. **Page.** Take the page path from the user (ask once if missing). Make `<work>`: the folder the user names, otherwise a new folder in the scratchpad. Never write into the project folder. Chrome: `/Applications/Google Chrome.app/Contents/MacOS/Google Chrome` on macOS, otherwise `google-chrome` or `chromium` on PATH; if none exists, stop and tell the user. Screenshot (absolute paths), called `<shot>` below:
   `<chrome> --headless --disable-gpu --hide-scrollbars --screenshot=<work>/before.png --window-size=1200,4000 file://<abs page path>`
   Chrome prints an "allocator" or GPU warning on stderr; ignore it. The run succeeded if the exit code is 0 and the PNG exists, is over 5 KB and has more than one colour (Pillow `getextrema()`). Otherwise retry once, then stop. 4000 px captures a long page; if the page is longer, say so under Assumptions. View the PNG in 900 px high slices (crop with Pillow) so every section is read, not only the top.
2. **Skill.** Check the skill name is in the available-skills list in your own system context. If not, tell the user to install it and start a new session, then stop. Otherwise invoke it with the Skill tool and read every file it links before step 3.
3. **After.**
   - Page from a prompt: regenerate it from that prompt, run `<shot>` with `after.png`.
   - Static file: (a) copy the page to `<work>/copy/index.html`; (b) list local assets: `grep -ohE '(src|href)="[^"]+"|url\([^)]+\)' <page> <linked css files> | grep -vE '(https?:|//|data:|mailto:|tel:|#)'`, then symlink each remaining folder or file next to the copy; (c) go through the skill's rules one by one and apply a rule only if the page literally matches its trigger. If a rule depends on intent (for example a border "only for depth"), it is depth when the element is a card, panel or image frame with a 1px border and no function (not an input, table, divider or focus ring); it is structure otherwise. If still unclear, skip it and note "unclear, skipped" in the list. Keep the list `rule | applied (count) | skipped, because`; add no change the skill has no rule for; (d) `diff` original vs copy must be non-empty; (e) run `<shot>` on the copy, same size.
4. **Compare.** Build `<work>/side.png` (before left, after right) and the diff with Pillow (`ImageChops.difference`, `getbbox()`, count of non-zero pixels) or `magick compare`. Report the bounding box and count. Zoom: cut the diff area into 400x300 tiles, take the tile with the most changed pixels, crop it at 2x into `zoom-before.png` and `zoom-after.png`, and read both. Never make a crop larger than 800x600. Other states (use the same `<shot>` with the same name pattern):
   - Mobile: `--window-size=375,4000`.
   - Dark: in the copy set both `data-theme="dark"` on `<html>` and class `dark`, and add `--blink-settings=preferredColorScheme=1`. Confirmed only if the mean grey of dark.png is at least 20 lower (0-255) than of after.png; otherwise write "dark not verified". Read the dark screenshot.
   - Hover and press cannot be captured headless: write "not verified", or use a forced-state CSS copy.
5. **Report**, in this order: the table `area | before | after | visible at 100%?`, the rules list, then `Assumptions:`. Rows: layout, type, spacing, motion, copy, plus one row per applied rule. For area rows, "before" describes what the page has ("none" if nothing), "after" is "unchanged" or the change, and the last column is "n/a" if unchanged. For rule rows, before and after are the old and new value. Never use "-". "Visible at 100%" means visible in the unzoomed 1200 px wide screenshot to a person not told where to look: yes, barely or no.
6. **Verdict.** If the diff is empty, or every change is "no" or "barely", the verdict is "no visible change"; do not invent one. Otherwise ask the user "Did you want this change?" and keep the skill only on yes. With no user to ask (subagent or script), output `Verdict: keep|drop|unsure - <one reason>`.
7. **Next.** If kept: name the first skill in your available-skills list, in listed order, that you have not tested and whose description covers an area marked n/a in this report; pair it with the first state not yet tested, in the order mobile, dark, hover. If dropped: name the rule worth copying into the project's own CSS, or "none".

## Worked example

Page `/Users/me/site/index.html`, skill better-ui, Chrome at the macOS path, files in `/tmp/work/`. Rules: `image outline 10% opacity | applied (6) | -`, `icon states | skipped | page has no icons`. Diff: bbox (40,300,1160,640), 5395 changed pixels; strongest tile (40,300)-(440,600).

| area | before | after | visible at 100%? |
|---|---|---|---|
| layout | 3-col grid | unchanged | n/a |
| type | one sans, 3 sizes | unchanged | n/a |
| spacing | 8px scale | unchanged | n/a |
| motion | none | unchanged | n/a |
| copy | headline + 2 CTAs | unchanged | n/a |
| image outline | none | 10% outline | barely |

Assumptions: page is 3100 px tall, captured fully; card border treated as structure, skipped. Hover: not verified (headless).
Verdict: no visible change. Next: framer-type-rhythm (type row was n/a) on the mobile 375 px view.
