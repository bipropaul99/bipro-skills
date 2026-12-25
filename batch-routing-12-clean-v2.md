# Bipro skill share — routing batch 12 (cleaned)

All 12 are docs-only routing skills; full SKILL.md text below, with personal and work-history notes removed. Scripts/assets not included; audit upstream before any install.

---

## affectui-motion-routing

---
name: affectui-motion-routing
description: affectUI routing — handcrafted React UI/motion components for AI-product app screens, one file each, calm dark motion. Docs-only; Pro items are paid and outside repo.
---

# Affectui Motion Routing (added, X post skill hunt)

Source: https://github.com/flohoeller/affectui (MIT for repo contents; affectUI Pro components are paid/separate and NOT in repo, verified via web search).
Docs-only here; nothing cloned, installed, copied or run.
Never run upstream installers/scripts without auditing that
exact code first.

## Use for
App-UI mock screens, agent/run/tool-call UI beats, SaaS dashboard promo scenes needing polished dark UI components.

## Why it is not a duplicate
 Figma/AE UI work is brand-specific rebuild; affectUI adds ready React component mechanisms for generic AI-app promo screens.

## Guardrails
- Never use Pro/paid items without purchase; repo MIT items only, keep notice.
- Brand screen/text/colour swapped to real project; official logo/tagline only, no fake UI claims.
- Audit each component file before use; no MCP/installer run unreviewed.
- Render 60fps, 16:9 default (9:16 when directed); voice
  clearest, SFX clearly audible.

---

## agent-motion-kit-routing

---
name: agent-motion-kit-routing
description: Route hand-drawn annotation, particle burst, 2D physics, flat pseudo-3D and deterministic PIL motion components (digit roll, ticker, gauge, scramble text, camera presets) from SeemVakFir/agent-motion-skills into promo/explainer beats. Docs-only routing; audit upstream per project, never run its unpack/example scripts unreviewed.
---

# Agent Motion Kit Routing 

Source: https://github.com/SeemVakFir/agent-motion-skills
(public, MIT, verified on-page, commit f11497f;
upstream libraries/fonts/icons keep their own licences per its
NOTICE.md — Lucide ISC, Anton/Archivo Black OFL). Docs-only
here; nothing cloned, installed or copied. Never run
`unpack_assets.py`, example renders or `pip/npm install` from
upstream without auditing that exact code first; keep notices
per project. Example outputs/assets are mechanisms to rebuild
originally — never reuse upstream examples in user videos.

## Why it is not a duplicate
Installed skills cover Remotion/GSAP/Three engines and kinetic
type. This adds five named mechanisms the library lacked —
Rough.js hand-drawn annotation (2026 mixed-media/collage
trend), mo.js bursts, Matter.js rigid-body physics, Zdog flat
pseudo-3D without WebGL — plus a GPU-free deterministic PIL
component kit for vertical video.

## Mechanisms to borrow (pick one hero per scene)
1. **roughjs-handdrawn** — sketchy circles/arrows/underlines
   drawn over a real screenshot/photo (canvas raster). Marker
   highlight on the exact UI element; keep the screen itself
   clean and readable, annotation above it only.
2. **mojs-burst** — particle burst/swirl accent on a number or
   keyword landing. Serious only; pair with user-selected SFX,
   no cartoon confetti unless directed.
3. **matterjs-physics2d** — rigid-body falling/stacking
   metaphor for explainer beats (coins, cards, blocks).
   Deterministic seed; physics must settle before the line ends.
4. **zdog-flat3d** — rotating flat-shaded icon/object, no
   WebGL. Cheap 3D-feel logo/icon turntable; official logo
   only, never hand-drawn fake 3D brand marks.
5. **PIL motion kit (v3kit*)** — frame-deterministic Python
   components, 1080x1920, no GPU: digit-roll odometer,
   vertical ticker, before/after slider, progressive bars +
   threshold, whip/zoom-through/smash-glitch transitions,
   beat-snap, marker highlight, word-by-word captions, gauge
   readout, dot swarm, quad split, versus slam, card flip,
   scramble text, flip ranking, cinematic camera presets
   (dolly/orbit/crane/FPV/parallax as 2D transforms), living
   overlay grain/vignette. Caption safe zone respected
   (nothing drawn at y >= 1550 in its vertical layout).

