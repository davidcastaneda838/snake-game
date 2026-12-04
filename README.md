# 🐍⚡ NEON//SERPENT

> Infiltrate the grid. Consume data nodes. Avoid the firewall — and your own trace.

A cyberpunk-themed **Snake game** built as a **single HTML file**. No dependencies, no build step, no server — just open `index.html` in any modern browser and play.

## 🎮 How to Play

| Control | Action |
|---|---|
| `↑ ↓ ← →` / `WASD` | Steer the serpent |
| `P` / `Space` | Pause / resume |
| `R` | Restart |
| `M` | Mute / unmute |

On touch devices: **swipe** on the board or use the on-screen d-pad.

## ✨ Features

- **Full game loop** — start screen, pause, game over, and instant restart
- **Levels & speed** — every 5 data nodes levels you up; the snake speeds up and **shifts color hue** each level
- **Scoring** — points scale with your level; hi-score persists across sessions via `localStorage`
- **Cyberpunk visuals** — neon cyan/magenta glow, animated grid, CRT scanlines, flickering title, particle bursts, pulsing data-node food
- **Synthesized audio** — all sound is generated live with the **Web Audio API** (no audio files): eat blips, level-up arpeggios, a game-over glitch descent, and an ambient synth drone while you play

## 🚀 Run It

```bash
# either just open the file...
start index.html

# ...or serve it locally
python -m http.server 8000
```

## 🛠 Tech

Pure vanilla HTML + CSS + JavaScript. One file. ~600 lines. Canvas rendering at 60fps with a fixed-timestep game loop.

---

*Built as a demo of what a complete, polished game can be in a single file.*