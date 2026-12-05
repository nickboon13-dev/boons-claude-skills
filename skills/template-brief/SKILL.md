---
name: template-brief
description: "Turns a template's layer export into one brief.md: a per-layer table with new role names, planned variables and types, confidence, and a dry-run edit test, so a buyer or an AI can edit the template. Use when asked to 'write a brief for this template', 'rename the layers', 'make this editable by AI', or when given a layer export or layer list of a Framer or similar template. Not for writing site copy, not for renaming in the design tool, and not when no layer list or export is supplied: then ask for one and write nothing."
---

# Template brief

Input: a layer export (JSON) or pasted layer list. Output: one file, `brief.md`, in the current folder. Nothing is renamed in the design tool; all names and variables are proposals.
## Steps
1. **Read.** Print the tree, one indented line per node:
   - `python3 -c 'import json,sys
def w(n,d=0):
 if isinstance(n,dict):
  if "name" in n: print("  "*d+" | ".join(str(n.get(k,"")) for k in ("name","type","text","src"))); d+=1
  for v in n.values(): w(v,d)
 elif isinstance(n,list):
  for v in n: w(v,d)
w(json.load(open(sys.argv[1])))' FILE`
   - No python: `jq -r '.. | objects | select(has("name")) | [.name,(.type//""),(.text//""),(.src//"")] | join(" | ")' FILE` (flat, so take parents from the JSON).
   - Pasted list: use as is. Anything that is only a page or breakpoint (`Desktop`, `Tablet`, `Phone`) is not a layer.
2. **Sections.** Fixed vocabulary only: Nav, Hero, Logos, Features, Pricing, Testimonials, FAQ, CTA, Contact, Footer, Other. Pick by a keyword in the text/name, else by content (`$` amounts = Pricing; headline + button at the top = Hero; last block with links = Footer). A top-level image with no parent joins the section named in its `src`/name, else the section just before it in reading order.
3. **Names.** `<Section> <item n> <part>`, sentence case, parts only `headline`, `text`, `price`, `label`, `image`, `link`, `button`. Number repeated items 1.. in reading order; the first text in a section is `headline`, the second `text`. Never `Text 14`.
4. **Variables.** Every text, number, image and link gets `<section><Item n><Part>` in camelCase, status `planned`. Type is one of text, number, image, link. A button is one layer (`Hero button`) with two variables, `heroButtonLabel` (text) and `heroButtonLink` (link). Prices are number only; `$` and separators stay fixed text. Typed copy is fine: add `TO-DO: <layer> holds typed <what>`.
5. **Confidence (fixed rule).** high = the layer's own name, text or `src` states the role (`Button`, `USD 900`, `hero.jpg`); medium = role comes from parent, siblings or position; low = one weak clue; UNKNOWN = no name, text, src or children to go on (new name `UNKNOWN`).
6. **Rules.** Max 3, each `<rule> (unverified; seen in <layer>)`, only if visible in the export (repeated cards share one structure, number-like text in price layers). None: `None`.
7. **Test (dry run).** Buyer changes: change a price, swap an image, edit the headline. Each must resolve through the table to a layer and a variable. All three: `PASS (export only, not run in the tool)`; else `FAIL (export only): <change>: <blocking layer>`. Run once, no retry.
8. **Assumptions.** Anything unclear: ONE line `Assumption: <what you assumed>`, then go on.

## Output (`brief.md`, sections in this order, none omitted)
- `## Pages`: `<page>: <breakpoints>`, from that page's own list, else the export's top-level list, else `Desktop`.
- `## Layers`: table `layer | new name | variable | type | confidence`, grouped by page, in tree order, containers included (variable `-`).
- `## Rules`, `## Known gaps`, `## Test`.
- Known gaps: `Assumption: layer export only, nothing renamed`, `Assumption: Phone repeats Desktop content` (if breakpoints), other assumptions, TO-DOs, then `Question: what is <old name>?` per UNKNOWN or low. Repeat the questions in your reply.

## Example (shortened; Frame 12 = Hero, Group 3 = Pricing, Image 5 = hero.jpg)
```
## Pages
Home: Desktop, Phone
## Layers
Home
| Frame 12 | Hero | - | - | medium |
| Text 14 | Hero headline | heroHeadline | text | medium |
| Button | Hero button | heroButtonLabel, heroButtonLink | text, link | high |
| Frame 9 | Pricing card 2 | - | - | medium |
| Text 24 | Pricing card 2 price | pricingCard2Price | number | high |
| Image 5 | Hero image | heroImage | image | high |
## Rules
Pricing cards share one structure (unverified; seen in Frame 8, Frame 9)
## Known gaps
Assumption: layer export only, nothing renamed
Assumption: Phone repeats Desktop content
TO-DO: Pricing card 2 price holds typed USD 1,800
## Test
PASS (export only, not run in the tool)
```
