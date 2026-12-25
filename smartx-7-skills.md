# SmartX 7 skills for Bipro


## open-mograph-routing

---
name: open-mograph-routing
description: Route a promo, kinetic-type, SaaS/app-UI or logo video through Open Mograph's storyboard-first system — brief to storyboard, carry-speed/contact/hold timing decisions, 14 style blueprints, storyboard validation and preflight stills before render. Docs-only routing; audit upstream per project, never run its installers or MCP server unreviewed.
---

# Open Mograph Routing (added 2026-12-22, auto skill-hunt)

Source: https://github.com/Chrixtia/open-mograph (public, MIT,
verified on-page 2026-12-22, commit cf4fdb5). Docs-only here;
nothing cloned, installed or copied. Never run `npx skills add`,
`npm ci/build/sync`, or the `@open-mograph/mcp` server without
auditing that exact code first; keep the MIT notice per project.
Upstream showcase/example assets are never reused in user videos.

## Why it is not a duplicate
Existing skills cover Remotion mechanics, kinetic effects and
style selection (bang-motion-routing). This adds a *timing
grammar + validation gate*: every beat is explicitly classed as
carry-speed (motion passes through), contact (something lands/
hits) or hold-still (protected reading time), the storyboard is
validated before code, and preflight stills are inspected before
a draft render. That directly serves the house QA rules: text
never before voice, readable holds, no slow/static scenes,
self-check before delivery.

## Workflow to borrow
1. Brief first: preserve exact copy, facts, brand choices and
   exclusions; turn vague words into one action + one payoff.
   Missing/conflicting facts get one focused question (matches
   idea-first-in-Bengali, build on confirmation).
2. Storyboard with per-beat timing class (carry / contact /
   hold) and a sound plan (cue per contact, silence protected
   under holds).
3. Pick one of the 14 style blueprints by mechanism, not look:
   OS/Bento UI, kinetic typography, 3D product launch, Swiss/
   neo-brutalist grid, dataviz/editorial map, SaaS launch,
   vertical shorts, editorial collage, lyric UI, logo animation,
   seamless loop, anime MV, sports broadcast, isometric explainer.
4. Validate the board (direction required; flag repeated choices
   vs the previous video so each promo stays unique).
5. Preflight stills -> inspect -> half-size draft -> watch ->
   master render -> audit against the board (timing, readability,
   continuity, visual defects). Technical checks never replace
   watching playback.

## Motion notes worth borrowing
- C1 through-velocity splines and analytical springs so joins
  carry speed instead of stopping dead between scenes.
- Morphing containers and locked optical zoom (zoom target
  stays optically centred; no drift/wiggle).
- Seeded procedural Foley (paper/wood/water) + frame-based cue
  sheets at 48 kHz when a realistic serious SFX is missing —
  synthesise per project, keep varied, never repeat one cue.

## Guardrails
- Default 1080x1080/60fps upstream; user work is 16:9 (or 9:16
  when directed) at 60fps — set format from the brief, not default.
- No paid key/signup/spend; Remotion licence terms still apply.
- Brand logos/taglines official only; blueprint looks are
  mechanisms to rebuild originally, never copied scenes.


## motioncraft-voice-sync-routing

---
name: motioncraft-voice-sync-routing
description: Route Whisper word-timing voice-synced text, beat-grid entrance snapping, synthesized licence-free music/SFX presets and final-pixel QA from ahmdd4vd/MotionCraft into Remotion promo builds. Docs-only routing; never run its npx installer or CLI scripts unreviewed.
---

# MotionCraft Voice-Sync Routing (added 2026-12-25, auto skill-hunt)

Source: https://github.com/ahmdd4vd/motioncraft/blob/HEAD/README.md
(public, MIT per README "MIT - see LICENSE", verified
2026-12-25; Remotion keeps its own licence — free for
individuals/small companies). Docs-only here; nothing
cloned, installed or copied. Never run
`npx skills add ahmdd4vd/motioncraft`, its motioncraft.mjs
CLI, doctor/check-update or yt-dlp reference downloads
without auditing that exact code first. Upstream template/
styles are mechanisms to rebuild originally — never reuse
upstream example assets in user videos.

## Why it is not a duplicate
Installed skills cover captions, beat-sync editing and
ducking separately. This adds one measured loop tying them:
word-level voice alignment driving text appearance, beat-grid
snapping, original synthesized audio, and final-pixel QA —
matching the user's hard rules (text never before voice,
every text line voiced, no multi-second voice gaps).

## Mechanisms to borrow
1. **Voice-synced text** — Whisper (faster-whisper) word
   timings, pause-based phrase fallback; words appear exactly
   when spoken. Always read back transcript; TTS mispronounces
   brand names — fix phonetically and regenerate that line.
2. **Beat-grid snap** — entrances/big moments land on beat or
   drop (upstream target within ~80ms); timeline built from
   words.json + beatgrid.json, not hand-guessed delays.
3. **Synthesized music/SFX presets** — original licence-free
   beds generated in code, CC0 only otherwise; never licensed
   tracks. User SFX rule still wins: only user-selected
   Airy UI Dissolve / Crisp UI Blip unless user picks more;
   synthesized presets are audition candidates for the picker,
   not replacements.
4. **Mix targets** — -14 LUFS, -1 dBTP, music under voice
   (user rule: voice ~9-10 dB above music, music rises in
   gaps, drop on brand reveal).
5. **Final-pixel QA** — check exported pixels, not previews:
   phone-size text readability, overlap/collision flags,
   9:16 UI-zone intrusion, subtext normal weight and clear
   against background. Loop: brief → research → script →
   voice → music/SFX → build → QA → render → feedback.

## Guardrails
- No paid key/signup/spend; Node 18+/Remotion per project
  only after audit. yt-dlp reference downloads: reference
  analysis only, never reuse downloaded footage/music.
- Numbers/stats shown must be real and sourced.
- 16:9 default for user work; re-layout vertical presets,
  do not stretch.


## device-frame-stage-routing

---
name: device-frame-stage-routing
description: Stage a phone/tablet as a rigid physical prop in HyperFrames with the real UI sealed inside the bezel — logical 390x844 screen scaled uniformly, safe-area for island/notch, rise-settle-hold envelope, screen animation only after the device settles. Docs-only routing to the Apache-2.0 Device Frame Stage primitive; audit before copying per project.
---

# Device Frame Stage Routing (added 2026-12-21, auto skill-hunt)

Source: https://kuchi.kalarislabs.com/components/device-frame-stage
(Apache-2.0 HTML/HyperFrames component, verified on-page
2026-12-21). Docs-only here; no upstream code copied to add
this. Per project, audit the source before use and keep the
Apache-2.0 licence notices with any copied file.

## Gap this fills
phone-product-reel covers capturing real UI at phone size;
phone-tap-highlight covers tap indicators. Neither fixes the
recurring composite failures: screen bleeding outside the
bezel, blur box/patch edges, nav labels at mismatched size or
baseline, ghost/double hand. This primitive's geometry laws
prevent them structurally instead of by patching frames.

## The laws
- Phone is a physical scene prop, not a screenshot border: it
  rises, settles, idles and holds as one rigid body. No
  spinning hardware reveal, glare sweep or lens tour.
- Screen content is authored in logical pixels (phone
  390x844, tablet 768x1024) and scaled *uniformly* to the
  actual screen box — one scale factor, so text, nav labels
  and icons can never stretch or drift off a shared baseline.
- Screen slot is clipped inside the bezel with its own corner
  radius and inner edge; nothing renders outside the frame,
  so no blur patch or double edge is ever needed.
- Cutout (none/island/notch) must match the screen content's
  safe area; top padding grows for island/notch so headers
  never collide with the cutout.
- Envelope: fixed rise-and-settle in (~1.08s: pre-roll, rise
  past rest, settle), elastic idle hold that stretches to the
  scene length, fixed sink out. Screen content starts
  animating only at the device-settled sync point — never
  while the phone is still moving into place.
- One soft settle SFX cue at that sync point, mixed by the
  host scene; the primitive itself stays silent. Rotate the
  settle sound, never repeat one clip through a video.

## Use rules
- Real app UI only inside the slot: captured screenshots or a
  faithful reconstruction checked against the actual app
  (tab names, labels, icons). Never invent UI text.
- Hand/finger, when present, is one solid original element at
  its exact tap position — never flat, ghosted or doubled;
  if it cannot be seated cleanly, drop the hand and use a
  tap-ring instead.
- Before delivery, frame-check at least 5 times: screen fully
  inside bezel, nav one size/colour/baseline, no blur box,
  patch, double edge or ghost text, cutout clear of headers.
- Works as a mountable HyperFrames sub-composition filling
  whatever host box it is given (slot to full frame); size
  the host, not the device.


## sfx-kit-cc0-routing

---
name: sfx-kit-cc0-routing
description: Route promo SFX to Wyzowl SFX Kit, 320 code-synthesised CC0 WAV sounds with per-sound sync point, use/avoid notes and under-voiceover level metadata, for frame-accurate placement under voice. Docs-only routing; download per project, no bulk bundle.
---

# SFX Kit CC0 Routing (added 2026-12-20, auto skill-hunt)

Source: https://toolscout.space/datasets/sfx-kit and
github.com/wyzowl/sfx-kit (verified on-page 2026-12-20).
320 original sounds, WAV 48kHz/24-bit, 67 MB total, synthesised
by code (no recordings/samples), CC0 1.0: commercial use, no
credit required. Docs-only here; nothing downloaded to add this.

## Why it beats a plain pack
Every sound carries a record in `sounds.json`: what it is,
`use_for` / `avoid_for`, tags, length, `fits_seconds`, sync point,
loudness, `under_voiceover_db`, tuning, what it layers with.
`GUIDE.md` maps on-screen moments to sounds; `catalogue.md` is
one line per sound for choosing.

Placement rule: start the sound at (moment − `sync.at`) so its
sync point lands exactly on the visual hit. Level rule: sounds
are loudness-matched; drop by `under_voiceover_db` under speech.
This is the frame-accurate sync + clear-under-VO house rule,
pre-measured.

## Sigma/promo-relevant lanes (counts verified 2026-12-20)
- Whooshes 9, swishes/zips 9, reverse whooshes 6, risers/fallers
  12 — transitions, build into reveal/cut.
- Impacts 12, cinematic hits 8, booms/bass 15 (sub drops, 808s,
  rumbles) — title slam, logo land, scene change.
- Pops 9, appear/vanish 6, shape changes 8 — chip/word pop,
  icon morph. Serious sigma only; skip cartoon-leaning variants.
- Interface 36, keyboard 15, phone 5, notifications 28, tones 8,
  shimmers 9 — app UI taps, success ding, highlight steps.
- Logo stings 14 — end card / brand reveal signatures.
- Money 7, digital 20, data 12 — coin/card-pay, glitch/scan,
  count-up and number landing for stat/prize scenes.

## Standard
Peaks at or under −3 dBTP, trimmed close on silence, low end cut
except bass sounds (nothing rumbles under voice). Mono or centred
stereo, never panned.

## Use rules
- Download per project only (`hf download wyzowl/sfx-kit
  --repo-type dataset --local-dir sfx-kit`, or pick single files
  from GitHub); do not bulk-bundle into the skill library.
