---
name: ai-page-check
description: "Checks a built static HTML page before a client sees it: awkward content (long text, missing image, single-item list), true 320 px layout width per route, keyboard focus rings, loaded fonts. Use when asked to 'check this page', 'QA the build', 'review before handover' or 'does it work at 320 px'. Not for design critique, copy review, SEO or performance audits, or pages that need a server or login."
---

# AI page check

Report what you measured. Never edit the original: work on a copy. If you may not edit the page, skip step 5. End the report with an `Assumptions:` line listing every choice below that you had to make (routes found, name selector used, brand spec source, work dir). Never guess silently.

## Preconditions
- `$CHROME`: macOS `/Applications/Google Chrome.app/Contents/MacOS/Google Chrome`; Linux `google-chrome` or `chromium`. If none exists, write "not measured: no Chrome" for steps 1 to 3 and 5, and do step 4 by reading the source.
- `$WORK` = `/tmp/pagecheck` (use another directory if told; name it in Assumptions). Copy the page and its sibling asset folders into it (symlinks are fine), or relative images break.
- Routes: the home view (`""`) plus every `id` that is an `href="#id"` target AND sits on an element with class `page`, `[hidden]` or `<section>`. Views are shown either by `:target` or by a script on `hashchange`; loading `index.html#<id>` handles both. If the route element still has no layout box after load, click `a[href="#<id>"]` in the iframe; if still hidden write "route not reachable: not measured". No hash links: one route, `""`.
- Scope: every case and check runs inside the route element `R` (the element with that id, else `body`). Hidden pages are tested only in their own route.

## Steps
1. **Width and awkward content (one harness run).** Write `$WORK/harness.html` with the script below, set `ROUTES`, then run
   `"$CHROME" --headless=new --allow-file-access-from-files --virtual-time-budget=120000 --dump-dom file://$WORK/harness.html` and read JSON from `#out`. (Headless ignores `--window-size` below 500, hence the 320 px iframe.)
```html
<iframe id=f style="width:320px;height:900px"></iframe><pre id=out></pre><script>
const ROUTES=[""],W="W".repeat(80),sleep=m=>new Promise(r=>setTimeout(r,m)),out=[];
const Q="a[href],button,input,select,[tabindex]";
const CASES={base(){},
 h(R){const e=[...R.querySelectorAll("h1,h2,h3")].sort((a,b)=>b.textContent.length-a.textContent.length)[0];e&&(e.textContent=W);return e},
 li(R){const e=R.querySelector("li")||R.querySelector("[class*=card] :is(h2,h3,h4)");e&&(e.textContent=W);return e},
 img(R){const e=R.querySelector("img");e&&e.remove();return e},
 one(R){const l=[...R.querySelectorAll("ul,ol")].find(l=>l.children.length>1);l&&[...l.children].slice(1).forEach(c=>c.remove());return l},
 name(R){const e=R.querySelector("[class*=name],[class*=author],[itemprop=name],[rel=author],cite");e&&(e.textContent=W);return e}};
(async()=>{const f=document.getElementById("f");
for(const r of ROUTES)for(const c in CASES){
 await new Promise(ok=>{f.onload=ok;f.src="index.html?"+c+"#"+r});await sleep(300);
 const d=f.contentDocument,w=d.defaultView,E=d.documentElement,R=(r&&d.getElementById(r))||d.body;
 if(r&&!R.getClientRects().length){const a=d.querySelector('a[href="#'+r+'"]');a&&a.click();await sleep(200)}
 if(r&&!R.getClientRects().length){out.push({r,c,skip:"route not reachable"});continue}
 const hit=CASES[c](R);await sleep(100);
 const sa=x=>{for(let a=x.parentElement;a;a=a.parentElement)if(/auto|scroll/.test(w.getComputedStyle(a).overflowX))return 1};
 const over=[...R.querySelectorAll("*")].filter(x=>x.getBoundingClientRect().right>E.clientWidth+1&&!sa(x)).map(x=>x.tagName+"."+x.className).slice(0,5);
 const wide=[...R.querySelectorAll("*")].filter(x=>x.scrollWidth>x.clientWidth+1&&!/auto|scroll/.test(w.getComputedStyle(x).overflowX)).filter((x,_,A)=>!A.some(y=>y!=x&&x.contains(y))).map(x=>x.tagName+"."+x.className).slice(0,3);
 const rec={r,c,applied:!!hit,sw:E.scrollWidth,cw:E.clientWidth,over,wide};
 if(c=="base"){const v=[...R.querySelectorAll(Q)].filter(x=>x.offsetParent);rec.focus={visible:v.length,total:R.querySelectorAll(Q).length,bad:v.filter(x=>{x.focus();const s=w.getComputedStyle(x);return(s.outlineStyle=="none"||!parseFloat(s.outlineWidth))&&s.boxShadow=="none"}).map(x=>x.tagName+"."+x.className)};
  rec.rules=[...d.styleSheets].flatMap(s=>{try{return[...s.cssRules]}catch(e){return[]}}).some(x=>/:focus|outline/.test(x.cssText||""));
  rec.font=w.getComputedStyle(d.body).fontFamily;rec.fonts=[...d.fonts].map(x=>x.family+" "+x.status)}
 out.push(rec)}
document.getElementById("out").textContent=JSON.stringify(out)})()</script>
```
   Per route and case: pass if `sw <= cw`. A case with `applied:false` gets one line "no <case> component" (never invent one). On fail list `over`. If `over` is empty, the culprit is the unbreakable string in `wide` (deepest element whose `scrollWidth > clientWidth`); fix with `overflow-wrap:anywhere`.
2. **Keyboard.** From `rec.focus` of each route's `base` record: report `visible of total` (hidden elements are counted in their own route, never focused here). Each `bad` entry is a major finding. `rules:false` means no focus or outline rule: report "relies on default ring, check contrast". Menu open/Escape and tab order: write "not tested" unless a real browser tool pressed Tab and Escape.
3. **Fonts.** Use the home route's `font` and `fonts`. Brand spec, in order: README.md or DESIGN.md font lines, `:root` `--font*` variables, a CSS `/* */` comment naming a font (ignore HTML comments); none: "no spec". With a spec, compare the first family; else report as found. Empty `fonts` with a system stack = "system fonts, nothing loaded", a finding only if the brief asked for a web font.
4. **Fix loop (only if you may edit).** Screenshot with `"$CHROME" --headless=new --screenshot=$WORK/before.png --window-size=500,900 file://$WORK/index.html` (320 px: screenshot the harness with `--window-size=500,900`). Fix, rerun step 1, screenshot again. Maximum two rounds, then report what remains.

## Output
Table sorted by severity (blocker = breaks layout or unusable, major = hard to use, minor = cosmetic):
`severity | route | element | width | problem | fix`
One row per distinct problem; list routes in the route column ("all" only if every route was measured). `n/a` in width for non-width problems. Then `Assumptions:` line, then one line: ready for the client or not, and why.

Example:
`blocker | #work, #about | .hero h1 | 320 | h case: scrollWidth 1346 vs 320, over empty, wide = h1.hero | overflow-wrap:anywhere on .hero h1`
`major | all | a.btn | n/a | outline none, no box-shadow on focus | add :focus-visible outline 2px`
Assumptions: 2 routes (#work, #about) from href targets; no name component found with the default selectors; no brand spec; WORK=/tmp/pagecheck.
Ready for the client: no, 1 blocker at 320 px.
