# No-JS HTML Animation Notes

Lessons from building animated explanation pages that must work **without JavaScript**.

## Why no JS

- iPad/iPhone: an `.html` received via AirDrop opens in the Files app's Quick Look preview, which **does not execute JavaScript**. Anything rendered by JS (text or `<canvas>`) shows up blank.
- iPad Safari refuses to open local HTML files, and Safari is not in the Files share sheet. The only workarounds are third-party apps or hosting the file somewhere.
- Many in-app previewers, such as Telegram's mobile preview, also skip JS.
- Conclusion: **write all content statically and animate with CSS + inline SVG.** Quick Look does render CSS and SVG.

## Building blocks

### 1. Precompute geometry, emit SVG

Do the math in a script (Python is fine) and write plain SVG into the HTML. No runtime drawing.

```python
def path_fn(fn, x0, x1, step=2):
    pts, x = [], x0
    while x <= x1:
        pts.append(f"{x:.1f},{fn(x):.1f}"); x += step
    return "M" + " L".join(pts)
```

### 2. Traveling wave

Draw a sine path **one wavelength longer** than the view, translate it by exactly one wavelength on an infinite loop, and clip it to the view.

```html
<clipPath id="c"><rect x="40" y="0" width="560" height="220"/></clipPath>
<g clip-path="url(#c)"><g class="wave"><path d="…long sine…"/></g></g>
<style>.wave{animation:w 3s linear infinite}@keyframes w{to{transform:translateX(240px)}}</style>
```

### 3. Particles in simple harmonic motion

Each particle only moves vertically. Use easeInOutSine and a **negative delay** to set its phase, so it stays on the moving wave.

```css
@keyframes shm{0%,100%{transform:translateY(-55px)}50%{transform:translateY(55px)}}
/* per particle */
style="transform:translateY(<y at t=0>px);animation:shm 3s cubic-bezier(.37,0,.63,1) infinite;animation-delay:-<tau>s"
```

The phase τ (where τ=0 is the top) for a particle with displacement `A·sin(φ)` and wave direction `dir`:

```python
ang = atan2(dir * cos(phi), sin(phi))
tau = (ang / (2*pi) * period) % period
```

The inline `transform` is the fallback pose if animations don't run.

### 4. A wave emerging from a source

Draw the **final** waveform. Slide it out from the source with `translateX` (from +pulse-length to 0), clipped to the rope region. Animate the hand separately with segmented keyframes, using easeOutSine toward an extreme and easeInSine back toward the center. To mirror the scene (source on the other side), wrap it in `transform="translate(W,0) scale(-1,1)"` and keep text outside the mirrored group.

### 5. Ray tracing

```html
<polyline class="ray" pathLength="100" points="…"/>
<style>.ray{stroke-dasharray:100;stroke-dashoffset:0;animation:draw 7s linear infinite}
@keyframes draw{0%{stroke-dashoffset:100}80%,100%{stroke-dashoffset:0}}</style>
```

The base `stroke-dashoffset:0` keeps the full ray visible if animation is off.

### 6. Switching without JS: radio tabs

Pre-draw one SVG per state; radios + labels toggle them.

```html
<div class="tabs">
  <input type="radio" name="t" id="t-0" checked><input type="radio" name="t" id="t-1">
  <div class="ctl"><label class="btn" for="t-0">Case A</label><label class="btn" for="t-1">Case B</label></div>
  <div class="views"><div class="view v0">…svg…</div><div class="view v1">…svg…</div></div>
</div>
<style>
.tabs>input{position:absolute;opacity:0;pointer-events:none}
.tabs .view{display:none}
#t-0:checked ~ .views .v0, #t-1:checked ~ .views .v1{display:block}
#t-0:checked ~ .ctl label[for="t-0"], #t-1:checked ~ .ctl label[for="t-1"]{background:#1d6fb8;color:#fff}
</style>
```

- For two crossed groups (e.g. medium × angle), put both radio groups first, then use `#a1:checked ~ #b2:checked ~ .views .v1-2`.
- Replace sliders with a few meaningful presets, ideally the values that appear in the problem.

### 7. Color filters

To simulate looking through colored film, multiply an overlay on top of the drawing:

```css
.paper{isolation:isolate;position:relative}
.paper .over{position:absolute;inset:0;mix-blend-mode:multiply;background:rgb(0,255,0)}
```

Lines whose color survives the filter the same way the white background does become invisible, as they do in reality.

## Design rules learned

- **The default (non-animated) state must be correct.** Set base styles to the final state or the true t=0 pose, so a frozen frame still teaches.
- **Angles:** draw the normal (dashed) and an arc **from the normal** to the ray. Use one dedicated arc color. Place labels **outside the wedge** (about 0.4 rad beyond the ray) so they never overlap rays.
- **Fit every state:** test the most extreme preset. For example, a lens image near p ≈ f flies off-screen, so shrink the scale.
- Use `text-anchor="end"` near the right edge and `start` near the left.
- Keep captions in corners that rays don't cross.
- White background only, if the viewer's preview may not respect dark-mode variables consistently.

## Verifying without a device

macOS `qlmanage` uses the same no-JS WebKit preview:

```sh
qlmanage -t -s 1400 -o out/ page.html   # writes out/page.html.png
```

- Split long pages into per-section HTML files before rendering; the thumbnail only shows the top.
- To review every tab state at once, temporarily force `.view{display:block}`.
- A thumbnail is a single frame, often frame 0, so it can't prove that animations or taps work. Still test on the real device.
- Finally run `grep -c "<script\|<canvas" page.html` and expect `0`.
