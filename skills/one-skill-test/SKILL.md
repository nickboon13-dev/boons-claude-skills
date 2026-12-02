---
name: one-skill-test
description: "Tests one new skill by comparing the same page before and after, side by side, and decides keep or drop. Use when the user wants to try, evaluate or compare a skill before adding more. Not for code review or accessibility-only skills with no visible output."
---

# One skill at a time

Test ONE skill. Never add a second in the same test.

1. **Page.** Take the page path the user gives (or ask once). Screenshot it to `before.png` (headless Chrome: `--screenshot=<abs path> --window-size=1200,900`). Use absolute paths.
2. **Skill.** Skills load when a session starts. If the skill is not in this session's skill list, tell the user to install it and start a new session, then stop.
3. **After.** If the page came from a prompt, regenerate it from that prompt. If it is a static file, apply the skill's rules to a COPY of the page and symlink the assets so images still load. Screenshot to `after.png`.
4. **Compare.** Put both images side by side. Crop or zoom the area that changed most. Skills that act on hover, motion or dark mode need extra screenshots of those states.
5. **Report** as a table: `area | before | after | visible at 100%?` with rows for layout, type, spacing, motion, copy.
6. **Verdict.** "No visible change" is a valid result: say so, do not invent one. Otherwise ask the user: "Did you want this change?" Keep the skill only if yes.
7. If kept, say what to test next.