## Determinism rule
Every component is a pure function of scene time `t` with a
fixed seed — same frame from same `t`, no state between
frames. Keep that property in any rebuild; it is what makes
parallel/out-of-order rendering safe.

## Guardrails
- Upstream kit is 9:16-first; user work is 16:9 unless
  directed — re-layout, do not stretch.
- No paid key/signup/spend. Fonts/icons per NOTICE licences.
- Numbers/stats shown by digit-roll/gauge must be real and
  sourced; no invented earnings or price talk.
- One hero mechanism per scene; hand-drawn + burst + physics
  stacked reads as clutter, not premium.

---

## animejs-routing

---
name: animejs-routing
description: Anime.js routing — declarative DOM/CSS/SVG kinetic motion for promo scenes, text and icon choreography rendered via HyperFrames/Remotion capture. Docs-only; audit upstream before install.
---

# Animejs Routing (added, X post skill hunt)

Source: https://github.com/juliangarnier/anime (MIT, verified via web search).
Docs-only here; nothing cloned, installed, copied or run.
Never run upstream installers/scripts without auditing that
exact code first.

## Use for
Kinetic typography, SVG line-draw, staggered card/icon entrances in a web scene that will be frame-captured for video.

## Why it is not a duplicate
GSAP skills already cover timelines; anime.js adds a lighter declarative stagger/easing vocabulary for short DOM/SVG beats. Prefer GSAP for complex scroll/timeline, anime.js for compact self-contained scene files.

## Guardrails
- Deterministic capture only: seek timeline by frame time, never rely on wall-clock playback when rendering video.
- Text never before voice; word pop in place, no slide-in for CC.
- No install/script run without auditing exact version; keep MIT notice.
- Render 60fps, 16:9 default (9:16 when directed); voice
  clearest, SFX clearly audible.

---

## bang-motion-routing

---
name: bang-motion-routing
description: Route an opener, promo, kinetic-type piece or SaaS demo to Bang Motion's continuous-world menu system — 10 brand-derived style directions x 19 opener concepts, style brief approved before code, single index.html that plays like video. Docs-only routing; audit upstream per project, never run its plugin installer.
---

# Bang Motion Routing 

Source: https://github.com/bangtutorial/bang-motion (public, MIT,
verified on-page). Docs-only here; nothing cloned,
installed or copied to add this. The plugin-marketplace install
route is never run; per project, audit any upstream file before
using it and keep the MIT notice.

## Why it is not a duplicate
Existing skills cover Remotion/HyperFrames mechanics, kinetic
type effects and SaaS scenes. This adds a *selection system* so
each promo is structurally different, not just re-skinned:
10 style directions x 19 opener concepts x 9 render families,
three candidates with one recommendation, chosen before code.
Idea/theory first, build only on confirmation, every promo unique.

## The anti-slideshow rules worth borrowing
- One continuous world, a camera that actually moves, a subject
  that persists across beats, text living inside the scene —
  never one section per idea with a fade between them.
- Look is derived from the project's own brand (palette/type
  each with a stated source); nothing inherited from a starter,
  nothing copied from a reference's scenes. Naming a style is
  enough; listing a reference's scenes produces a copy.
- Keep on-screen text short: an opener carries one feeling,
  an explainer one argument. Real logo/screenshots first;
  generated imagery only where no real asset exists, and never
  invent UI text, balances or brand claims.

## Example lanes
- Dark promo opener: cinematic-dark direction (near-black,
  particles, bloom only on objects, push-through camera) or
  poster color-block (giant cropped words slamming on the beat).
- SaaS/app promo: product-tour-with-claims or journey-inside-
  the-UI concept — real UI lifted out, camera zooms to what
  gets clicked; pair with phone-product-reel for real captures.
- Product/project promo: living-number (prize/stat milestone), object
  relay, logo-as-stage, before/after — one feature fully demoed
  beats a feature list.
- Kinetic announcement: pure-typography concept, 10-30s.

## Workflow
1. Brief: product, logo/site, audience, length, ratio.
2. Style brief: 3 concept candidates + 1 recommendation +
   palette with sources. User approves before any code.
