---
name: ai-page-check
description: "Checks an AI-built page before a client sees it: awkward content, narrowest phone width, keyboard use, fonts, screenshot loop. Use before handing a page to a client or when asked to review or QA a built page."
---

# AI page check

Run every step. Report what you see, not what you assume.

1. **Awkward content.** Put in a very long title, a missing image, a list with one item and a name longer than designed. Report what wraps, leaves gaps or sticks out.
2. **Narrowest width.** Check 360 px wide (and 320 px if the site supports it). List anything that scrolls sideways or is cut off.
3. **Keyboard.** Tab through the page: is focus visible, can everything be reached, can you leave the menu with Escape?
4. **Fonts.** Check the loaded font is the intended one (computed style of the heading and the body).
5. **Loop.** One screenshot, fix, one more screenshot. Stop after two rounds and list what is left.

## Output
A table: `element | what is wrong | fix`. Finish with a one-line verdict: ready for the client, or not and why.
