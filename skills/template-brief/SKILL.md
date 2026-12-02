---
name: template-brief
description: "Writes a template brief an AI can follow: clearly named layers, editable variables, short true rules. Use when asked to prepare, document or clean up a Framer or similar template for customers or AI editing, e.g. 'write a brief for this template', 'rename the layers', 'make this editable by AI'. Needs layer access (Framer MCP) or a layer list. Do not use for writing site copy, or when there is no layer access and no layer list (not even names) will be supplied."
---

# Template brief

**Preconditions (decide in this order)**
1. Framer MCP available: read layers, rename, create variables.
2. No MCP, but I gave a layer list (any list of layer names, with or without type, parent, sample text): continue. Do not rename or create anything; only write the files. Every role you cannot infer is UNKNOWN. Add to Known gaps: `Assumption: no MCP, names only`.
3. Neither: stop, write nothing, and ask me for a list with name, type, parent and sample text per layer.

If I mention a problem (e.g. "prices are typed in layers") but name no layers, treat it as case 2 or 3 by what I supplied, and write the TO-DO with the placeholder `<layer not named>`.

## Steps
1. **Names.** Rename by role in sentence case: `Hero headline`, `Pricing card 1`. Never `Text 14`. Infer the role only from parent, position, type and text. If you cannot, the new name is UNKNOWN, confidence low. Never invent a role. Table: `old name | new name | confidence`. High = role clear from content and parent; medium = from position only; low = guessed or UNKNOWN. Without MCP the new names are proposals.
2. **Variables.** Expose text, numbers and images as camelCase variables (`plan1Price`; prices as number). With MCP, create them. Without MCP, list them as `planned` in Variables. Copy typed straight into a layer: one Known gaps line per layer, `TO-DO: <layer> holds typed <what>`. Never state it as a rule.
3. **Rules.** At most 8. Mark `verified` only if you checked it in the layers or MCP this session, else `unverified`. A rule that is false today goes to Known gaps, not Rules. If no rule remains, write `None` under Rules.
4. **Test.** Pick 3 changes a buyer would make (add a page, change a price, swap an image).
   - With MCP: a fresh subagent does them using only brief.md. Pass = zero guesses. Log each guess under `Guesses`, fix the brief, repeat at most 3 times.
   - Without MCP: write per change what you would have to guess, run once, and stop. If any guess remains, report `Test: FAIL (no tools, 1 run)`.
   Always state which test was run.

## Output
Write to the current folder (or the folder I name), even if nothing was renamed.
- `brief.md`, sections in this order, none omitted: Pages (list, or `unknown: no layer access`), Names, Variables, Rules, Known gaps, Guesses (`None` if empty), Test result.
- `names-changed.md`: the step 1 table.
- Every UNKNOWN: add a line under Known gaps `Question: what is <old name>?` and repeat the questions in your reply so a non-interactive run still surfaces them.

A template with typed copy and no variables is in scope: list the typed copy as TO-DOs.

## Example (names only, no MCP; shortened)
```
## Pages: Home, Pricing
## Names: Hero headline, Pricing card 1, UNKNOWN (was "Frame 9")
## Variables: planned: heroHeadline (text), plan1Price (number)
## Rules: Prices come from variables (unverified).
## Known gaps: Assumption: no MCP, names only
TO-DO: Pricing card 1 holds typed price
Question: what is Frame 9?
## Guesses: None
## Test result: FAIL (no tools, 1 run): Frame 9 role unknown
```