3. Assets: real brand material first.
4. Build single index.html (autoplay/loop, scrub for review);
   capture key seconds and check frames against the rules
   before showing — no static/slow scenes, text never before
   voice, SFX matched per motion.
5. Deliver HTML, frame-export MP4, or re-time to supplied
   voice-over. New version = separate file.

## Exclusions
- Its After Effects / Higgsfield MCP path is a paid-key route:
  do not use. Muse cannot run After Effects here.
- Generated faces/logos in its gallery are fictional examples;
  never reuse upstream example assets in a posted video.
- QA: human voice clearest (~9-10 dB over music), master
  -14 LUFS, warn once on copyrighted music, caption in the
  video's language.

---

## blender-headless-routing

---
name: blender-headless-routing
description: Blender headless routing — GPL 3D suite driven via bpy Python for phone mockup, 3D logo/product render; local CPU slow, GPU rendering. Docs-only routing.
---

# Blender Headless Routing

Source: https://github.com/blender/blender (GNU GPL (README: GPL-3.0 as a whole; COPYING points to GPL text — renders/output are user's, do not redistribute modified Blender without GPL compliance), verified via web search).
Docs-only here; nothing cloned, installed, copied or run.
Never run upstream installers/scripts without auditing that
exact code first.

## Use for
Full 3D phone/product mockup, 3D logo tile, cinematic 3D scene where flat photo is not enough.

## Why it is not a duplicate
Other 3D skills mention Blender but no dedicated headless routing.

## Guardrails
- State realism ceiling before building; script-driven workflow, GPU rendering when needed.
- No cracked software; templates licence checked before use, no stockpiling.
- GPL: using Blender to render is fine; do not ship modified Blender code without source compliance.
- Render 60fps, 16:9 default (9:16 when directed); voice
  clearest, SFX clearly audible.

---

## blix-motion-pipeline-routing

---
name: blix-motion-pipeline-routing
description: Route a whole promo/contest edit through blixvip's five-stage motion pipeline (plan, assets, design, animate) plus its AE ExtendScript result-file bridge with PNG render loop, so edits do not look AI-generated. Docs-only routing; audit upstream per project, never copy/run unreviewed.
---

# Blix Motion Pipeline Routing 

Source: https://github.com/blixvip/skills (public, MIT, verified
on-page, commit f8d94ad). Docs-only here; nothing
cloned, installed or copied. Audit any upstream folder/script
before per-project use; keep the MIT notice. The repo's other
folders (memecoin-api, speed/timebox skills, Discord community)
are out of scope — never install them for video work.

## Why it is not a duplicate
Installed skills cover engines (Remotion/GSAP/Three), styles and
QA checklists. This adds a footage+script-first stage order with
quality gates between stages, and an AE debugging pattern
(result-file bridge + PNG render loop): seeing what AE actually
did instead of guessing.

## Stage order to borrow
1. **motion-plan** — script/transcript to shot-by-shot plan:
   which lines earn a visual, which stay bare, what each shot
   shows and how long it holds. Idea/story first, build on
   confirmation; every text line
   voiced, no multi-second voice gaps.
2. **motion-assets** — source/generate/conform real assets
   (palette from the footage itself, references, 3D/Lottie/SVG/
   textures/SFX) into one look before animating. Real website
   screenshots with zoom; SFX only from licensed sources.
3. **motion-design** — footage-derived palette, type pairing,
   five scene archetypes, layering for depth, anti-slop
   checklist. One palette/font, one hero per scene.
4. **motion-animate** — pop-blur-fade text, staggers, eased
   cameras, entrances, timing/easing tables (Remotion +
   HyperFrames/GSAP). Word-by-Word Pop in place, never slide-in
   for captions; components slide in from varying directions.
5. **motion-pipeline** — the runbook tying stages together:
   on-disk layout, engine choice, parallel shot builds, ship
   checklist. Use as the gate list, not as a replacement for
   video-qa / promo delivery checks.

## AE ExtendScript pattern (reference only)
- Result-file bridge: the script writes a result/error file the
  driver reads, so real AE errors surface instead of silent
  failure. PNG render loop: render a still, look at it, then
  continue — proof before claiming close/same-to-same.
