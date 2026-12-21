---
name: explain-3d
description: Builds an interactive explainer website (3D models, animated diagrams, charts, sliders) for a topic that is hard to grasp from text alone, after researching it across several sources and resolving or clearly laying out any disagreements between them. Use whenever the user types /explain-3d or /explain_3d, or asks to "explain visually", "show me in 3D", "make an interactive page/site so I understand X", "поясни наочно", "зроби сайт щоб зрозуміти", "покажи в 3D", or says a topic is too hard to understand by reading — for any field (physics, math, biology, history, economics, engineering, tech, finance). Use it even when they don't say "website" but clearly want a visual, explorable explanation of a concept.
---

# explain-3d — interactive explainer site for hard topics

The user learns best from pictures, charts and 3D models they can rotate and play with, not from walls of text. Your job: research the topic properly, then turn it into a single self-contained interactive web page where every hard idea has a visual the user can manipulate.

Two things make or break this skill:
1. **Correctness.** A beautiful page that teaches something wrong is worse than nothing. Research first, check facts against several sources, and be honest about disagreement.
2. **Visual-first.** Every key idea gets a visual that *does work* — the user changes a parameter and sees the consequence. Text supports the visuals, not the other way round.

Write the page and talk to the user in the language they wrote in (Ukrainian by default for this user).

## Workflow

### 1. Pin down the topic (briefly)
Figure out: what exactly is confusing, and the user's level (school / university / professional). If the request already makes this clear, don't ask — just state your assumption in one line and go. Ask at most one short question only if the topic is genuinely ambiguous (e.g., "entropy" — thermodynamics or information theory?).

### 2. Research
Use WebSearch / web fetching (or available research tools/skills such as deep-research if the topic is big). Aim for **at least 4–6 independent sources**, preferring in this order:
- primary sources: textbooks, peer-reviewed papers, standards, official docs, data from statistical agencies;
- reputable secondary: university course pages, encyclopedias (Britannica, Stanford Encyclopedia of Philosophy), established science outlets;
- popular articles/blogs only for intuition and analogies, never as the sole source of a fact.

While reading, keep a short working list of **claims**: each fact/number/explanation you plan to use + which sources support it. Note dates — for fast-moving topics newer sources usually win, but check.

If web access is unavailable, say so plainly, build from your own knowledge, and mark the page "не перевірено за джерелами" (not source-checked) rather than pretending.

### 3. Handle contradictions — this matters
When sources disagree, don't silently pick one. Classify the disagreement:

- **Resolvable** — one side is wrong or outdated (a popular myth, a misread number, an old estimate superseded by better data, a simplification taken too literally). Dig until you can show *why*: go to the primary source, check units/definitions/dates, see what the scientific consensus or most authoritative body says. On the page, state the correct version and add a "Поширена помилка" (common misconception) box explaining the wrong version and why people believe it.
- **Definitional** — sources use different definitions or measure different things (e.g., two "GDP" figures, nominal vs. real). Show both side by side and explain the difference — often with a toggle in the visual.
- **Genuinely open** — experts actually disagree (open science question, competing schools in economics/history/interpretation of quantum mechanics). Present the 2–3 main positions in a "Думки розходяться" (views differ) block: for each one — the claim, who holds it, the strongest evidence, the weak spot. Say which view is the majority/mainstream if there is one, and don't invent a consensus that doesn't exist.

Never hide uncertainty to make the explanation cleaner. Ranges and "we don't know yet" are fine content.

### 4. Plan the page
Before coding, sketch a plan (keep it in your head or a scratch note; show the user only if they asked to review first):
- **Hook**: one question or picture that makes the topic feel concrete.
- **3–7 sections**, building from simple to complex. Each section = one idea + one main interactive visual + 2–5 short paragraphs.
- For each section, choose the visual type. See `references/visual-patterns.md` for which visual fits which kind of idea (3D for spatial/structural things, animated diagrams for processes, charts for data and relationships, sliders for "what if" cause and effect).
- **Contradictions / debates** blocks where step 3 found them.
- **Check yourself**: 3–5 quick interactive questions (click an answer → instant explanation) at the end.
- **Sources** list with links, and which claim each supports.

Use 3D where it truly helps (geometry, molecules, orbits, anatomy, machines, fields, surfaces of functions, crystal lattices, architecture). For a topic with nothing spatial in it, don't force 3D — a great animated diagram or chart beats a gimmicky rotating cube. Most topics still benefit from at least one 3D or animated scene, so look for one (e.g., 3D surface of a function, 3D bar landscape of data, a timeline in 3D space).

