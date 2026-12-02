---
name: template-brief
description: "Turns a template's layer export into a short brief with proposed role names, planned variables and a few rules taken from the export, so a buyer or an AI can edit it. Use when asked to 'write a brief for this template', 'rename the layers', 'make this editable by AI', or when given a layer export or layer list of a Framer or similar template. Not for writing site copy, and not when no layer list or export is supplied: then ask for one and write nothing."
---

# Template brief

Input: a layer export (JSON) or any layer list. This skill only writes files; it never renames or creates anything in the design tool. State that all names and variables are proposals.

## Steps
1. **Read the layers.** Print every node as `name | type | text | src` (pages, breakpoints and images included):
   - `jq -r '.. | objects | select(.name) | [.name, (.type // ""), (.text // ""), (.src // .image // "")] | @tsv' FILE`
   - No jq: `python3 -c 'import json,sys;w=lambda n:(n.get("name") and print(n["name"],n.get("type",""),n.get("text",""),n.get("src",n.get("image","")),sep="\t"),[w(v) for v in n.values()]) if isinstance(n,dict) else [w(v) for v in n] if isinstance(n,list) else 0;w(json.load(open(sys.argv[1])))' FILE`
   - A plain list pasted in chat: use it as is. Type `page` (or a top-level name) is a page, not a layer; `Desktop`/`Tablet`/`Phone` are breakpoints.
2. **Names.** Pattern `<Section> <item n> <part>`, sentence case; parts are only `headline`, `text`, `price`, `label`, `image`, `link` (`Pricing card 1 price`, `Hero headline`). Number items 1.. in reading order. Never `Text 14`.
   Confidence: high = own text or parent name states the role; medium = only children or position tell it; low = a guess. No basis at all = `UNKNOWN`.
3. **Variables.** Every text, number and image layer gets `<sectionItem><Part>` in camelCase, marked `planned` (`plan1Price`, `heroHeadline`, `heroImage`). Prices are numbers only; the `$` and thousands separator stay as fixed text next to the variable (state this once). Typed copy is fine as input; list each such layer as `TO-DO: <layer> holds typed <what>`.
4. **Rules.** Only rules you can point at in the export (same structure in repeated cards, number-like text in price layers), each as `<rule> (unverified; seen in <layer>)`. Max 5. None found: write `None`.
5. **Test (dry run on the export).** Take 3 buyer changes: change a price, swap an image, edit the headline. For each, name the layer and variable that would change. `Test: PASS (export only, not run in the tool)` if all 3 resolve to a named layer with a variable; otherwise `Test: FAIL (export only)` and list the blocking layer. Run once, no retry.
6. **Edge cases.** One line each under Known gaps, then go on: no layer names: `Assumption: names invented from text`; breakpoints present: `Assumption: Phone and Tablet repeat Desktop content`; no breakpoints: `Assumption: one breakpoint`; unknown page: `Assumption: page = Home`.

## Output
Write to the current folder:
- `names-changed.md`: table `old name | new name | confidence`.
- `brief.md` with these sections in order, none omitted:
  - Pages: one line per page: `name: breakpoints found`. No layer tree.
  - Names: list grouped by page, children indented under parent: `old -> new (confidence)`.
  - Variables, Rules, Known gaps, Test result.
  - Known gaps starts with `Assumption: layer export only, nothing renamed`, then edge-case assumptions, then TO-DOs, then `Question: what is <old name>?` for each UNKNOWN or low. Repeat the questions in your reply.

## Example (shortened)
```
## Pages: Home: Desktop, Phone
## Names: Home
  Hero headline (was Heading, high)
  Pricing card 1 (was Frame 8, medium)
    Pricing card 1 price (was Text 3, high)
  UNKNOWN (was Group 3)
## Variables: planned: heroHeadline (text), pricingCard1Price (number)
## Rules: Pricing cards share one structure (unverified; seen in Frame 8, Frame 9)
## Known gaps: Assumption: layer export only, nothing renamed
Assumption: Phone repeats Desktop content
TO-DO: Pricing card 1 price holds typed $900
Question: what is Group 3?
## Test result: FAIL (export only): swap an image: Group 3 unknown
```