- ES3 traps in ExtendScript break modern JS habits; check
  upstream notes before writing AE scripts.

## Guardrails
- No paid key/signup/spend; no Discord join needed.
- Brand logos/taglines official only; real screen inside the
  device, bottom navbar visible, no blur on screen.
- Claim no stage "done" without its gate evidence (plan file,
  conformed assets, frame stills, ship checklist).

---

## cinematic-fact-film-routing

---
name: cinematic-fact-film-routing
description: Route a longer cinematic promo/story film through a fact-checked production pipeline — brief, verified research, cold-open/acts/finale story, timeline.json as single source for picture+original numpy score, in-page layout probe QA (0 clipped/overlapping text), contact-sheet eye pass, 1080p master + 720p share copy. Docs-only routing; audit upstream per project, never run its setup scripts unreviewed.
---

# Cinematic Fact-Film Routing 

Source: https://github.com/mylxsw/cinematic-video-skill (public,
MIT, verified on-page, commit 0fbcccc). Docs-only
here; nothing cloned, installed or copied. Never run upstream
`tools/setup.sh` / `tools/build.sh` or clone-install without
auditing that exact code first; keep the MIT notice per project.
The bundled example film (unofficial company retrospective) and
template emblem are never reused in user videos.

## Why it is not a duplicate
Existing skills cover short promo beats and
voiceover scripting. This adds a *long-form fact-film pipeline*:
every on-screen date/number verified before it is animated, one
timeline file driving both picture and an original synthesised
score so cuts land on bar lines, and a measurable layout QA
gate. Serves story videos and project-history promos
where a wrong number/date loses credibility.

## Workflow to borrow
1. **Brief** — pin subject, end date = today (not model cutoff),
   tone, language, palette, length, deliverables.
2. **Research** — verify every on-screen date and number;
   search post-cutoff events; attribute self-reported claims
   ("the team says…") instead of stating them as fact.
3. **Story** — cold open → title → 4–6 acts with chapter cards →
   finale (impact grid, recap curve, manifesto line) → outro.
   Idea/story first, build on confirmation.
4. **Pacing** — text fully revealed by 40–60% of each scene,
   then a protected hold; cuts land on bar lines. (For short
   short promos compress holds; never slow/static.)
5. **Visuals** — scene archetypes, safe-area grid, brand tokens,
   one continuous reactive backdrop instead of per-scene resets.
6. **Score** — original numpy-synthesised, rhythm-first music
   (3-3-2 syncopation, offbeat bass, fills, snare-roll builds)
   generated from the same timeline: claim-safe alternative
   when no licensed track fits; warn on copyrighted music
   as usual. Voice stays clearest, ~9–10 dB above music, -14 LUFS.
7. **QA gate** — in-page layout probe: out-of-frame / clipped /
   spilled / overlapping text must be 0, plus a contact-sheet
   eye pass before render. Technical pass never replaces
   watching playback.
8. **Delivery** — 1080p master, 720p share copy under 50 MB,
   timeline document with sources kept with the project.

## Guardrails
- `timeline.json` is the single source of truth — change timing
  there, never hand-nudge picture and music separately.
- No paid key/signup/spend; Remotion licence terms still apply;
  fonts from Google Fonts (OFL) at setup, not redistributed.
- Brand logos/taglines official only; no invented facts, dates,
  numbers or endorsements — unverified = attributed or cut.
- Caption travels with the video in its own language.

---

## dolly-launch-video-routing

---
name: dolly-launch-video-routing
description: Route SaaS/app launch and promo videos to dolly, a public MIT Remotion agent skill (87 components, 8 one-line styles, 4 formats, real-app footage in 3D shots, render QA check for hook/stutter/dead-air/LUFS). Docs-only routing; audit before any clone, never run its installers unreviewed.
---

# Dolly Launch Video Routing 

Source: https://github.com/pvhuwung/dolly (public, MIT licence,
verified on-page; 87 components, 24 example videos,
8 styles, 4 formats). This skill is an original routing summary;
no upstream code is bundled here and no installer was run to add it.