- Claim-safe first choice alongside FrameClip/EditClips when a
  posted video must avoid claims; existing 283-clip library
  (licence unknown) stays for variety with the standing warning.
- Max 2-3 SFX layers, rotate variants, never repeat the same
  clip in one video, voice clearest, master −14 LUFS.


## sfx-cc0-kenney-routing

# SFX CC0 Kenney Routing

Use for promo / card-payment UGC short videos (Bitget Wallet Card work).

## What it does
Route to Kenney CC0 interface/impact sounds: pop, whoosh, cash, ding. Download per project, verify CC0 page, no attribution needed.

## Rules
- Docs-only skill: no installer, no paid key, no unreviewed code execution.
- Real footage stays real: no fake UI, no card number/CVV/balance, no invented brand tagline.
- Bitget theme when relevant: Light Cyan #00F0FF, Dark Navy #001F29, white text, single-arrow logo unmodified.
- SFX at every motion/scene change, clearly audible, max 2-3 layers, serious sigma/promo sounds only.
- QA before delivery: hook in first 2s, captions sound-off legible, payment moment clear, cashback wording 'up to' if used, -14 LUFS.

## Source / licence audit
Kenney CC0 via capsai.co library listing. Audited 2026-12-18: public source, licence as stated, no installer run, no paid key path used. Copy code only per project after re-auditing the exact file.


## motion-graphics

---
name: motion-graphics
description: Use when the user wants a motion-graphics promo/explainer video (sigma style, kinetic typography, product/project promo for X/social) — picture, natural deep voice-over, music re-cut or original phonk, motion-matched SFX. Combines the user's sigma-edit sound rules with the lively demo-video animation style they approved.
---

# Motion graphics (the user's promo style)

Learned from the TapeOut promo iterations (2026-12-11): v1 robotic VO + choppy animation (rejected),
v2 smooth but static scenes (rejected as boring), v3 demo-style kinetic animation (the target look).
Demo reference: https://x.com/Izero_313/status/2129218532332474449/video/1
(fetched copy + contact sheet: ~/workspace/projects/tapeout-promo/demo/).
Sound rules also in ~/workspace/custom-skills/sigma-edit/SKILL.md — read both.

## Non-negotiables (user feedback)
- **Voice must sound realistic, natural, clear** — sigma feel without robotic processing.
  NO heavy pitch shifting (at most ~0.5 semitone formant-preserved, preferably none),
  NO slap echo. Audition several deep masculine TTS voices, pick the most natural
  (TapeOut v2/v3 used "Grounded Hearth", ~91 Hz median, calm American).
  Render in continuous 2-line passages at ~95% speed so intonation flows; gentle EQ
  (65 Hz HP, +2 dB @120 Hz, -1.5 dB @300 Hz, +2 dB @3.2 kHz), light de-ess, 3:1 compression.
- **Animation must be lively, not just smooth.** Static text slides = boring = rejected.
  Something new on screen every ~0.5-1.5 s. 60fps, eased motion (cubic / easeOutExpo),
  supersample render (1.5x) + Lanczos downscale, subtle motion blur, continuous camera
  push-in/pan, whip/motion-blur transitions, zoom punches on drops (max 3 whole-frame slams).
- **Fresh script every video.** Never reuse a voice-over script from an earlier video;
  write new lines and confirm language (user usually wants English VO, Bengali chat).
- **Verify facts before scripting.** Research the project first; only promo-safe claims
  in the script (no earnings promises, no unverified ecosystem parts, label third-party as third-party).

## The look (demo style)
- Black / deep-green background, soft lime-green glow pools drifting behind the focal element,
  particles + faint circuit traces in constant motion.