### 5. Build the page
Start from `assets/template.html` — it already has the layout, a working Three.js scene with orbit controls, a slider wired to the scene, a Chart.js chart, a misconception box, a "views differ" block, a quiz and a sources list. Copy it, then replace the placeholder content. Keep its library loader and orbit control: they are what make the page work inside claude.ai.

Technical rules (they keep the page working everywhere):
- **One self-contained HTML file, libraries only from cdnjs.cloudflare.com.** In the regular Claude app (claude.ai, desktop, phone) the page is shown as an HTML artifact, and artifacts block scripts from every other CDN (jsdelivr, unpkg, esm.sh…) — a page built on them shows empty boxes. Use the template's `loadScript()` with cdnjs URLs first: Three.js **r128** (`three.js/r128/three.min.js`, global `THREE`), Chart.js 4.4.1, KaTeX 0.16.9, D3 7.8.5 (`d3/7.8.5/d3.min.js`) only if really needed. r128 has no OrbitControls on cdnjs, so use the template's `makeOrbit()`; don't use ES-module imports or import maps. Avoid APIs added after r128 (e.g. `CapsuleGeometry` does not exist there — build a capsule from a cylinder and two spheres). No build step, no `localStorage`/`sessionStorage` (artifacts block them).
- **Build 3D models procedurally** from Three.js primitives (spheres, cylinders, tubes, custom BufferGeometry, lines). Don't depend on external .glb/.obj files that may not exist. Label parts with HTML overlay labels or sprites so the user knows what they're looking at.
- **Every 3D scene**: rotate/zoom with `makeOrbit()`, a "reset view" button, good lighting, sensible default camera, `resize` handling, and pause rendering when off-screen (IntersectionObserver) so several scenes don't kill the laptop.
- **Interactivity with meaning**: sliders/toggles change real parameters of the model or chart, and a short live caption explains what just changed ("Зменшуємо масу → орбіта розширюється, бо…"). Formulas update live with values where it makes sense.
- **Images**: prefer drawn visuals (SVG/canvas/3D). Use external images only from stable, license-friendly sources (e.g., Wikimedia Commons) with credit; never hotlink something that may disappear without a fallback.
- **Readable**: dark-or-light clean theme, max ~70 characters per text line, big clear headings, mobile works (scenes stack, controls tappable). Formulas through KaTeX, not images.
- **Accuracy in visuals**: if a model is not to scale or is simplified, say so in a caption ("масштаб відстаней не дотримано"). Simplifications are fine; hidden ones are not.

### 6. Verify before delivering
Open the page in a headless browser (Playwright is usually available: `require('playwright')`, `chromium.launch()`), and check:
- no console errors; every canvas actually renders (take a screenshot and look at it);
- sliders/toggles change the visual;
- the quiz responds;
- every fact on the page traces to your claims list; every debate block names its sources.
Fix what's broken. If cdnjs is blocked in your environment, test with locally installed copies (`npm i three@0.128.0 chart.js@4.4.1 katex@0.16.9` and temporarily point the URLs at `node_modules`), then restore the cdnjs URLs in the delivered file.

In the regular Claude app there is usually no browser to test with. Then review the code carefully instead: every element id used in JS exists in the HTML, every library is loaded from cdnjs through `loadScript()` before use, no module imports, no storage APIs. If a code-execution sandbox is available, at least run `node --check` on the extracted script.

### 7. Deliver
Pick the delivery that fits where you are running:
- **Regular Claude app (claude.ai / desktop / phone):** create the page as an **HTML artifact** (type `text/html`) so it opens right in the chat, interactive. If the page is too long for one artifact, trim prose before trimming visuals. Optionally also offer it as a downloadable `.html` file if file creation is available.
- **Claude Code / environments with an artifacts or publishing tool** (e.g., claude-artifacts): read that tool's guide first and publish there so the user gets a link.
- **Otherwise:** save the `.html` file and send it / name its path so the user can open it in a browser.
- In chat, keep it short: what the page covers, the 1–3 most important findings, and **explicitly list any contradictions you found** and how you resolved them (or that views genuinely differ). Then offer: go deeper on a section, add more 3D, make it simpler/harder.

## Quality bar (check before you finish)
- Could the user understand the core idea by just playing with the visuals and reading the captions? If not, the visuals aren't doing their job.
- Is there at least one thing they can rotate or drag, and at least one "change a parameter, see the effect" interaction?
- Is every number sourced? Are disagreements visible on the page rather than smoothed over?
- Does it load without errors and look good on a phone?