## Why it fits our work
- Real footage, not mock-ups: records/scans real app recordings,
  finds still/change/sound moments, cuts them into 3D shots with
  windows/panes/phones floating under headlines. Real UI, big readable frame, no floating screenshot overlay.
- 87 components: templates (whole scenes), kinetic type, charts,
  drawings, voice with captions, backdrops, transitions. Each
  reads the style, fits any format, starts/leaves on given frames.
  Pick from its generated catalog; never guess a prop.
- Eight styles by one line in `brand.ts`: editorial, midnight,
  bold, swiss, soft, terminal, cinema, paper. Style takes brand
  colour and decides type entrance + scene changes. Dark
  promos: start from midnight/bold, then apply brand palette.
- Every format laid out for itself (16:9, 9:16, 1:1, 4:5), text
  kept clear of Reels/TikTok/Shorts overlay buttons. Nothing
  cropped from 16:9.
- Camera moves as keyframe pairs: `tiltIn`, `zoomIn`, `zoomOut`,
  `focus`, `pan`, `orbit`, `pushThrough`. Zoom exactly on target.
- Render QA (`npm run check`): hook motion in first second,
  stutter (repeated frame mid-move), dead air 2s+, one-frame cut
  list, loudness vs -14 LUFS / -1 dBTP, file format/size, loop
  seam. Run this style of check on every promo before delivery,
  even when the video was built without dolly.
- Sound restraint rule worth copying: whoosh only where the whole
  frame moves, at most one every 8s, music carries other cuts.
  (SFX clearly audible, max 2-3 layers — use restraint to
  avoid clutter.)

## Safety / licence gates
- Docs-only here. Before cloning upstream into a project, audit
  `SKILL.md`, `new.sh`, and `starter/scripts/` line by line.
- NEVER run the companion `observee` `./install.sh` unreviewed —
  safety-flagged. Audit it first.
- Example recordings and the logo in `starter/public/` are
  Termary's: replace with our own, never reuse in a posted video.
- Fonts are Google Fonts (OFL), icons lucide (ISC).
- Remotion itself: free for individuals/companies up to 3 people;
  larger companies need a company licence.

## QA rules
Idea/theory first, fresh script, voice clearest (~9-10 dB above
music, -14 LUFS master), one palette/one font/one hero per
scene, official brand tagline/logo only, warn on copyrighted
music, caption in the video's language.

---

## gifenc-export-routing

---
name: gifenc-export-routing
description: gifenc routing — fast JS GIF encoder for looping preview/export from canvas frames. Docs-only; audit upstream before install.
---

# Gifenc Export Routing

Source: https://github.com/mattdesl/gifenc (MIT, verified via web search).
Docs-only here; nothing cloned, installed, copied or run.
Never run upstream installers/scripts without auditing that
exact code first.

## Use for
Looping GIF preview of a promo beat, sticker/loop export, lightweight share preview when MP4 is too heavy.

## Why it is not a duplicate
No GIF-encode skill existed; ffmpeg covers video, gifenc covers in-browser/Node canvas-to-GIF without external binary.

## Guardrails
- GIF is preview only unless user asks final GIF; keep palette/quantization quality check, no banding on dark teal gradients.
- Respect copyrighted music/background rules — GIF carries no audio licence.
- Audit before install; keep MIT notice.
- Render 60fps, 16:9 default (9:16 when directed); voice
  clearest, SFX clearly audible.

---

## konva-canvas-routing

---
name: konva-canvas-routing
description: Konva routing — interactive 2D canvas scene graph for chart/diagram/editor-style beats and frame-rendered canvas animation. Docs-only; audit upstream before install.
---

# Konva Canvas Routing

Source: https://github.com/konvajs/konva (MIT (LICENSE text; GitHub detector may say Other due to KineticJS lineage notice), verified via web search).
Docs-only here; nothing cloned, installed, copied or run.
Never run upstream installers/scripts without auditing that
exact code first.

## Use for
Animated charts, trading diagram, node/flow canvas, draggable editor mock, whiteboard-style explainer frames.

## Why it is not a duplicate
No canvas scene-graph skill existed; threejs is 3D, Remotion is React DOM. Konva fills 2D canvas with transforms/events.

