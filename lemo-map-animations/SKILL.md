---
name: lemo-map-animations
description: Build and render Lemo Opus map animation videos across three distinct cartographic styles — 3D Map Explainer, Transit Map, and Satellite Briefing — with camera grammar, color logic, typography, and -14 LUFS audio mixing.
---

# Lemo Opus Map Animations Skill

Use this skill when creating **map-driven motion graphics, geographic explainers, transit network schematics, or satellite/OSINT briefings** using the Lemo Opus rendering contract (`window.DUR`, `window.render(t)`, `window.READY = true`, `core/render/mux.sh` mastered to `-14 LUFS`).

---

## 1. Choose One of the 3 Map Animation Styles

Never mix styles in the same film. Pick the one that matches the story:

### A. `map-explainer` — 3D Terrain & Glowing Data Routes
- **Essence:** Real elevation + bathymetry (land relief exaggerated ~`×3`, lit by one low ~20° sun), depth-shaded ocean (coastal teal → deep navy), and an additive glowing data layer (routes, lanes, stacked data pillars, cross-sections).
- **Camera Grammar:** Continuous log-distance interpolation (camera never stops dead): push in from space → dive and level out (`80°` → `45°` pitch) → near-locked oblique → orbit + crane down to a cross-section cut → low tracking shot along a route → pull back to the globe.
- **Color Logic:** Warmed neutral terrain; **Amber** (`#FFA63D` / `#FFC36B`) for primary data; **Teal** (`#2FA3B0`) for comparisons; **Cool White** (`#D9E6EE`) for boundaries; **Warm White** (`#F4E6CF`) for moving traffic & rulers.
- **Type & Subtitles:** Condensed grotesk (e.g., Barlow Condensed); measurements draw from middle outward before labels appear; bottom-left subtitle shelf with amber vertical rule.

### B. `transit-map` — Octilinear Metro Schematic on Paper
- **Essence:** Physical printed sheet lying on a dark warm table (`#1B1918`). Lines restricted strictly to **8 directions** (0°, 45°, 90°) with a single corner fillet (`0.34 G`). Glowing pen tips draw lines on; white stops light up as tips pass; black-outlined interchange capsules land with weight.
- **Materials & Grid:** Everything sized in grid unit `G`. Paper has procedural tooth & fibers lit from one NW raking light (~33°). Hollow bus/ferry lanes use `destination-out` so paper grain shows through.
- **Color Logic:** Paper `#F2EEE5`, ink `#1B1C1E`, secondary text `#4A4740`, river `#BCD6EA` / `#8FB5D6`, story accent `#E3002B`, comparison navy `#24346E`.
- **Type & Reading Time:** Bilingual native-above / second-below labels with paper halo; title & credits printed directly on the sheet (cartouche), never floating UI cards.

### C. `satellite-briefing` — Analyst Grey Imagery & Hairline Measurements
- **Essence:** Georeferenced satellite/aerial plates nested by resolution (world → region → detail), graded to analyst grey (`3–65%` luminance), annotated with thin white `1.2–2.6 px` hairlines, lock-on reticles, range lines, and scan-line time swaps.
- **Grade & Color:** Orbit in true colour → analysis layer in cool silver-grey (`#070B0E` → `#A1A7A9`) → **Amber** (`#FFBE55`) for the single reading on screen → **Cartographic Blue** (`rgb(46, 112, 206)`) for claimed/historical outlines.
- **Camera & Time:** Log-space continuous zoom from orbit to nadir ground; time changes happen via north→south scan fronts (never crossfades); bottom-left transcript strip with `2 px` white rule.

---

## 2. Shared Production Rules

1. **Frame Rate & Master:**
   - Render at consistent `24 fps` (or `30 fps` for short-form `9:16` Reels/Shorts).
   - Master audio to **`-14 LUFS`** (`true peak <= -1 dBTP`) via `sh core/render/mux.sh <raw.mp4> <mix.wav> <out.mp4> <fps> <grain>`.
2. **Sound Design:**
   - Match every camera dive, scan pass, route ignition, or reticle snap with frame-synced foley (whooshes, data ticks, sub thumps, ambient air bed).
   - Keep zero-music mode when creating respectful Islamic / clean voiceover content.
3. **Verification:**
   - Render key stills with `node core/render/still.mjs <demo> <t1> <t2> ... --out <dir> --size <WxH>`.
   - Assemble a contact sheet with `python core/render/sheet.py <sheet.jpg> <dir>/*.jpg --cols 3` and inspect visually for zero label overlap before full MP4 render.
