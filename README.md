# animation-skills

Notes, finished animations, and Claude Code skills for making explanatory animations, especially for physics teaching.

各式動畫製作的心得、做好的動畫，以及 Claude skill。

## 為什麼物理需要動畫 / Why animate physics

物理這一科，很多題目考的其實是**「腦中能不能想像出那個場景」**：

- 繩子上的質點只是上下振動，但波形卻一直往前跑。
- 光從空氣進入水裡，在交界面「轉彎」。
- 物體從 2f 外慢慢移近凸透鏡，像從倒立縮小，變成放大，最後變成正立的虛像。
- 同一個動作從左端或右端甩出去，波形會左右相反。

這些過程在課本上只是一張靜止的圖，學生必須自己在腦中把它「動起來」，而大部分的錯誤都發生在這一步。所以這個 repo 的原則是：**把需要想像的場景直接畫出來、動起來**，讓學生先「看到」，再去理解公式。

In physics, many questions really test whether a student can **picture the scene**: particles oscillating in place while the waveform travels, light bending at an interface, an image flipping as an object crosses the focal point. Textbooks show these as still images, so the student must animate them mentally, and that is where most mistakes happen. The principle here: **make the imagined scene visible and moving**, so students see it before they reason about it.

## Contents

| Path | What |
|---|---|
| `animations/physics-gallery.html` | 14 finished physics animations: waves, sound, refraction, mirrors, pinhole, shadows, lenses, eye, prism, color filters, ray tracing. Pure SVG + CSS, no JavaScript. |
| `notes/no-js-html-animation.md` | How to build animated HTML that works with JavaScript disabled (iPad/iPhone Files preview, in-app viewers): techniques, tab switching, verification |
| `skills/physics-animated-solutions/` | Claude skill: turn exam photos + answer key into an animated, JS-free HTML solution page |

To view the gallery, download `physics-gallery.html` and open it. It works in any browser and in the iPad/iPhone Files preview.

## Using a skill

Copy or symlink the skill folder into `~/.claude/skills/`:

```sh
ln -s "$PWD/skills/physics-animated-solutions" ~/.claude/skills/physics-animated-solutions
```

## Conventions

- Skills are written in English (fewer tokens); each skill states its own output language.
- Finished animations are welcome. Source materials (exam papers, answer keys, student work) and exam-specific question text stay out.
