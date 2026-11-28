---
name: physics-animated-solutions
description: Turn photos of a physics/science exam + answer key into an animated, JavaScript-free HTML solution page that opens in the iPad/iPhone Files app. Use when the user sends exam or answer-key photos and asks for 解析/詳解/html 解析/動畫解析, or wants abstract physics concepts (waves, refraction, lens imaging…) animated.
---

# Physics Animated Solutions

Build ONE self-contained HTML file explaining every question, for junior-high students. **Page content in Traditional Chinese.**

See `../../notes/no-js-html-animation.md` for the CSS/SVG techniques and code patterns.

## 0. Principle: make the imagined scene visible

Physics questions mostly test whether a student can **picture the scene**: particles oscillating while the waveform travels, light bending at a surface, an image flipping as the object crosses f or 2f, a wave mirrored by which end it starts from. Textbooks show still images, and students fail at the step of animating them mentally. So for every question, ask "what must the student imagine here?" and draw or animate exactly that. Prefer motion over static figures whenever something changes over time or with a parameter.

## 1. Verify answers first

- Read the key, then **solve every question yourself** and confirm they match.
- Crop and zoom anything unclear (option thumbnails, grids, ray diagrams, arrow positions). Never guess.
  - No PIL on macOS: `sips -r <deg>` to rotate, then `sips -c <h> <w> --cropOffset <y> <x>` to crop.
  - Phone photos often carry EXIF rotation; check orientation before cropping.
- Small drawing details decide answers. Example: a convex lens drawn only above the axis, so a ray returning below the axis never passes through it.
- If your result disagrees with the key, say so in the page and in the reply. Don't force-fit the key.
- If a photo is truly unreadable, write "依答案卷，只說明判斷方法".

## 2. Layout

- **White background only** (`--bg:#fff`). No dark mode, no `prefers-color-scheme`.
- Top: answer grid (10 columns, 5 on phones); each number links to its question.
- **No** "core concepts" summary at the top. Key points go under each question.
- One card per question, in number order, always in this sequence:
  1. Number, answer badge, topic tag, one-line stem summary
  2. **解析**: why each option is right or wrong, with full calculations
  3. `.trap` (orange box): only when there's a common mistake
  4. Animation or switchable figure, if the concept is abstract
  5. **⚠ 題目沒講清楚的地方** (`.asm`, yellow box): see §3
  6. **📌 本題重點** (`.pts`): concepts, formulas, mnemonics used in this question

## 3. Ambiguities: list every possibility

When a question relies on something unstated:

- Write out each interpretation and follow it through to the option it leads to (use `.opt` blocks).
- State which one the examiner intended and cite evidence from the text or figure.
- If animated, add buttons to switch between interpretations.
- **Find the real ambiguity.** Zoom into the option drawings first, then ask how a student could misread the question. Don't invent assumptions the question never implies.
  - Past mistake: the rope-wave question was first framed as "hand starts at the middle vs. the top". The real ambiguity was **which end of the rope the wave starts from**. The options don't show the hand: hand on the right gives (B); hand on the left mirrors the wave and gives (A).

| Type | Example |
|---|---|
| Which end is the source | Hand on right → (B), on left → mirrored (A); settled by "向左前進" and where the hand is drawn |
| Periodicity | "t 時刻" could be t + nT |
| Viewing side | Pinhole image seen from behind the screen = d, from the front = b |
| Info only in the figure | String lengths not stated in text; separate what the text says from what the figure shows |
| Idealization | Point source, ideal filter, parallel sunlight, vertical sound path, hovering helicopter |
| Wording | "與 P 點距離小於 3 cm" means image height |
| Figure details | Half-drawn lens, flipped axis, image misread as upright vs. inverted |

## 4. Animations: NO JavaScript

The user AirDrops the file to an iPad and opens it in the Files app (Quick Look), which **does not run JS**. Also confirmed:
- iPad Safari cannot open local HTML files.
- Safari is not offered in the share sheet.
- The only workarounds need third-party apps, and the user doesn't want installs.

Therefore:

- **No `<script>`, no `<canvas>`.** All text is written directly into the HTML.
- **Figures are inline SVG**, with geometry precomputed in Python (write a small generator script per project).
- **Animate with CSS `@keyframes`:**
  - Traveling wave: a sine path longer than the view, `translateX` by one wavelength on an infinite loop, cut to size with `clipPath`.
  - Particle SHM: `translateY` with easeInOutSine `cubic-bezier(.37,0,.63,1)`, plus a negative `animation-delay` per particle so each sits exactly on the wave.
  - Hand making a wave: slide the final waveform out from the hand, clipped to the rope region; animate the hand dot with segmented keyframes.
  - Ray tracing: `pathLength="100"` with `stroke-dashoffset`.
- **Switching** (cases, media, angles, object distances, options): `radio` + `label.btn` + `#id:checked ~ .views .vN{display:block}`, with one pre-drawn SVG per state.
  - Two crossed groups: `#a1:checked ~ #b2:checked ~ .views .v1-2`.
  - Replace sliders with a few representative buttons; prefer the question's own option values (e.g. 35°, 40°, 50°, 75°).
- **Default state must make sense:** set each animated element's base style to the final state (or the correct t=0 pose), so the figure is still right if animation doesn't play.
- When a static view explains it better (e.g. particle velocity directions at one instant), add it as an extra tab.

Common figures:
- **Waves:** rope wave from the hand, particles moving only up and down, velocity arrows, direction toggle, waveform shift, tracking one crest
- **Sound:** sonar depth, speed race between media, audiogram
- **Optics:**
  - Refraction (medium × angle, including total internal reflection); plane-mirror landing spot
  - Pinhole (X, Y); shadow size (including "screen size doesn't matter")
  - Convex lens (5 object distances); myopia correction; prism dispersion
  - Color filters (`mix-blend-mode: multiply`); multi-element ray trace

## 5. Angles and labels

- Whenever there's an incidence, reflection, or refraction angle: draw the **normal** (dashed) and an **angle arc measured from the normal**.
- Use one arc color (purple `--angle`) and note on the figure "角度一律從法線量起".
- **Put angle labels outside the wedge** (about 0.4 rad beyond the ray) so they don't overlap rays. Put captions in corners rays don't cross.
- If the question gives the angle to the mirror or surface, mark it with a gray arc and write "與鏡面夾角 = 90° − 入射角".
- Scale so **every state** fits. Example: as p approaches f, the lens image distance gets large, so test the extreme state.
- Near edges use `text-anchor="end"` or `start` to avoid clipping.

## 6. Check and deliver

1. `grep -c "<script\|<canvas"` must be 0.
2. Render with Quick Look, the same no-JS WebKit as the iPad: `qlmanage -t -s 1400 -o <dir> <file>.html`.
   - Split long pages into per-question HTML files before rendering.
   - For switchable figures, temporarily set every `.view` to `display:block` to see all states at once.
   - Look for text over lines, clipping, and images falling outside the figure.
   - The thumbnail is a single frame, often frame 0 of an animation; that's expected.
3. Save next to the photos, e.g. `<學校>_<年級科目>_<考次>解析.html`, and open it in a browser to double-check.
4. In the reply (in Chinese), list:
   - which questions have animations or switchable figures
   - which have multiple interpretations
   - which photos were unreadable and relied on the key
   - a request to test animations and buttons on the iPad (thumbnails can't verify these)
