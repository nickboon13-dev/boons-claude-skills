---
name: five-line-brief
description: "Writes a five-line brief and a short decision sheet (type, colour roles, spacing scale, one signature moment, house rules) before any page code, then runs the swap test and the squint test on the built page. Use when asked to build or redesign a landing page or website section from scratch, when a result 'looks generic' or 'like every AI page', or when asked to 'brief this page' or 'give this page an idea'. Not for small edits to an existing design, not for copywriting, and not for checking a finished page at phone width (use a page check skill for that)."
---

# Five-line brief

A generic page almost never comes from a bug. It comes from skipped decisions that the model fills with the most common answer. This skill makes the decisions first, writes them down once, and checks afterwards that they made it onto the page.

## 1. The brief (in chat, before any code)
Write exactly five short lines:
1. **Who:** the person, in their situation. Not "a site for a dentist" but "people who are scared of the dentist".
2. **The one job:** what this page must get them to do ("book a first visit without calling"). One job per screen; if the request has three jobs, say so and ask which one wins.
3. **Feel:** three words (for example calm, precise, warm).
4. **Must not look like:** one pattern or product, in one sentence ("not a SaaS launch page with a purple glow").
5. **Where it is seen:** platform and the screen widths to check (phone and desktop at least).

Reuse anything the user, the project rules file or an earlier brief already answers; never ask again. Ask at most two questions; for the rest pick a sensible answer and mark it `(assumed)`.

## 2. Commit the decisions (once, before code)
Write a decision sheet under the brief; code then uses only these values, as variables or styles:
- **Type:** one family is often enough, two at most, each with a clear role (display, text). A size scale of about ten steps.
- **Colour roles:** ink, paper, surface, line, muted, and one accent.
- **Spacing:** one scale on a 4 and 8 base (4, 8, 12, 16, 24, 32, 40, 48, 64, 80, 96).
- **Signature:** ONE moment someone would describe to a friend (a wordmark that fills the screen, a headline that builds word by word). The rest stays calm. A fade-up on every section is not a signature.

## 3. House rules (in every brief unless the user overrides them)
- No italic serif word as a shortcut to "premium".
- The accent is a fill for buttons and markers, never a text colour.
- Real content: no lorem ipsum, no invented testimonials. Missing content gets a clearly marked gap.
- Contrast, visible focus and reduced motion are part of the design, not an extra.

Show sections 1 to 3 in chat and end with "Confirm, or tell me what to change?" Write no page code before the answer.

## 4. Check after the build
- **Swap test:** imagine the page with a competitor's name and logo. If nothing feels wrong, the idea never made it onto the page: go back to the brief and the signature, not to the details.
- **Squint test:** blur the page (or a screenshot of it) and name what is first, second and third. If you cannot, or everything is bold, fix the hierarchy.
- **Values:** search the code for colours, sizes and spacing that are not in the decision sheet. Each one is replaced by a sheet value or kept with a reason.

## Output
In chat: the five lines, the decision sheet, the house rules, then after the build one line per test: `swap test: pass/fail, why`, `squint test: first / second / third`, `off-sheet values: <n>, fixed or kept with reason`. Then offer to save the brief and decision sheet in the project's rules file (for example `CLAUDE.md`) so the next page starts from them; write it only after the user says yes.

## Example
```
Who: people who are scared of the dentist
Job: book a first visit without calling
Feel: calm, warm, plain
Must not look like: a SaaS launch page with a purple glow
Where: phone first, then desktop (assumed)
Type: one sans family, display 600 / text 400, ten sizes
Colour roles: ink, paper, surface, line, muted, accent (soft green, fill only)
Spacing: 4/8 scale
Signature: the headline builds word by word, once, in the hero
```
After the build: `swap test: fail, a competitor's name fits; the hero says nothing about fear` → back to line 1 and the signature.
