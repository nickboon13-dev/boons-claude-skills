---
name: ai-page-check
description: "Checks a built page before a client sees it: awkward content, true 320 px layout width, keyboard focus, fonts. Use before handing a page to a client or when asked to review or QA a built page. If you may not edit the page, report only."
---

# AI page check

Run every step. Report what you measured, not what you assume. On a page you may not edit, work on a copy and report only. On multi-view pages repeat for every route or hash.

1. **Awkward content.** On a copy, replace the longest heading, a name and a list item with 80-character strings, remove one image, and make one list a single item. Skip a case if the page has no such component and say so. Report what wraps, leaves gaps or sticks out.
2. **Width.** Check at 320 px **layout** width. Headless Chrome ignores `--window-size` below 500 and only crops, so wrap the page in `<iframe style="width:320px">` and run with `--allow-file-access-from-files`. Pass if `documentElement.scrollWidth <= clientWidth`. Ignore elements inside `overflow:auto|scroll` ancestors (a `pre` that scrolls is fine).
3. **Keyboard.** With a real browser: Tab through, check a visible focus ring on every link and button, and that a menu closes with Escape. Without one: check `:focus-visible` rules and computed outlines, and state that tab order was not tested.
4. **Fonts.** Compare `getComputedStyle(body).fontFamily` and `document.fonts` with the brand spec. With no spec, report what actually loads.
5. **Loop.** If you may edit: screenshot, fix, screenshot, at most two rounds. Otherwise report only.

## Output
Table sorted by severity: `element | width | problem | fix`. End with one line: ready for the client, or not and why.
Example row: `.hero h1 | 320 | wraps to 5 lines and touches the image | add max-width and 24px gap`