## Guardrails
- For video, render deterministic frames (set node attrs from frame number), do not record live interaction unless directed.
- Real data only for charts; no invented price/PnL numbers.
- Audit before install; keep MIT + lineage notice.
- Render 60fps, 16:9 default (9:16 when directed); voice
  clearest, SFX clearly audible.

---

## launch-film-gauntlet-routing

---
name: launch-film-gauntlet-routing
description: Route premium SaaS launch-film motion grammar, measured real-device hero motion and an independent-critic gauntlet QA loop from echris6/motion-video-kit into app promo builds. Docs-only routing; audit upstream scripts per project, never run them unreviewed.
---

# Launch Film Gauntlet Routing 

Source: https://github.com/echris6/motion-video-kit
(public, MIT for text/scripts/templates, verified on-page). Docs-only here;
nothing cloned, installed or copied. Never run its
scripts/ (frozen-time, loudness, contact-sheet, soften-sfx,
offline-mix, backtime-music) or templates without auditing
that exact code first. Reference films belong to their
owners — analysis/links only, never reuse their footage.
Market prices in upstream are a snapshot; re-verify
before quoting. Never present AI imagery as a real customer,
job or result.

## Why it is not a duplicate
Installed skills cover Remotion/GSAP/Three engines, kinetic
type and generic video QA. This adds: motion grammar distilled
from 28 professional SaaS launch films (6 rules + 16 reusable
mechanisms), measured product-hero realism, and a
builder≠judge gauntlet loop with item-by-item verification
ledger — self-check before delivery, never claim final early.

## Mechanisms to borrow
1. **Gauntlet loop** — builder never judges own render; fresh
   independent critic pass on the actual exported frames,
   item-by-item QA checklist (voice
   timing, SFX picks, text colour, screen lock), ledger of
   pass/fail before delivery. Partial = say %.
2. **Motion grammar** — 6 rules + 16 mechanisms from launch
   films; pick one hero mechanism per scene, restraint over
   stacked clutter, pacing numbers as starting points.
3. **Product hero realism** — match a real device's motion
   frame-by-frame: measured angle keys + monotone cubic,
   locked camera, screen continuity/frost, deterministic
   accumulation motion blur, lights reveal angle without
   flashing. For /app 3D phone shots: real screen
   inside phone, no wiggle, zoom exactly on target.
4. **Quality bar (measurable)** — frozen-time detection,
   loudness (-14 LUFS target), contrast,
   brand colour checks before delivery.
5. **Audio rules** — back-time a real track so its own ending
   lands on the end card, one continuous piece, cuts on its
   beat; clean SFX on every small move, hero moments clearly
   audible, from licensed sources only.
6. **Three.js patterns** — deterministic seekable scenes,
   exploded layers with projected callouts, photos pinned in
   3D context, realism checklist. Official logos only, never
   hand-drawn fake 3D brand marks.

## Guardrails
- No paid key/signup/spend; HyperFrames optional, principles
  are renderer-agnostic (Remotion/AE template routes fine).
- Business-offer/price-anchor playbook: verify eligibility,
  fees and payout before any claim; no invented numbers.
- One hero per scene; gauntlet findings fixed one named
  element at a time when user is directing corrections.

---

## lume-3d-html-routing

---
name: lume-3d-html-routing
description: LUME routing — declarative GPU 3D HTML custom elements on Three.js for markup-editable 3D phone/product scenes. Docs-only; audit upstream before install.
---

# Lume 3D Html Routing (added, X post skill hunt)

Source: https://github.com/lume/lume (MIT, verified via web search).
Docs-only here; nothing cloned, installed, copied or run.
Never run upstream installers/scripts without auditing that
exact code first.

## Use for
3D phone tilt, floating app cards, product hero where scene is edited as HTML markup instead of imperative Three.js.

## Why it is not a duplicate
threejs-* skills cover imperative engine API; LUME adds declarative element scene authoring, faster for simple hero scenes.

## Guardrails
- Flat photo is not 3D — state ceiling; real screen inside device, navbar visible, no white corners.
- Deterministic frame seek for video capture; check WebGL render path.
- Audit before install; keep MIT notice.
- Render 60fps, 16:9 default (9:16 when directed); voice
  clearest, SFX clearly audible.