- Kinetic typography: bold white headlines, key words in lime green (#8aff2a-ish),
  revealed **word-by-word** with overshoot pop, synced to the voice-over.
  Small letterspaced lime kicker labels above headlines ("THE QUESTION", "WHY IT MATTERS").
- Floating UI chips/cards: rounded dark cards with icons/labels/stats, slight tilt,
  parallax float, pop-in. Crossed-out red chips for negations ("Hashpower ✗", "Capital ✗").
- Tilted content cards (canvas mockup, chip card, chain cards, browser card) sliding/zooming in,
  elements inside cards animate (wires draw on, address types itself, counters count up).
- Huge stat slams with count-up numbers in lime. End card: logo, site chip, follow-handle chip.

## The sound
- Music: user's track re-cut to the film (analyze beats/drops; intro build -> drop 1 on brand
  reveal -> muffled low-pass break -> drop 2 -> outro hit; prefer instrumental sections so song
  vocals don't fight the VO), or original synthesized phonk ~130 BPM if no track given.
- Warn once if the user's track is copyrighted (claim/mute risk on X/YouTube) and offer a
  copyright-free version; still use their track if they insist.
- Duck music ~9-11 dB under VO (more in choir/vocal sections), notch music 1-4 kHz under VO.
  VO clearly on top. Motion-matched SFX: whoosh on cuts, sub drop + braam on drops,
  clicks/pops on chips, sonar pings, typing on typed text — ducked under VO.
- Master ~-14 LUFS, true peak -1.5 dBTP (loudnorm), measured on the final file.

## Workflow
1. Research/verify the project; write a fresh script (~12 lines for 60s); get format
   (default 16:9 1920x1080; 9:16 on request) and duration.
2. If the user gives a demo/reference link, fetch and study it first (X videos:
   cdn.syndication.twimg.com/tweet-result?id=<id> gives media variants; extract contact sheet).
   Mimic style/technique only, never copy assets/text/audio.
3. Generate VO (audition voices), analyze/re-cut music to VO timing, place drops on reveals.
4. Render animation code-driven (Python/PIL + ffmpeg works well; keep scripts/stems in
   ~/workspace/projects/<project>/, deliverables in ~/workspace/your_files/<project>/).
5. Mix, master, then verify: ffprobe (duration/res/fps), contact sheet viewed
   (no blank/clipped text), transition strip for smoothness, loudness measured.
   Deliver new versions as new files (v2, v3...) so the user can compare; never overwrite.
6. Offer an X caption: hook line from the VO, max 3 tags, hashtags, link in first comment.

## Defaults
- 60s, 1920x1080, 60fps, H.264 + AAC faststart. Re-encode smaller if file >~50 MB and user asks.
- Reply to the user in Bengali script; voice-over/captions in English unless told otherwise.

## Style reference 2 — TUDA / Rahat explainer style (added 2026-12-12)
Reference: https://x.com/Rahatirtaza/status/2131409796368900405/video/1
(Rahat.eth post about BruceBlue's TUDA verifiable compute on TapeOut; 66.4s, 16:9, 60fps.
Fetched copy + contact sheet: ~/workspace/projects/style-refs/rahatirtaza/.)
User asked to add this motion-graphics style to the skill. Use it when the user names
this style, or for technical/explainer subjects where clarity beats hype; it can also
blend with the sigma look (sigma energy + this diagram clarity). Mimic technique only,
never copy its text/assets/audio.

### The look
- Near-black deep-navy background, very subtle vignette/particles, lots of negative space.
  One focal element per scene, centered or left-of-center. Clean, premium, uncluttered —
  the opposite of busy; every element earns its place.
- Accent palette: violet/indigo-blue for the key word and active states, red only for
  danger/false/slashed, green only for verified/passed checks, white/grey for the rest.
  (Swap violet for the project's brand color; keep red/green semantic.)
- Headline top-left (or top-center on disclaimer/end scenes): medium bold white sans,
  key word(s) in accent color, revealed word-by-word synced to VO. Short declarative
  fragments: "Off-chain compute is fast." / "Split it in half. Again." / "Caught. Slashed."
- Burned-in subtitles bottom-center, small white, current word highlighted in accent —
  karaoke-style word sync with the VO. Always on, never competing with the headline.

### Diagram-first animation (the core technique)
- The mechanism IS the visual: build small UI/diagram cards that act out the narration —
  a "compute result" card that gets flagged red, a counter ticking up to the real number
  (5,207 -> 5,429 gates), a dot-grid filling in, a horizontal bar that halves each round
  with a round counter (02, 05, 13), a checklist of parts flipping green one by one,
  a score card counting 0/11 -> 11/11 with red X marks popping in.
- Numbers count up to the verified figure; grids/bars/checks animate in sync with the
  exact VO words. Side-by-side comparison cards slide in for before/after or A vs B.
- Small status chips/toasts ("False result submitted") pop in at the corner; a builder
  credit chip (@handle) introduces a person. Disclaimer scene: "To be clear." headline +
  stacked note rows — use for third-party/unofficial/tested-on-fork honesty beats.
- Motion: smooth eased slides/pops, gentle scale-ins, elements settle then hold while VO
  lands; transitions are soft (fade/slide), not whip cuts. Pacing is calmer and more
  deliberate than sigma — one idea per scene, ~4-7s per scene, constant small motion
  (counters, fills, pulses) so nothing feels static.
- End card: logo mark + wordmark center with a radial light-burst/starfield zoom,
  one-line tagline with accent word, follow-handle chips below.

### Script shape that fits this style
Hook problem -> question -> builder/project intro -> how it works in steps (each step =
one diagram) -> proof/test numbers -> honest disclaimer -> logo end card.
~150-170 words for ~65s. Plain technical language, short sentences, numbers spoken
and shown. Natural clear VO (same voice rules as above), music low and minimal under VO,
soft UI ticks/pops on diagram events, one swell on the end-card burst.

## Standing rule — Video ShotCraft in every motion video (added 2026-12-12)
User instruction: use Video ShotCraft (https://github.com/Vincentwei1021/video-shotcraft,
installed at ~/workspace/custom-skills/video-shotcraft/, Apache-2.0) for ALL motion
animation videos. Before building any promo/motion-graphics video:
- Read video-shotcraft SKILL.md and pick shot cards (124 cinematic shot recipes with
  demo source) for the scenes — camera moves, page captures, transitions, reveals —
  instead of inventing generic moves. Use its Ink Press template when a full product
  promo structure fits; single shot cards can be lifted into any video.
- Use its sound-design references for beat sync and SFX selection/alignment.
- Combine with remotion-motion-graphics (~/workspace/custom-skills/remotion-motion-graphics/)
  for Remotion craft rules (springs, stagger, five-layer scenes, verify loop) and with
  this skill's sigma/TUDA style rules, natural VO, fresh script, fact-checking.
- ShotCraft is a technique library: adapt cards to the project's brand/style; never
  ship its demo assets/text as-is.

## Style reference 3 — Mohit smooth clean story style (added 2026-12-12)
Reference: https://x.com/mohit_5612/status/2131554215445274991/video/1
(personal crypto journey story, 77s, 16:9, 30fps. Fetched copy + contact sheet:
~/workspace/projects/style-refs/mohit5612/.) User asked for this type of smooth,
clean motion graphics animation + sound SFX in the skill. Use when named, or for
emotional/personal story and soft brand films; blendable with sigma/TUDA.
Mimic technique only, never copy text/assets/audio.

### The look
- Bright airy background: white to pale-blue soft gradient wash, gentle blurred
  color pools, lots of negative space. Clean and calm — no grain, no glow pools,
  no dark mode. Small logo mark fixed top-left throughout.
- One accent color (royal blue here; swap for brand color) + black/grey text.
  Red appears only as a tiny semantic touch (loss chart bars).
- Layout per scene: text block left, one minimal icon illustration right —
  rounded-square/circle badge with a simple line icon (person, shield+family,
  pharmacy cross, chat card, coin, parachute airdrop, bulb, home, heart),
  soft shadow, orbiting dots/small satellite icons, thin orbit rings.
- Typography: clean sans, sentence case, revealed word-by-word in sync with VO;
  upcoming words grey/faded, spoken words turn black, key emotional words turn
  accent blue. Lines build cumulatively, then the whole block gently clears.

### Motion (smooth + clean is the point)
- Everything eases: soft spring / easeOutCubic, no hard cuts, no slams.
  Elements fade+rise+scale together, icons draw/pop with a small overshoot,
  orbit dots drift continuously, badges breathe (slow sin scale).
- Scene changes are morphs: previous icon shrinks/flies out as the next grows in,
  background wash shifts hue slightly, text crossfades word by word.
  One full accent-color wipe frame can punctuate a chapter turn.
- Pacing: one sentence = one scene (~3-5s), constant gentle motion, nothing
  static, nothing frantic. Story arc: hook question -> hardship -> turning
  point -> struggle -> resolution -> reflective question to viewer.

### Sound / SFX
- Soft emotional piano/ambient bed, low under a calm natural VO; measured
  median ~-22 dBFS, peaks ~-11 dBFS in the reference — intimate, not loud.
  Master still ~-14 LUFS for platforms, but keep the mix gentle.
- SFX are subtle and motion-matched: soft whoosh on morphs, tiny pop/tick as
  icons and words land, gentle chime/sparkle on emotional key words, low
  thump only on chapter turns. SFX sit well under VO (never compete);
  duck music ~8-10 dB under VO as usual.
- Silence/breath before the final reflective line; end on a soft resolve,
  no outro hit.

## Style reference 4 — Jehan clean SaaS dashboard explainer (added 2026-12-12)
Reference: https://x.com/Jehan_X_07/status/2131772543296266406
(TapeAPI 3.0 agent identity/policy/budget explainer, 73.6s, 16:9, 50fps.
Fetched copy + contact sheet: ~/workspace/projects/style-refs/jehanx07/.)
User asked for this type of clean animation + sound effects in the skill.
Use when named, or for SaaS/API/dev-tool explainers. Blendable with TUDA
(diagram clarity) and Mohit (smooth clean) styles. Mimic technique only.

### The look
- Light mint/teal-to-white gradient background, soft diagonal color washes,
  clean SaaS-product feel. Teal/emerald primary accent, blue secondary,
  red only for blocked/over-limit states, green checks for approved.
- The visual is a living product UI: dashboard cards, ID/passport cards,
  wallet + chip illustrations, policy logic-flow diagrams, budget bar charts,
  execution-trace timelines — all drawn as crisp vector UI, slight tilt and
  soft shadow, arranged left-to-right as a system diagram.
- Persistent header system: product name + version chip top-left, numbered
  chapter label top-center/right ("1 · PASSPORT", "2 · POLICY CIRCUIT",
  "3 · BUDGET LIMIT", "THE FULL TRACE") with a one-line subhead.
- Bottom-center subtitles, small dark text, synced to VO.

### Motion
- Diagram builds itself: connector lines draw on between cards, nodes light
  up in sequence, checkmarks pop when a step verifies, bars fill to limits,
  over-limit rows flash red and get blocked with an X stamp.
- Camera pans/zooms smoothly across the diagram following the narration;
  cards slide in with eased overshoot, chapter changes wipe with the header.
- Full-trace recap scene: colored step cards (identity/policy/budget/receipt)
  chain together with a drawn line, each stamping OK in turn.
- Honesty end scene ("EARLY. EXPERIMENTAL.") with the full card row and
  small-print disclaimers — same honesty beat as TUDA style.

### Sound / SFX
- Brighter, more present mix than Mohit style (reference median ~-13.7 dBFS):
  clean corporate-tech bed, clear VO on top, music ducked under VO.
- Crisp UI SFX motion-matched: soft clicks/ticks as nodes connect, pop on
  checkmarks, whoosh on camera pans, gentle error buzz/thud on blocked
  items, stamp sound on OK/recap cards, subtle riser into chapter changes.
- Keep SFX clean and short; no phonk/drop unless blending with sigma.

## Style reference 5 — PowerBipro Paul mobile app UI promo + SFX (added 2026-12-12)
Reference: https://x.com/PowerBipro Paul/status/2129828092512493703
(Binance Tournament Hacker Telegram bot promo, 47s, 1920x1080, 30fps.
Fetched copy + contact sheet: ~/workspace/projects/style-refs/powerarko/.)
User asked to research this video's mobile-app-UI sound SFX style deeply and
add it. Use for app/bot/product promos with a phone UI. Mimic technique only.

### The look / layout
- Dark premium stage: near-black background, warm gold radial glow behind the
  focal object, floating gold coins/particles with depth blur.
- Hero object first (gold trophy), brand name slams in below it, then the
  product takes over: a realistic phone mockup, slightly tilted, right of
  frame, showing the real app/bot UI (dark UI, gold accents).
- Headline left in the audience's language (Bangla here): bold white with the
  key word in gold, 2-3 short lines, small grey subline. One feature per scene.
- Callout system: thin gold leader lines draw from UI rows inside the phone
  out to small dot+label chips on the right — each feature is literally
  pointed at in the real UI. Tap ripple rings pulse on the tapped element.
- Data scenes: stat cards row (chart card -> range card -> $ card -> volume
  card) pop in sequence with arrows; huge faint background words
  ("LIVE ALERT") drift behind the phone for energy.
- End card returns to hero object + brand + tagline + CTA pill button
  (Telegram handle), coins still falling. Bookend structure.

### Motion
- Phone floats/tilts gently (parallax), UI scrolls inside the phone while
  callouts track their rows; zoom punches into the phone on feature beats.
- Coins/particles fall continuously with rotation; glow pulses on beats.
- Scene changes: whip/pan with the phone, headline words stagger in.

### Sound / SFX design (the requested focus)
Reference mix measured: median ~-18.7 dBFS, p90 ~-13.9, max ~-11.5 —
present and punchy but not crushed; bright UI-band energy (spectral centroid
~1.4-3.4 kHz, brightest during feature/callout scenes). Reproduce with:
- Music: dark luxury/trap-phonk bed under everything, ducked under VO if any;
  drops land on hero reveal and end-card CTA.
- Mobile UI SFX palette, motion-matched frame-accurately:
  * tap/click: short filtered tick + tiny thock on every simulated tap,
    synced to the ripple ring (never a generic mouse click).
  * swipe/scroll: soft whoosh with slight pitch fall as UI scrolls.
  * notification/alert: two-note chime (ding-ding) for leaderboard/alert
    moments, with a subtle echo tail.
  * coin/money: coin clink + sparkle arpeggio on reward/stat cards;
    cash-register cha-ching only once, on the money stat.
  * success/check: warm pop + short major chime; error/block: low buzz.
  * callout lines: faint zip/draw sound as each leader line extends,
    ending in a micro pop when the label chip lands.
  * transitions: whoosh + sub thump on whip pans; riser into end card,
    final braam/hit under the CTA pill.
- Layering rules: max 2-3 SFX at once; SFX ducked under VO; taps/chimes in
  the 2-5 kHz presence band so they read on phone speakers; sub hits under
  80 Hz only on reveals. Master ~-14 LUFS, -1.5 dBTP.
- Generate SFX synthesized/original or licensed; never rip audio from the
  reference video.

## Voice-over script editing (added 2026-12-13)
Before generating any voice-over, run the script through the
voiceover-script-editor skill (~/workspace/custom-skills/voiceover-script-editor/):
fix grammar, shorten long sentences, natural punctuation/pauses,
numbers/symbols/currency/percentages converted to spoken words,
natural contractions, no brackets/formatting that confuses TTS,
never formal or robotic. Roman Bangla portions become Bengali script,
suitable English stays English.

## Style reference 6 — BroSick69 dark-amber circuit documentary (added 2026-12-13)
Reference: https://x.com/BroSick69/status/2131958451437723986
(TapeFly explainer, 144s, 16:9, 60fps, measured -14.3 LUFS / -1.6 dBTP.
Fetched copy + contact sheet + transcript: ~/workspace/projects/style-refs/brosick69/.)
User liked this animation design and asked to add it as a style. Use for
technical/on-chain/AI-verifiability explainers and game-with-proof promos;
blends well with TUDA diagram clarity. Mimic technique only, never copy
text/assets/audio.

### The look
- Near-black deep-teal background (#0a1418-ish) with soft amber radial glow
  pools, drifting bokeh dust particles, faint grid/dot texture. Cinematic,
  lab-at-night mood. One focal element per scene, generous negative space.
- Single accent: amber/gold (#f5a623 / #ffb020). White text, grey secondary,
  green only for verified checks, red only for rejected/false.
- Typography: bold rounded sans. Huge amber stat slams ("350 BYTES",
  "4,096 POSSIBLE SITUATIONS") with small letterspaced grey kicker under.
  Brand wordmark white+amber split ("Tape" white, "Fly" amber).
- Bottom-center burned-in captions are the headline system: bold white,
  key word(s) amber, revealed word-by-word synced to VO, soft dark pill
  behind text when over imagery. Short declarative fragments.
- Tiny timeline/status labels top corners ("TIMELINE · NOV 19",
  "TAPED OUT · NOV 19", "STATUS CHECK") in letterspaced micro-type —
  documentary chapter markers that advance through the story.
- Floating dark UI cards (rounded, thin amber-tinted border, soft shadow):
  circuit diagrams with amber gate nodes + curved wires drawing on,
  input/output chip lists (FORAGE/FLEE/HUNT/HOLD), pixel truth-table grid,
  verification cards with green checks, tilted real website/game screenshots
  with slow zoom-in/out and parallax drift.
- Logo in a thin double amber ring; end card = logo inside expanding
  concentric rings + wordmark + one-line amber tagline.

### Motion / structure
- Slow cinematic camera: constant gentle push-in/pan on cards and
  screenshots, depth-of-field feel via blurred foreground particles.
  Scene changes are soft cross-dissolves / card slides, not whip cuts;
  stat slams and checkmark pops are the punctuation.
- Diagram acts out narration: wires draw, gates light in sequence, grids
  fill cell by cell, counters count to the verified number, cards stack
  as a timeline of dated milestones.
- Script shape: impossible-sounding hook stat -> what it is -> how it
  works (inputs -> mechanism -> proof numbers) -> dated milestone timeline
  (launch, game, rewards, open source, new feature) -> honesty beat
  ("To be clear... testnet / coming soon") -> ring-logo end card + CTA.
- Sound: calm cinematic electronic bed, low pulsing bass, sparse piano/
  synth plucks, ducked under a measured documentary VO; soft UI ticks,
  gentle whooshes on card moves, chime on verified checks, low swell on
  end-card rings. Master ~-14 LUFS, TP ~-1.5 dBTP. No phonk/drop.

## Style reference 7 — Izero screenshot-template sigma (user's preferred, 2026-12-13)
Reference: https://x.com/Izero_313/status/2131669706847461440
(TapeOut News, 42.9s, 1920x1080, 30fps, -14.4 LUFS/-1.9 dBTP.
Fetched copy + contact sheet + frames + full TEMPLATE.md:
~/workspace/projects/style-refs/izero-313-2131669706847461440/.)
User directive: animation exactly like this video; wherever pictures/
screenshots appear, keep them as TEMPLATE SLOTS. When user gives a new
topic/project, pull screenshots from that project's website + Twitter/X
and drop them into the slots, animation identical. This is the default
quality bar for project promos unless user names another style.
Difference from Style 1 demo: multi-color glow per scene (not only
lime), real tweet/photo/website screenshot cards as proof, small
karaoke subtitle line bottom, slogan-triple finale.

### Stage grammar
- Pure black stage, starfield dust, faint square particles, thin orbit
  rings behind focal element. Radial glow pool color = scene mood:
  red person/negation, yellow brand, purple/blue app, green proof,
  gold community, orange wallet, cyan finale. Swap to brand palette,
  keep red=negation.
- Huge bold kinetic type = caption: white + key word in scene color,
  word-by-word pop synced to VO, overshoot + motion blur. Small
  karaoke subtitle bottom-center, current word yellow.
- Floating 3D icons (chat, gamepad, crown, wallet, gas, chain, globe,
  telegram) parallax drift, pop on spoken word. Red slash strikes
  negated icons/words. Whip/zoom-punch transitions, new element ~1s.
- NO presenter/avatar sticker. Sigma phonk, drops on punchline/turn/
  slogan/end, SFX-library rules, natural deep VO, ~-14 LUFS.

### Screenshot slots (placeholders — fill per project)
- A/G person avatar: circular X profile pic, expanding ring glow.
- B/G tweet card: dark X post screenshot, ~38% width, top-right,
  tilt -2deg, push-in zoom 1.00->1.06.
- D proof card: photo/website hero, ~55% width 16:9, headline over it.
- E/H/I browser card: website/community screenshot ~48% width,
  browser chrome, rounded corners, glow border.
- F action card: product UI screenshots ~70% width, verb labels
  overlaid, swap/pan between UI states.
- J CTA: bold brand card + link/handle. All shots real captures,
  slow zoom + parallax, redact personal/balance/seed data.

### Scene template (43s, scale proportionally)
1 hook person avatar+rings+name slam; 2 logo + tweet card claim;
3 punchline slam + slash; 4 example icons+labels; 5 "BUT WATCH
THIS" turn; 6 proof photo card + headline; 7 community icon +
website card; 8 negation icon row with red slashes; 9 product
action screenshot + verb labels; 10 big question -> answer + logo;
11 second person avatar + tweet card + headline; 12 globe/reach +
community screenshot; 13 CTA brand card + screenshot + chips;
14 slogan triple, color changes each line; 15 end card logo+rings+
brand+handles. Full timing/slot detail in TEMPLATE.md above.

### Customize checklist for a new project
Research first; collect logo, founder avatar, 1-2 X post shots,
website hero, 2-3 UI shots, community shot, handles/link. Fresh
~110-word script mapped to scenes 1-15. Fill slots A-J keeping
sizes/positions/zoom/easing/transitions identical. VO/music/SFX
per skill rules, verify contact sheet + loudness, new version file.
Technique only — never copy reference text/assets/audio.

## Standing rule — SFX library (user-supplied, 2026-12-13)
The user supplied a "Premium Text SFX / Frame House" demo and directed:
in ALL videos, these SFX must be added beautifully, clearly, and
perfectly synced with the motion animation. Canonical library:
`sfx-library/` in this skill folder — 12 clips + `SFX-CATALOG.md`
(character, motion pairing, gain vs VO, layering recipes). Read the
catalog before every video's sound pass.
- Frame-accurate sync: SFX onset/impact = visual impact frame (word
  pop, slam, stamp, chip land). Risers/whooshes end ON the reveal —
  start them early by their duration.
- Clear/audible but under VO (catalog gain column; VO peaks ~-3 dBFS,
  SFX transient peaks ≤ -6 dBFS, master ~-14 LUFS, TP ≤ -1.5 dBTP).
- Max 2–3 layered at once; vary clips and pitch — never the same pop
  on every word; key words only.
- Mapping: word pop = text-pop-single; 3-word punch = text-pop-triple;
  scramble/decode = text-scramble-sparkle; typing = typing-ticks /
  typewriter-blips; counter/money = counter-ticks-shimmer; card slide
  = whoosh-shimmer; scale-up reveal = riser-pop; glitch/stat slam/
  stamp = glitch-sub-hit; whip transition = whoosh-subdrop; end card
  = deep-whoosh-braam. Recipes in the catalog.
- Rights: source sounds like a commercial pack demo — warn once per
  project that posted videos may draw claims; user decides. Offer
  synthesized copyright-free equivalents.
- Premium-100 pack (added 2026-12-13, user: "must use korba videota"):
  `sfx-library/premium-100/` — 119 clips (whoosh/impact/riser/braam/
  UI pop/chime/glitch/shimmer/foley) + INDEX.md/manifest.json, catalog
  section in SFX-CATALOG.md. MUST-USE alongside the 12 text SFX in
  every video: pick by motion type, rotate variants (never the same
  clip repeatedly in one video), same sync/gain/layer rules as above.
  YouTube-sourced — claim risk if unlicensed; warn once, user decides.
- Drive Pack 152 (added 2026-12-13 from user Drive folder
  1GBOZ_yORpel_F_o8Kcve4w1ALpNQMHtH): `sfx-library/drive-pack-152/`
  — 152 named MP3 SFX (digital/glitch 32, UI pop/click 25,
  chime/notification 23, whoosh 22, impact 11, foley 11,
  typing/mechanical 8, riser 7, cartoon 6, misc 7) + INDEX.md.
  MUST-USE alongside the 12 text SFX + premium-100 (library total
  283 clips): named clips are self-describing, grep INDEX.md by
  motion; same sync/gain/layer/rotate rules. Licence unknown —
  claim risk if unlicensed; warn once, user decides.
- Charge/power-up SFX (user asked 2026-12-15 why these were not in
  videos, agreed to the fix): use charge/power-up clips
  (`drive-pack-152/electronic-power-up.mp3`, `synth-power-up.mp3`,
  rotate variants) on counter/energy build, logo/brand reveal and
  power moments — riser ends ON the reveal, still max 2–3 layers so
  the mix stays clear, never stack every SFX at once.

## Background music library (added 2026-12-13)
User-supplied tracks in `music-library/` (catalog: `MUSIC-CATALOG.md`,
30s previews in `music-library/previews/`). The user listens and
selects in the Skill Demo Cards space (🎵 Background Music section)
and sends "এই music দিয়ে video বানাও: <track name>".
- baila-lento-ultra-slowed-phonk.m4a — 1:46, ~67 BPM felt, dark
  hypnotic sigma phonk, -3.5 LUFS (very hot). Best: sigma promo/hype.
  Best 60s: 0:05–1:05, drop jump 0:03–0:05 on brand reveal.
- kara-sevda-turkish-flute-drill.m4a — 2:19, ~140 BPM drill feel,
  emotional Turkish flute, -13.4 LUFS. Best: emotional/cinematic
  story, documentary promo. Best 60s: 0:08–1:08, drop ~0:13.
- aura-farming-ultra-slowed.m4a — 4:11, ~82 BPM felt, অতি-ধীর ভারী
  রহস্যময় aura sigma, -10.1 LUFS (hot). Best: sigma promo/aura-flex,
  longer hype. Best 60s: 0:19–1:19, main drop 0:24 on brand reveal.
- matushka-ultrafunk-slowed.m4a — 0:51, ~154 BPM, দ্রুত funky
  ultrafunk groove, -6.3 LUFS (very hot). Best: fast-cut meme/flex,
  short hook; loop drop for 60s. Best segment: 0:00–0:51, drop 0:25.
- tmh-mafia-gangster-trap.m4a — 2:37, ~114 BPM trap feel, অন্ধকার
  mafia/gangster trap, -11.3 LUFS. Best: mafia/power sigma promo,
  dark brand story. Best 60s: 0:12–1:12, drop 0:17, final drop 2:02.
- gasolina-refaat-mridha-remix.m4a — 3:20, ~96 BPM reggaeton,
  Spanish vocal party hype, -8.3 LUFS (hot). Best: party/fun
  contest hook, no-VO or extra-ducked VO. Best 60s: 0:35–1:35,
  chorus 1:00. ⚠️ Gasolina = major hit, claim risk HIGH.
- ritmo-divino-motivation-funk.m4a — 2:02, ~130 BPM motivation
  funk + Rocky speech, -6.7 LUFS (very hot). ⚠️ Speech intro
  0:00–0:28 NEVER under VO (clash) — no-VO edits only; VO-safe
  beat loop 1:14–1:58 (pure drop 1:14–1:26). Best: motivational
  comeback/journey. No-VO best 60s: 0:24–1:24.
Rules: if user hasn't selected, propose best-fit by mood and confirm
before rendering. Duck 9–11 dB under VO, notch 1–4 kHz if needed,
first bass hit on brand reveal, fade outro 1–2s, master ~-14 LUFS
TP ≤ -1.5. All seven tracks commercial — warn once per project about
claim/mute risk on X/YouTube, offer copyright-free equivalent in the
same mood; user decides.
Licence-safe alternative (2026-12-14): BudgetPixel phonk, CC BY 4.0,
no account, credit required — see background-library/INDEX.md §C.
Sigma gangster safe pack (2026-12-14, in music-library/, catalog §8-12):
Gritty Street Phonk 35s (hard hook), Graveyard Bell Phonk 45s (slow
mafia power, default safe sigma), Shadow Trap Anthem 45s (VO-friendly
dark trap), Ring Walk Swagger 45s (entrance flex), Neon Drift Phonk
40s (fast edit). All CC BY 4.0 — put BudgetPixel credit in caption.

## Blurred background library (added 2026-12-14)
`background-library/` + INDEX.md: 6 own procedural 12s blur loops
(city-night bokeh, neon rain, traffic trails, purple nebula, amber
circuit, teal data — no licence issue) + 8 verified Pexels Free-
licence clips (city bokeh/neon/rain/light-trails, landscape +
vertical) to download per project. Use behind scenes instead of
static blur, 40–70% brightness, rotate — never same background in
consecutive videos.

## Style reference 8 — Clean-look blur-motion sigma (added 2026-12-14)
Reference: user-supplied still (thread-cover design, "Beyond / the Chatbot",
CRYPTOELLA_1) saved at ~/workspace/projects/style-demo-clean-blur/reference.jpg.
User directive (Bengali): use this clean text + background in videos, use
BLUR MOTION so it is a full slick/clean-look sigma animation. Demo built and
saved: ~/workspace/your_files/style-demo-clean-blur/clean-blur-sigma-demo-v1.mp4
(7s, 1920x1080, 60fps, -14.8 LUFS / -1.2 dBTP; render script
~/workspace/projects/style-demo-clean-blur/render_demo.py). Use when named
("clean look / blur motion style"), for thread covers, hook/title scenes,
premium minimal promos; blends with Style 7 (same lime family) and sigma
sound. Mimic technique/layout only, never copy the reference's text/handle.

### The look
- Background: dark green-black (#050804 -> #0a1205 vertical falloff), subtle
  square grid lines (160px step at 1080p, lime at ~10% alpha), one soft
  radial lime glow pool center-top behind the headline, gentle vignette.
  Clean and empty — no particles, no starfield, no clutter. Glow slowly
  breathes/pulses.
- Typography is the hero: huge bold geometric sans (Poppins ExtraBold),
  two-line headline center — line 1 white-to-grey vertical gradient,
  line 2 bright lime (#b8f53b). Tight line spacing, sentence case,
  fills ~70% of frame width. Small clean white subtitle below
  (Poppins Bold, ~47px at 1080p), one line, generous space above it.
- Tilted lime pill badge above headline (black bold text on #b8f53b,
  rounded ~26px, tilt -4 to -5deg): "A Thread" / "A Demo" / chapter label.
- Small profile/handle pill top-center: dark fill, thin lime border,
  circular avatar + bold white handle text.
- Floating icon chips: rounded-square dark chips, thin lime border, lime
  line icon (chip, robot, wallet, globe...). Depth pair: one sharp chip
  upper-left slightly tilted, one large BLURRED chip bottom-right
  (out-of-focus foreground, gaussian ~13px at 1080p) — depth of field.
- Optional thin lime underline that draws itself under headline line 2.
- Palette discipline: black-green + white/grey + ONE lime. No extra colors.

### Blur motion (the defining technique)
- Every element enters blur->sharp (focus pull): gaussian blur 12-30px at
  entry easing to 0 exactly as it lands; never a plain fade/slide.
- Headline lines: scale 1.14 -> 1.00 + rise ~90px + blur 30 -> 0,
  easeOutExpo ~0.85s, staggered ~0.5s apart. Directional motion-blur
  ghosts trail along the velocity vector while moving fast.
- Badge: spring overshoot pop (scale past 1, settle) + blur->sharp,
  tilt settles to -4.5deg. Pill: drops in with blur. Chips: pop with
  blur, then continuous gentle float (sin drift) + slow tilt sway.
- Subtitle: blur-fade rise (blur 16 -> 0). Blurred foreground chip drifts
  in from edge and STAYS blurred (depth), never sharpens.
- Camera: slow push-in 1.00 -> ~1.03 across the scene; glow pulse.
  No linear easing anywhere; no hard cuts inside the scene.
- Timing recipe (7s demo): pill 0.25s, sharp chip 0.55s, badge 0.95s,
  headline L1 1.25s, L2 1.75s, subtitle 2.5s, blurred chip 2.9s,
  underline 3.4s, hold with float/pulse, gentle end dim last 0.45s.
  Scale proportionally for longer scenes; one idea per scene.

### Sound
- Soft sigma bed low (demo used Aura Farming segment, faded) or clean
  electronic bed; whoosh-shimmer on pill/chip, text-pop on badge and
  headline line 2 (pitch-varied), whoosh-subdrop under headline L1,
  riser-pop on underline. SFX-library rules apply; master ~-14 LUFS.
- With VO: same ducking rules as sigma (voice clearly on top).

### When to use
Thread covers/intros, hook + title scenes, section dividers, end cards,
and full minimal premium promos where clean beats busy. Swap lime for the
project brand color if needed, keep the two-line gradient+accent headline,
badge, grid+glow background and blur-motion entries identical.

## Style reference 9 — Card-stack drop-in sigma (added 2026-12-14)
Reference: user-supplied thumbnail still (InternPass "TOP 5 AMBASSADOR
PROGRAMS") saved at ~/workspace/projects/style-demo-card-stack/reference.jpg.
User directive (Banglish): add to animation styles; clean text colors,
background color as in image; side layers/cards drop in one after another
like the picture; best SFX at every step; demo with sigma-style sound; keep
demo video in Skill Demo Cards space. Demo built:
~/workspace/your_files/style-demo-card-stack/card-stack-sigma-demo-v1.mp4
(9s, 1920x1080, 60fps, -14.8 LUFS / -2.1 dBTP; render script
~/workspace/projects/style-demo-card-stack/render_demo.py, poster.jpg beside
it). Use when named ("card stack / layer drop style"), for top-5/list/
ranking/ambassador/program roundups and thumbnail-style hooks. Mimic
technique/layout only — generic/project cards, never copy reference brands.

### The look
- Background: near-black (#040504) with a vertical green glow pool
  bottom-center/right (#008c12 core -> #005c12 falloff, pulsing), faint
  yellow glow bottom-left under the pill, subtle grain + scratch specks,
  vignette. Clean and dark; glow is the only color wash.
- Left block: small square logo mark (dark tile, white diamond, green dot)
  + wordmark, first half white / second half bright green (#00e600).
- Headline (hero, Poppins ExtraBold, left-aligned, tight leading):
  line 1 bright green (#00e600, e.g. "TOP 5"), line 2 white->silver
  vertical gradient, line 3 cream (#fff8d6)->silver gradient. Fills left
  ~55% of frame.
- 3D coin badge overlapping headline line 1 right end: green coin with dark
  rim/3D edge offset below, bright face, tick ring (VERIFIED-ring feel),
  clock/check glyph center, gloss highlight. Slight idle bob + tilt sway.
- Pill badge under headline: black fill, yellow (#ffc800) outline + glow,
  letter-spaced yellow caps ("UPCOMING" / "APPLY NOW" / deadline).
- Right side: stack of 5 dark rounded cards (radius ~42px at 1080p, thin
  grey outline, soft drop shadow) cascading diagonally top-right to
  bottom, each tilted ~3-4.5deg, overlapping the next, cropped by the
  right frame edge. Card anatomy: image/logo panel left (rounded, brand
  accent gradient), brand row (dot/logo + name) top-right, bold white
  2-line program title. Lower cards partially cover upper cards' titles —
  that overlap is part of the look.

### Card-stack drop-in recipe (defining motion)
- Order: bg/glow -> logo slide-blur in (0.2s) -> headline lines slam one
  by one (0.6/1.0/1.4s, scale 1.22->1.00 + rise + blur 26->0, Style 8
  blur-motion) -> coin spring pop + spin-in (1.9s, overshoot, tilt
  settles) -> yellow pill spring pop (2.4s) -> cards DROP IN one after
  another top-to-bottom (2.9s, then every 0.6s): each falls from ~560px
  above + slides from right, spring settle with small bounce, extra tilt
  while falling easing to its rest tilt, blur 15->0, motion-blur ghosts.
- After landing: gentle per-card float (sin drift, phase-offset), coin
  bob, glow pulse, slow camera push-in 1.00->~1.024, gentle end dim.
- No linear easing; one card per beat; final frame = composed thumbnail.

### Sound (every step, sigma)
- Sigma bed low (demo: Aura Farming segment, drop under card sequence).
- Logo whoosh-shimmer; each headline line impact-boom variant (rotate,
  never same clip twice); coin riser-pop + chime; pill ui-pop-click;
  each card whoosh on entry + distinct impact-boom thud on land frame;
  final braam + deep-whoosh-braam on completed stack. SFX on impact
  frames, under VO if present (voice clearly on top). Master ~-14 LUFS.
- Copyrighted bed/SFX claim risk: warn once per project, user decides.

### When to use
Top-N lists, ambassador/program/contest roundups, ranking reveals,
thumbnail/hook scenes, "programs you can join" promos. Swap green/yellow
for project brand colors if needed; keep black bg + glow, 3-line
green/white/cream headline, coin badge, pill, and one-by-one card drops.

## Style reference 10 — Minimal logo reveal (added 2026-12-14)
Reference: user-supplied vertical/portrait still saved at
~/workspace/user/media_library/image/image-05a53f63.png — pure black
background, one small white rounded-square app-icon logo tile exactly
center, huge negative space, nothing else on screen. Ultra-minimal
logo-reveal intro (Style 10). Demo file:
~/workspace/your_files/style-demo-logo-reveal/minimal-logo-reveal-demo-v1.mp4
Use when named ("minimal logo reveal / logo sting style"), for video
intro/outro stings, brand reveals, transition bumpers, and portrait
shorts/reels. Mimic technique/layout only — generic/project logo in
the tile, never copy the reference's mark (see logo-slot rule below).

### The look
- Background: pure black (#000000), flat and empty. No grid, no
  particles, no starfield, no glow pools, no vignette texture, no
  headline, no subtitle, no handle pill. The emptiness IS the style.
- One focal element only: a white rounded-square app-icon tile,
  exactly frame-center (both axes), corner radius ~22-28% of tile
  size (app-icon squircle feel), logo mark centered inside with
  ~18-22% padding on all sides.
- Small scale ratio: tile width ~12-16% of frame width in portrait
  (e.g. ~130-175px on a 1080-wide frame) — deliberately tiny against
  massive negative space on all four sides. Never enlarge it into a
  normal end-card logo; restraint is the premium signal.
- Format: portrait 9:16 primary (1080x1920, shorts/reels/stories).
  16:9 adaptation: keep the tile dead-center and size it by frame
  height instead (~14-18% of frame height) so the negative-space
  ratio survives; do not scale up to 12-16% of the wider frame width.
- Subtle depth only: a very soft white/brand-tinted glow halo behind
  the tile (low alpha, wide falloff) and/or a faint soft shadow so
  the tile lifts off the black without looking lit or glossy. No
  hard drop shadow, no outline, no ring.
- Palette discipline: black + white tile + the logo mark's own color.
  Nothing else. Tile color adapts to brand (see logo-slot rule).

### Logo-slot rule
- The tile is a template slot, like Style 7's screenshot slots: the
  demo uses a generic placeholder mark; per project, swap in that
  project's own logo, centered, same tile size/padding/radius.
- Tile color adapts to brand: white tile + dark/colored mark is the
  default (as in the reference); a dark or brand-colored tile with a
  light mark is fine when the project's app-icon identity calls for
  it — keep the black background and small scale either way.
- Never embed third-party trademark assets as-is: the reference
  still's mark is a layout reference only, not an asset to ship.
  Only use a third party's logo when the video is genuinely about
  that project and the asset is supplied/licensed for that use;
  otherwise generic placeholder or the user's/project's own logo.

### Motion recipe (defining technique)
- Entry = blur focus-pull + gentle spring scale (Style 8 blur-motion,
  calmer): tile starts slightly small and out of focus, blur
  ~20-28px at 1080 wide easing to 0 exactly as it lands, scale
  ~0.82 -> ~1.04 with a slight overshoot, then settles back to 1.00.
  EaseOutExpo / soft spring; no linear easing, no slide, no drop,
  no spin, no slam — it materializes in place, dead-center throughout.
- Settle: one small overshoot only, damped immediately; glow halo
  fades in with the tile and peaks softly on the settle frame.
- Idle: tiny breathing pulse during the hold — scale
  1.000 <-> ~1.015, slow sine period ~2.4s, glow alpha breathing in
  sync. Barely perceptible; if it reads as "pulsing", it is too much.
- Hold: clean and still apart from the breathing — no camera push-in
  (or at most an imperceptible 1.00 -> 1.01), no added elements,
  no text appearing under the tile.
- Exit: quick fade + zoom-out for cutting into the main video —
  tile scales 1.00 -> ~0.92 while fading to pure black over
  ~0.4-0.5s (glow fades with it), landing on a clean black frame
  that hard-cuts or dissolves into scene 1. As an outro sting,
  reverse the logic: fade/zoom in from the last scene, hold, end
  on the tile or fade to black.
- Timing recipe (~3-4s total): black hold 0.00-0.15s -> entry
  focus-pull + spring 0.15-1.00s -> settle to rest 1.00-1.40s ->
  clean hold with breathing 1.40-2.90s -> fade/zoom-out exit
  2.90-3.40s. Stretch the hold (never the entry/exit) for a 4s
  version; compress hold first for a ~2.5s bumper.

### Sound / SFX
- Minimal by design: soft whoosh in under the entry (whoosh-shimmer
  at low gain, ending on the settle frame), one gentle pop and/or
  soft chime exactly on the settle/overshoot frame (ui-pop / chime
  variant from the SFX library, rotate variants, never a braam,
  impact-boom, or drop — this style has no slam).
- No music, or only a very low ambient pad/sigma bed tail fading
  under the sting when it must glue into the main video's track;
  silence around the pop/chime is part of the premium feel.
  SFX-library sync/gain rules apply; master ~-14 LUFS standalone,
  leave headroom when the sting is attached to a main video.

### When to use
Video intro/outro stings, brand/logo reveals, transition bumpers
between chapters or videos, and portrait shorts/reels openers where
a quiet premium beat beats a busy hook. Pairs as a front/back bookend
with any other style (sigma, Style 7/8/9 promos): sting first, then
cut into the main animation; keep pure black bg, tiny centered tile,
focus-pull entry, breathing hold, and fade/zoom-out exit identical.

## Style reference 11 — Glowing app banner (added 2026-12-14)
Reference: user-supplied portrait video frame saved at
~/workspace/user/media_library/image/videoframe_4548.png — pure black
background, one wide rounded pill/banner dead-center like an app-store
install banner: white rounded-square app-icon tile left, app name in
white bold + small subtitle under it, dark pill "Open" button right;
whole banner a soft pink-to-orange glassy gradient with a strong warm
glow halo (pink top, orange sides) and slight bloom. Premium floating
look (Style 11). Demo file:
~/workspace/your_files/style-demo-app-banner/glowing-app-banner-demo-v1.mp4
(render script: ~/workspace/projects/style-demo-app-banner/render_demo.py)
Use when named ("glowing app banner / app banner style"), to show any
project's mobile app inside an animation: app CTA, download/open moment,
mobile-app promo insert, end-card app reveal. Mimic technique/layout
only — generic/project app in the slots, never copy the reference's
brand (see slot rules below).

### The look
- Background: pure black (#000000), flat and empty, portrait 9:16
  primary (1080x1920). The banner floats in huge negative space;
  nothing else on screen. 16:9 adaptation: same banner centered,
  width ~62-68% of frame width so the glow halo keeps breathing room.
- Banner: wide rounded pill, width ~80-84% of portrait frame width
  (~880px on 1080), height ~22% of its width (~196px), corner radius
  ~26% of height. Dead-center both axes at rest.
- Fill: glassy horizontal gradient, peach-orange edges -> mauve-pink
  center -> peach-orange, lighter toward the top; soft white glass
  highlight across the top half + thin warm rim light on the edge.
- Glow halo (the signature): two blurred silhouettes behind the
  banner — pink/magenta offset up, orange offset down/sides — wide
  falloff, alpha strong enough to bloom on black but never a hard
  outline. Glow colors follow the gradient (brand-adaptable).
- Layout inside, left to right: white rounded-square app-icon tile
  (~132px, radius ~24% of tile, soft shadow, mark centered with
  ~20% padding) -> text block (app name white bold ~46px, subtitle
  white ~27px at ~88% alpha under it, left-aligned) -> dark navy/black
  pill button (~168x72, fully rounded, label in bright blue/brand
  accent bold ~34px, e.g. "Open").
- Palette discipline: black + gradient/glow pair + white tile/text +
  dark button. No extra chips, headlines, or handles.

### Slot rules (any project's mobile app)
- Four replaceable slots: app icon (tile), app name, subtitle,
  button text. Demo uses a generic placeholder app ("YourApp" /
  "Tap to open the app" / "Open", drawn geometric mark); per project
  swap in that app's real icon, name, one-line subtitle (tagline or
  "Tap to open the app" / store line), and button label
  (Open / Get / Download / Install).
- Gradient + glow + button-label colors adapt to brand: keep the
  two-tone recipe (warm edge color, contrasting center color, glow =
  same pair) with the project's brand colors; default is the
  reference pink/orange. Tile color adapts like Style 10 (white
  default, dark/brand tile with light mark when the app icon calls
  for it).
- Never embed a third party's app icon/name as-is unless the video is
  genuinely about that project and the asset is supplied/licensed;
  otherwise generic placeholder or the project's own app assets.
- Long app names: shrink name font before widening the banner;
  subtitle truncates to one line. Button label max ~10 chars.

### Motion recipe (defining technique)
- Banner entry: blur focus-pull + spring scale/slide (Style 8
  blur-motion): starts ~0.86 scale, blur ~24px at 1080 wide, ~30px
  low, rises into place, slight spring overshoot, glow blooms in
  with it and peaks on settle. EaseOutExpo/soft spring, no linear.
- Stagger inside, each blur->sharp with its own pop: icon tile
  scale-pop from ~0.55 -> name slides/fades in from left -> subtitle
  just after -> button scale-pop from ~0.5 with overshoot, then a
  subtle idle pulse (~±3.5%, ~1.3s period) so the CTA breathes.
- Shine sweep: one diagonal white translucent band (~18% alpha,
  clipped to the banner radius) sweeps left->right across the glass
  once after everything settles (~0.85s), like light on glass.
- Idle: gentle float — whole banner ±~7px vertical sine, ~2.6s
  period; glow breathes faintly in sync. No camera move.
- Exit: clean defocus — fade + slight zoom-out (~0.94) + blur
  ~14px over ~0.55s landing on pure black, hard-cut/dissolve into
  the main video; or hold as an end-card CTA with float + button
  pulse continuing.
- Timing recipe (~4.8s total): black hold 0.00-0.30 -> banner
  focus-pull/spring 0.30-1.10 -> icon pop 0.75-1.20 -> name
  0.95-1.40 -> subtitle 1.10-1.55 -> button pop 1.30-1.80 ->
  shine sweep 2.15-3.00 -> float hold -> defocus exit 4.15-4.70.
  Stretch the float hold (never entries) for longer inserts.

### Sound / SFX
- Per-step best library SFX, frame-accurate, minimal sigma-clean,
  no voice: whoosh-shimmer ending on banner settle, crisp UI pop on
  icon land, soft text-pop ticks on name/subtitle (vary pitch),
  button click + bright UI chime on button pop, magic-sparkle shimmer
  under the shine sweep, airy whoosh out on exit. Rotate variants,
  max 2-3 layered, SFX transient peaks <= -6 dBFS.
- No music bed standalone (silence around pops = premium); when
  inserted into a main video, let the main track duck under it.
  Standalone demo measured -17.4 LUFS / TP -1.5 dBTP (sparse SFX +
  silence); do not crush peaks chasing -14 on a sting.

### When to use
Showing any project's mobile app inside an animation: app CTA /
download / open moment, mobile-app promo insert between feature
scenes, end-card app reveal, portrait shorts/reels app plug. Pairs
with Style 5 (PowerBipro Paul mobile app UI) and Style 10 (logo sting
first, banner CTA last). Keep pure black bg, glowing gradient pill,
icon/name/subtitle/button slots, stagger + shine sweep identical;
only slot content and brand colors change per project.

## Style 12 — Step-by-step explainer (YES / ASK-ANALYSE-DECIDE), 16:9

Reference: user-supplied 30s vertical finance explainer (2026-12-14),
adapted to **16:9 1920×1080** with **Style 8 color combination**
(dark green-black bg, lime `#b8f53b` glow, white text; red ONLY for
the catch/warning scene, yellow ONLY for the SAVE CTA). Demo (21s,
60fps): `~/workspace/your_files/style-demo-step-explainer/step-explainer-sigma-demo-v1.mp4`.
Full scene template + slots:
`~/workspace/projects/style-refs/step-explainer/TEMPLATE.md`
(reference.mp4 + contact-sheet.jpg alongside). Render script:
`~/workspace/projects/style-demo-step-explainer/render_demo.py`.
**When the user gives a new project and says use this style, copy the
animation type exactly and fill the template slots with that project's
content/screenshots.**

### Layout (16:9)
- Top: scrolling market ticker tape (name + % green/red + ▲▼), always
  moving (~130px/s), hairline under it.
- Progress pills under ticker, left: `1 ASK / 2 ANALYSE / 3 DECIDE`
  (active = dark-green fill, done = lime fill + ✓, upcoming = dim).
- Left column: headline block — small white line (~54px) over giant
  glowing lime line (~104–118px Poppins ExtraBold, lime glow).
  Sub-counter (`01/07`, `TIP 1/3`) small lime above headline.
- Right column: dark UI card (rounded 34, lime hairline, soft shadow)
  = the proof (chat / checklist / tiles / bars / chart / columns).
- Tiny disclaimer footer bottom-left. Full-center only: YES hook
  payoff, CTA, loop end.

### Animation type (defining technique — copy same)
- Headline blur-zoom slam: scale 1.22→1.00, blur 26→0, rise 60px,
  ease-out-expo ~0.42s; small line first, giant line +0.13s.
- Card entry: rise 70px + scale 0.96→1 + blur 14→0, ~0.45s.
- Scene cut: 0.10s blur-zoom flash (blur blend + 3.5% zoom punch).
- Inside card stagger 0.06–0.18s: prompt typing line-by-line with
  numbered lime circles + tiny lime tag on completion, check pops,
  metric count-ups + sparklines, rival bar fills (hero lime), chart
  line draw with glow + end dot, bull/bear columns, HIGH/MED/LOW
  risk pills, READY stamp spring (1.7→1, tilt −9°), cursor glide +
  click ripple, Q1–Q4 timeline dot pops.
- Pacing ~1 scene/sec, sub-scenes 0.8s; nothing static >1.2s.

### Scene structure
Hook question + giant `YES.` + 3 step rows → Step 1 write-the-prompt
(6 typed lines + tags) → `SIX PARTS. ONE PROMPT.` → Step 2 watch-it-
work checklist → 7 sub-scenes 01/07…07/07 (filings, news, numbers,
rivals, charts, both sides, risks) → brief checklist + READY stamp →
Step 3 tips 1/3…3/3 (check sources, hard question, re-run quarterly)
→ red THE CATCH honesty scene → payoff two lines → SAVE (yellow) /
SEND / COMMENT "[KEYWORD]" CTA → loop end `NOW YOU KNOW THE ANSWER
TO…`. Slot list and per-scene detail in TEMPLATE.md. The catch scene
(real limitation) is mandatory; numbers illustrative unless verified.

### Sound / SFX
Best library SFX every step, frame-accurate: impact-boom on YES,
pops on step rows/pills, typing-ticks while prompt types, text-pop
per completed line, check pops, counter-ticks on tiles, whoosh on
bars, riser+sparkle on chart, two hits bull/bear, glitch hit on HIGH
risk, stamp thud/braam, cursor click+chime, downlifter+warning hit
on catch, cinematic hits on payoff, pop/whoosh/chime on CTA. Sigma
music bed (Aura Farming / library phonk) ducked under SFX; with
voiceover, voice clear on top, music ~9.5 dB under voice in speech,
rising in gaps. Master −14 LUFS.

### When to use
Explaining a tool/project workflow in 3 steps, "can AI do X? YES"
hooks, research/analysis promos, tutorial-style sigma explainers,
any project where a prompt→work→decide flow fits. Invoke: "step
explainer style / Style 12" or user gives a project and says use
this — then fill slots, keep animation identical.

## Style 13 — Newspaper highlighter mantra (added 2026-12-14, exact-measured v2)

Reference: https://x.com/_champs4/status/2132319345065738630
("Gm.", quoting @sadcrissy). MEASURED same-to-same (v2, user
rejected v1 slow-pan guess): 21.03s, 1024x576, 30fps. Visual is a
**4.8s loop repeated 4.375x** (frame-diff lag 144f). Inside the
loop: **11 fake-newspaper pages, 10 x 0.4s + one 0.8s hero hold**
(THE EVENING RUBBISH), ghost cross-dissolve ~0.12s between pages
(overlapping text visible), slow zoom-in ~+7% + slight pan per
page. NO highlighter sweep — highlight is already complete on
every page. Demo v2 (21.03s, 1920x1080, 30fps, -13.6 LUFS):
`~/workspace/your_files/style-demo-champs4/newspaper-highlighter-sigma-demo-v2.mp4`
(v1 kept, do not use). Template + measured spec + render script:
`~/workspace/projects/style-refs/champs4-gm/` (TEMPLATE.md,
reference.mp4, render_demo_v2.py, qa/side_by_side_v2b.jpg).
**When the user gives a new project/mantra and says use this style,
copy timing/layout/motion/sound exactly and fill the slots.**

### Look / layout (measured)
- Paper median RGB (228,227,218) off-white, vignette + grain,
  near-black serif ink, ONE accent: pale-yellow marker block
  ~(241,236,97), sharp rectangular edges, behind mantra only.
- Headline HUGE serif (regular/bold/italic mix), line height
  ~18-22% of frame height, 2-3 lines, cropped by BOTH frame
  edges; mantra lowercase bold (default "i will win") embedded
  mid-sentence/in quotes, always fully visible with highlight.
- Masthead tiny sans-bold caps top-centre on some pages only +
  small grey date/vol line. Small serif body lines (deadpan
  nonsense news) top and/or bottom, edge-cropped. Thin rule line
  above/through headline on some pages. No logo/CTA/voiceover.

### Animation type (defining technique — copy same)
- Fast montage: page every 0.4s, hero page hold 0.8s once per
  4.8s loop, loop repeats to total duration (21.03s default).
- Transition: ~0.12s ghost cross-dissolve (never whip-blur,
  never clean hard cut alone). Camera: slow zoom-in + slight
  pan within each page; nothing static, nothing slow-pan.

### Sound / SFX (measured)
Reference audio: continuous (not looped) bass-heavy ultra-slowed
bed, 67% energy <100Hz, ~0.6% above 1kHz, -19.4 LUFS, fade-in
~2s, no voice, essentially no SFX hits. Rebuild, never reuse
reference audio: library Baila Lento ultra-slowed, lowpass
~850Hz, fade in 2s / out last 0.8s, one soft glitch sub-hit at
each hero-page start (2.2s + 4.8s*k), master -14 LUFS.

### When to use
Motivation/manifestation loops, "gm" posts, mindset/sigma quote
videos, project mantra teasers, ambient background loops. Invoke:
"newspaper highlighter style / Style 13" or user gives a mantra/
project and says use this — then fill slots, keep motion identical.

## Style 14 — Izero city-night news sigma (added 2026-12-14, measured)

Reference: https://x.com/Izero_313/status/2132069391319929141
(TapeOut news ep.2). MEASURED: 64.19s, 3840x2160, 60fps, 16:9,
-14.23 LUFS. New variant of Style 7 (same creator): NOT black
starfield — **dark blurred city-night photo background** (neon
bokeh street, vignette, slow push-in+pan, mood tint per scene),
news-story pacing, cuts at 0/3.63/7.90/12.43/15.93/20.80/25.70/
30.33/33.60/38.60/43.03/51.53/59.03/64.19. Left/right editorial
layout, extra-bold caps white + one scene colour (yellow brand/
stat, pink question, orange age, cyan platform/tech, green
community), tilted elements with gloss+shadow+drift: white logo
tile, 3D glossy app tile, portrait photo card, dark tweet card,
name chip, gold coin arc->payment card, UI screenshot card, play
tile, flag+globe. Stamp labels slam rotated (red caution, yellow
concept). Counter stat counts up ~1.1s. Karaoke subtitle bottom
(current word yellow) every scene. Whip/zoom transitions, pop on
spoken word. Scene map: hook went-public -> proof photo ->
stat counter -> pink question -> reaction/age -> inside platform
-> honesty stamps/community -> earn/spend/simple -> concept stamp
-> live/tips -> recap 3 tiles/normal people -> invisible-tech
chain slash -> Bangladesh live/CTA. Full spec + slots + contact
sheet: `~/workspace/projects/style-refs/izero-313-2132069391319929141/TEMPLATE.md`.
Demo v2 (generic slots, 64.17s 1920x1080, -14.37 LUFS):
`~/workspace/your_files/style-demo-izero-city/izero-city-sigma-demo-v2.mp4`,
builders `~/workspace/projects/style-demo-izero-city/build_v2.py` +
`audio_v2.py` (v1 kept; v1 rejected: Baila Lento ultra-slowed
vocal bed wrong + no VO).
Sound MEASURED (2026-12-14 deep analysis): VO-led, natural deep
male narration continuous, music is mid-tempo ~130 BPM dark
trap/phonk instrumental (NOT ultra-slowed, no vocal chant),
band energy sub<100Hz only ~20%, mids 300-1000Hz ~35% (voice),
voice clearly on top, bed ducked ~9-11dB, pre-cut dip + energy
jump on cuts, biggest hit ~61.95s CTA. SFX realistic layered,
never single dry hits: whoosh-swipe+airy pre-cut (0.25s) ->
impact+subdrop+cinematic-hit on cut, soft pop+shimmer per
element, stamp = downlifter+impact+click, counter ticks rising,
coin chime, riser before recap/CTA, braam open/CTA, short stereo
reverb glue. v2 bed recreated copyright-free 130 BPM D-minor
trap (kick/808/snare/hats/piano arp/pad) in audio_v2.py — no
library track matches (all 7 are sub-heavy 41-86% <100Hz).
3D tile: extruded depth sides + gradient face + bevel rim light
+ clearcoat gloss + contact shadow + floor reflection. Auto-hunted skills for this style (vargHQ MIT, docs only):
transition-craft, caption-styles, social-overlays, paper-shaders,
footage-effects, kinetic-type-art. Invoke: "Style 14 / Izero city
news style" or user gives founder/news project — fill slots, keep
timing/layout/motion identical.

## Style 15 — Apple Liquid Glass SaaS (added 2026-12-14)
User directive: save the Apple Liquid Glass demo as a named style.
Built from installed skills `apple-design` (emilkowalski, MIT),
`apple-liquid-glass` (MIT), `glassmorphism` (MIT) — docs/CSS only.
Demo: `~/workspace/your_files/style-demo-apple-liquid-glass/apple-liquid-glass-saas-demo-v1.mp4`
(9s, 1920x1080, 30fps, own synth sound, -14.1 LUFS, poster beside it).
Template + slots + builder: `~/workspace/projects/style-refs/apple-liquid-glass/`
(TEMPLATE.md + build_demo.py). Use when named ("Style 15 / Apple
Liquid Glass style"), for SaaS/app/product promos wanting Apple-grade
premium UI; blends with Style 4 (Jehan SaaS) structure and Style 5
(phone UI). Mimic technique only — generic/project slots, never
Apple's own assets/marks.

### The look
- Light, airy stage (soft white/blue-grey gradient wash) OR dark
  variant; huge negative space, one glass focal panel per scene.
- Liquid Glass panels: translucent fill, backdrop blur, 1px top rim
  highlight, soft wide shadow, specular light sweep across the glass
  once after settle. Frosted chips/cards float with parallax depth.
- SF-style typography: tight tracking, optical sizing, sentence
  case, medium/bold weights, one accent color (brand-swappable),
  grey secondary text. Kicker label small caps above headline.
- Living product UI: dashboard panel with sidebar rows, chart line
  drawing on with glow dot + area fill, counter rolling to the stat,
  stat chips; iPhone frame with Dynamic Island expanding, glass
  bottom sheet, glass tab-bar/nav pill.

### Motion (spring physics is the point)
- Every entry is a spring (damping/response tuned per element:
  panel soft overshoot, chips snappy pop, bottom sheet bouncy,
  island elastic expand) + blur->sharp focus-pull. No linear
  easing, no hard cuts, no slams — interruptible, momentum-based.
- Stagger: sidebar rows, chips, sheet rows cascade 60-90ms apart.
- Chart draws in sync with counter roll; light sweep after settle;
  idle = gentle float + glow breathe. Scene changes morph/slide
  with the glass panel, never whip cuts (unless blending sigma).
- Timing recipe (9s demo): panel spring 0-1.2 -> sidebar+chart
  1.2-3.2 -> counter+chips 3.2-4.6 -> phone+island+sheet 4.6-6.4
  -> nav pill+sweep 6.4-7.8 -> hero hold/CTA 7.8-9.0. Scale
  proportionally; one idea per scene, constant small motion.

### Slots
LOGO/APP_ICON, PRODUCT_NAME, KICKER, HEADLINE, SIDEBAR_ITEMS,
CHART_DATA, STAT_VALUE/LABEL, STAT_CHIPS, PHONE_SCREEN (real app
screenshot or drawn UI), SHEET_TITLE/ROWS, CTA_TEXT, BRAND_COLORS,
HANDLE/LINK. Fill per project, keep sizes/springs/sweep identical.

### Sound / SFX
- Clean premium bed or own synth (demo: claim-safe synth), soft UI
  pops/ticks on stagger lands, gentle whoosh on panel/sheet,
  chime on counter land, sparkle under light sweep. Rotate SFX
  variants, max 2-3 layered, frame-accurate. VO rules as main
  skill (voice on top, duck 9-11 dB). Master ~-14 LUFS, TP -1.5.

## Style 16 — Gamified Habit Tracker UI / 3D Phone SaaS (2026-12-14, Pinterest)
Reference: https://pin.it/51g14HT8Q. Vertical 9:16, 10s.
STANDING RULE (user 2026-12-14): future app/SaaS videos MUST show the
app interface through THIS animation same-to-same as reference — app
screens as slots inside a TRUE 3D phone (Three.js RoundedBox, glass,
bezel, side buttons, reflections), exact camera orbit/push-pull +
screen-morph timing in template. No flat mockup/navy cards/chips.
QA frames repeatedly vs reference until close before delivering.
Install needed tools from GitHub after audit (no unreviewed installers/paid).
Look: LIGHT white app UI in phone, dark navy smoky bg, single phone,
blue/green/gold, clean text. Morph melt (no hard cuts): dashboard 85%
ring -> heatmap+leaderboard (2.9-3.9s) -> rewards shop (5.6-6.6s) ->
dashboard (8.7-9.7s); push-in lower phone 2.5s, pull-back opposite
tilt 5s, frontal return 10s. Sound: claim-safe trap (BudgetPixel CC BY
credit) + layered SFX, -14 LUFS.
Demo v2 (9:16): `~/workspace/your_files/style-demo-habit-tracker/habit-tracker-style16-demo-v2.mp4`
FINAL (user 2026-12-14): 16:9 1920x1080, realistic 3D phone LEFT
(titanium clearcoat, glass fresnel/sweep, Dynamic Island, buttons, camera
island, reflective floor), Liquid Glass SaaS panels RIGHT beside phone
(headline+LIVE, Analytics KPI counters+chart draw, bottom-sheet pills,
spring overshoot, light sweep), app interface morph inside phone.
SOUND: NO MUSIC, SFX ONLY (own synthesized layered braam/whoosh/pop/
ticks/chime/sub-drop, claim-safe), -14 LUFS.
Demo final v2 (side redesign 2026-12-14, user rejected grey glass slabs):
clean editorial right column — kicker pill, huge headline on bg (scene-synced),
sub line, ONE white dashboard card (KPI counters, chart draw), 3 small dark
glass chips, negative space, no floor line, phone hero uncropped.
`~/workspace/your_files/style-demo-habit-tracker/habit-tracker-style16-final-v2.mp4`
(10s 1920x1080, -14.01 LUFS, SFX only; builder v4/ in template folder).
Template+builder: `~/workspace/projects/style-refs/gamified-habit-tracker/`
(v3/scene.html + render.mjs + make_sfx.py). Invoke: "Style 16 / 3D phone SaaS style".

## Standing rule — Google Flow real animated inserts (added 2026-12-14)
User directive: Google Flow connected free (50 credits/day, refresh daily).
Veo 3.1 Lite = 10 credits per 8s 720p clip, watermark on free videos,
max ~5 clips/day. Use sparingly: when a motion video needs real animated
content (realistic scene/character/product motion code animation can't do),
generate only the needed seconds in Flow, blend into the motion video with
matching grade, SFX and beat cuts. Warn user about watermark before posting.
No paid upgrade/subscription without explicit user approval. Prefer 1 clip
per video at the hero moment; never burn all daily credits on retries.

## Reference copy workflow (added 2026-12-14)
Use `reference-video-copy` skill: frame analysis (analyze.py: cuts/contact
sheet/scene frames/LUFS) -> measure timing/layout/hex/camera -> per-shot
route (code UI vs Flow/Kling real clip) -> Flow prompt from measurement
(one action + one camera move, character first, no-text negative) ->
generate needed seconds only (7 Flow accounts ~35 clips/day, switch on
limit, max 2 retries/shot) -> blend grade/SFX/beat, -14 LUFS ->
side-by-side QA vs reference at same timestamps, iterate until close.
GitHub prompt/analysis skills flagged on import 2026-12-14, not installed
pending user go-ahead; local workflow covers it.

## Style 17 — MEFTA warm editorial explainer (added 2026-12-15, measured)
Reference: https://x.com/mefta_/status/2131709279124251125 (MEFTA TapeRelay,
75.6s 1920x1080 30fps, -16.1 LUFS ref; analysis-only download +
contact sheet in `~/workspace/projects/style-refs/mefta-taperelay/ref/`).
Invoke: "Style 17 / MEFTA warm style".
Palette (measured): cream bg #FCFAF6→peach #FEEFE1 gradient + warm bokeh
blur, burnt orange #EA4800 / #EF4800 accent (ONE accent only), ink
#1C1612, dark-brown #4A3428 secondary, white cards #FFFEFC, mismatch red
#A51E2D sparingly. Type: bold grotesque display (Inter/Noto Sans Display
Bold), tight tracking, sentence-case headlines (NOT all-caps), one orange
keyword per headline; UI text small grey labels + dark values.
Grammar: warm cream canvas, one object per beat changing ON its spoken
word; big display word reveal ("Think" scale/blur-in) + overlapping orange
icon circles (file/lock/+) pop stagger; halftone-dot orange panel with
white line icon; split scene dark cinematic insert left (keyboard/phone,
shallow DOF, warm bokeh) + clean UI card right (your_file.pdf header chip,
Encryption label, orange toggle animating ON, "On your device", orange
check stamp); rounded-36 white soft-shadow cards (tables chunk/relay rows,
orange Verified pills, red Mismatch pill + row highlight, cursor);
orange rounded bars = chunks; huge white "Signed" over dark phone insert
+ pill labels (New message / Signed / Encrypted); stat cards big orange
numbers; checklist orange check bullets; closing 3-panel montage
(parcel/door/plane) then solid orange end card, white logo tile + serif/
display wordmark + small tagline. Captions: bottom-centre bold sentence,
words blur/alpha-in as spoken, keyword orange, soft white/dark pill
backdrop, white text on dark scenes. Transitions: soft blur/fade + slide,
spring pop overshoot on icons/pills, slow push-in on inserts, NO hard
sigma cuts/glitch. Sound: calm warm VO clear ~9-10dB over soft piano/
ambient bed (own/claim-safe), gentle pop/whoosh/chime SFX on contact
frames, toggle click + check chime hero, master -14 LUFS.
Use for: privacy/security/SaaS/app explainer, trust/story product films,
calm premium brand — NOT sigma/gangster. Live inserts via Flow when real
hands/phone/cafe needed (warn watermark), UI always code-drawn.
Demo: `~/workspace/your_files/style-demo-mefta-warm/style17-mefta-warm-demo-v1.mp4`
(31s 1920x1080, generic VaultSend private-file explainer, builder
`~/workspace/projects/style-refs/mefta-taperelay/build.py`+`mix.py`).


## sigma-edit

---
name: sigma-edit
description: Use when the user wants a "sigma" style edit - a phonk or luxury-motivation beat, hard cuts on the beat, a deep confident voice-over, realistic motion-matched sound effects - either for a new film or as sound post on a video the user already made.
---

# Sigma edit (the user's chosen sound + edit style)

Two jobs use this skill:
1. **New film** (for example "Bitcoin pays you to guess numbers. TapeOut pays you to build better chips."): picture from
   kinetic-dither-promo or voice-typer-promo, cut on a music grid, a deep voice-over, sigma sound.
2. **Sound post on the user's own video** (for example the TapeLiquid promo): keep the picture, re-cut their music,
   place their voice per scene, add motion-matched sound effects, mix so the voice stays clear.

## The sound (what made the user happy)
- **Music**: a phonk / "funk demon" / luxury-motivation beat. If the user gives no track, synthesize an original one
  with `scripts/phonk_bed.py` (130 BPM, 808 cowbell melody, distorted gliding 808, hard kick, half-time clap,
  triplet hats, vinyl crackle, risers, reverse cymbals, tape stop). Copyright-free.
- **Structure**: intro build -> drop 1 on the brand reveal -> short break (muffled, reflective) -> drop 2 -> outro hit.
  The drop's first bass hit lands exactly on the video's big moment.
- **Voice**: deep, calm, confident. Chain: pitch down about 1 semitone with formants kept (rubberband
  `pitch=0.944:formant=preserved`), low shelf +3 dB at 110 Hz, -2 dB at 300 Hz, +2.5 dB at 3.2 kHz, de-esser,
  4:1 compression, a light 36 ms slap echo.
- **Clarity**: duck the music about 8-9 dB under the voice and notch the music's 1-4 kHz a little more while the voice
  talks; effects duck about 3-4 dB. Aim for the voice about 8 dB over the music. Master -14 LUFS, true peak -1.5.
- **Effects that sell realism**: whoosh on every cut and whip (start 0.2 s early), sub drop + braam on drops,
  sonar pings on ripple rings, lock click when "locked" is said, beep on "verified", laser zap on light lines,
  glitch impact on bursts, typing on typed text, tape stop when the music steps back, pops on chips and cards,
  a short room reverb on the effects bus. Whole-frame slams (camera shake + flash + sub drop) at most 3 per film.

## Scripts (`scripts/`)
- `phonk_bed.py`: original phonk bed + stems + beat grid JSON.
- `music_recut.py song.wav plan.json out.wav`: re-cut a song so its drops land on film times (segments of
  [film start, film end, track start]; optional low-pass for a break). Find track times with librosa beats and a
  low-band (< 150 Hz) energy scan; the drop is where the bass jumps.
- `align_lines.py voice.mp3 lines.txt`: word-level alignment of the voice-over to its script -> `vo_lines.json`.
  Then place each line in its scene; shift late lines on their pauses; hold the last video frame (ffmpeg
  `tpad=stop_mode=clone`) if the last line runs past the end.
- `motion_events.py video.mp4`: frame-difference motion curve -> big events (cuts, whips) and small events (pops)
  plus a 1-per-second contact sheet, to place effects on a video you did not make.
- `sound_post_example_tapeliquid.py`: the complete sound post used for the TapeLiquid promo (music edit, voice chain
  and shifts, 37 labelled effect cues, ducking, mid notch, two masters: with music and voice + effects only).

## Order
1. Read the video (contact sheet + motion events) or the shot list; read the user's scene/timestamp table if given.
2. Analyze the music (tempo, beats, drops). Plan which drop lands where; re-cut.

## SFX library pointer (2026-12-13)
Use the canonical SFX library at
`~/workspace/custom-skills/motion-graphics/sfx-library/` (catalog:
`SFX-CATALOG.md`) in every video: frame-accurate sync to motion
(onset = impact frame; risers/whooshes end on the reveal), clear but
under VO, max 2–3 layered, vary clips/pitch, gains per catalog.
Source: user-supplied Frame House premium text SFX demo — possible
commercial-pack claims on posted videos; warn once, user decides.
Update 2026-12-13: library now also includes `premium-100/` (119
cinematic/whoosh/UI/foley clips) — MUST-USE in every video alongside
the 12 text SFX; pick by motion type from SFX-CATALOG.md, rotate
variants, never repeat the same clip in one video. YouTube-sourced
pack: claim risk if unlicensed, warn once, user decides.
Update 2026-12-13 (2): library also includes `drive-pack-152/`
(152 named MP3 SFX from user's Drive folder — digital/glitch, UI,
chime, whoosh, impact, foley, typing, riser, cartoon) + INDEX.md.
MUST-USE alongside the other packs (283 clips total); same
sync/gain/layer/rotate rules. Licence unknown: claim risk if
unlicensed, warn once, user decides.

## Background music pointer (2026-12-13)
Music library: `~/workspace/custom-skills/motion-graphics/music-library/`
(catalog MUSIC-CATALOG.md). User selects by listening in the Skill
Demo Cards space. Five tracks: Baila Lento ultra-slowed phonk =
sigma/hype; Kara Sevda Turkish flute drill = emotional/cinematic;
Aura Farming ultra-slowed = slow aura-flex/long hype; Matushka
Ultrafunk slowed = fast-cut meme/flex; TMH mafia gangster trap =
mafia/power story. Duck 9–11 dB
under VO, drop on brand reveal, fade outro. All five commercial — warn
once about claim/mute risk, offer copyright-free alternative, user
decides.
