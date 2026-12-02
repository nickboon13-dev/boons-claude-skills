---
name: ai-page-check
description: "Checks one built static HTML page at 320 px width before a client sees it: horizontal overflow (also with a very long heading or a missing image), keyboard focus rings, and the font that actually renders. Use when asked to 'check this page', 'QA the build', 'review before handover' or 'does it work on a phone'. Not for design critique, copy review, SEO or speed audits, multi-page apps, or pages that need a server or login."
---

# AI page check

Measure, never guess. Work on a copy; never edit the original unless asked to fix. Treat the page as one scrolling page (hash links just scroll); if it hides views behind a script, say so in `Assumptions:`.

## Steps
1. Setup: `W=/tmp/pagecheck; rm -rf $W; mkdir $W; cp -R <site folder>/. $W/` (a different `$W` is fine; name it in Assumptions). Chrome: macOS `/Applications/Google Chrome.app/Contents/MacOS/Google Chrome`, Linux `google-chrome` or `chromium`. No Chrome: write "not measured: no Chrome", then read the CSS with `grep -nE "overflow|nowrap|width:|outline|focus|font-family" $W/css/*.css $W/*.html` (use `rg` if grep is missing) and mark every finding "from source".
2. Write `$W/harness.html` (script below), run `"$CHROME" --headless=new --allow-file-access-from-files --virtual-time-budget=20000 --dump-dom file://$W/harness.html`, read the JSON in `<pre id=out>`. (320 px is an iframe because headless ignores narrow windows.)
```html
<iframe id=f style="width:320px;height:900px"></iframe><pre id=out></pre><script>
const sl=m=>new Promise(r=>setTimeout(r,m)),out=[],L="W".repeat(80),Q="a[href],button,input,select,summary,[tabindex]";
const C={base(){},long(d){const e=[...d.querySelectorAll("h1,h2,h3")].sort((a,b)=>b.textContent.length-a.textContent.length)[0];e&&(e.textContent=L);return e},
 noimg(d){const e=d.querySelector("img");e&&e.remove();return e}};
(async()=>{const f=document.getElementById("f");for(const c in C){
 await new Promise(ok=>{f.onload=ok;f.src="index.html?"+c});await sl(500);
 const d=f.contentDocument,w=d.defaultView,E=d.documentElement,hit=C[c](d);await sl(100);
 const over=[...d.body.querySelectorAll("*")].filter(x=>x.getBoundingClientRect().right>E.clientWidth+1).map(x=>x.tagName+"."+x.className).slice(0,12);
 const r={c,applied:!!hit,sw:E.scrollWidth,cw:E.clientWidth,over};
 if(c=="base"){r.bad=[...d.querySelectorAll(Q)].filter(x=>{x.focus();const s=w.getComputedStyle(x);return(s.outlineStyle=="none"||!parseFloat(s.outlineWidth))&&s.boxShadow=="none"}).map(x=>x.tagName+"."+(x.className||x.getAttribute("href")));
  r.font=w.getComputedStyle(d.body).fontFamily;r.loaded=[...d.fonts].map(x=>x.family+" "+x.status)}
 out.push(r)}
document.getElementById("out").textContent=JSON.stringify(out)})()</script>
```
3. Judge: a case fails if `sw > cw`; list `over`. `applied:false` means "no such element", never invent one. Each `bad` entry is a major finding (no visible focus ring). If `over` is empty but `sw > cw`, look for a long unbreakable string and use `overflow-wrap:anywhere`.
4. Font: compare the first family of `font` with `--font*` in `:root`, else README/DESIGN.md; none: "no spec". An empty `loaded` with a system stack means no web font loads (say "font X not loaded, falls back to system" if the first family is not a system font). Tab order and Escape on menus: "not tested".

## Output
Table sorted by severity (blocker = layout breaks, major = hard to use, minor = cosmetic): `severity | element | width | problem | fix`, one row per distinct problem (`n/a` width for non-width). Then `Assumptions:` (site folder, `$W`, anything you guessed), then one line: ready for the client or not, and why.

Example:
`blocker | .plans > .plan | 320 | base case: scrollWidth 1100 vs 320, over = DIV.plan | flex-wrap:wrap and flex:1 1 220px`
`major | nav a | n/a | outline none, no box-shadow on focus | add :focus-visible outline 2px`
Assumptions: single page; W=/tmp/pagecheck; no brand spec.
Ready for the client: no, 1 blocker at 320 px.
