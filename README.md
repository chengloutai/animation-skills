# animation-skills

Notes and Claude Code skills for making explanatory animations: physics concepts, diagrams, and teaching pages.

各式動畫製作的心得與 Claude skill。

## Contents

| Path | What |
|---|---|
| `notes/no-js-html-animation.md` | Building animated HTML that works with JavaScript disabled (iPad/iPhone Files preview, in-app viewers): SVG + CSS techniques, radio-tab switching, verification |
| `skills/physics-animated-solutions/` | Claude skill: turn exam photos + answer key into an animated, JS-free HTML solution page |

## Using a skill

Copy or symlink the skill folder into `~/.claude/skills/`:

```sh
ln -s "$PWD/skills/physics-animated-solutions" ~/.claude/skills/physics-animated-solutions
```

## Conventions

- Skills are written in English (fewer tokens); each skill states its own output language.
- No example outputs or source materials (exam papers, student work) in this repo, only techniques and instructions.
