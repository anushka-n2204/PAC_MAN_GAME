# 👻 Pac-Man A* Algorithm

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

A browser-based Pac-Man clone with a soft "claymorphism" UI, built in a single self-contained HTML file. Ghost movement is driven by an A* pathfinding search instead of hand-scripted chase logic.

## ✨ Features

- 🧭 **A\* ghost AI** — each ghost computes a live shortest path toward its target tile every time it hits a maze intersection, using a wrap-aware Manhattan-distance heuristic.
- 👻 **Classic ghost personalities**
  - 🔴 Blinky — chases Pac-Man's current tile directly.
  - 🩷 Pinky — targets four tiles ahead of Pac-Man's facing direction.
  - 🩵 Inky — targets a point projected from Blinky's position through a tile ahead of Pac-Man.
  - 🟠 Clyde — chases when far from Pac-Man, retreats to his scatter corner when close.
- 🎮 **Full game loop** — scatter/chase mode scheduling, power pellets with frightened mode and ghost-eat scoring chains (200/400/800/1600), ghost "eyes" returning to the house, level progression, and lives/game-over handling.
- 📱 **Responsive, mobile-friendly UI** — claymorphism-styled HUD (score, high score, level, lives), animated score popups, tunnel wraparound, and a level-clear flash effect.
- 🕹️ **Controls** — Arrow keys / WASD on desktop, swipe gestures on mobile/touch.
- 🔊 **Sound** — lightweight procedural sound effects (waka, power pellet, ghost eaten, death, siren) generated with the Web Audio API, no audio files needed.
- 🏆 **Persistent high score** — saved to `localStorage`.

## 🛠️ Tech Stack

- 🌐 Plain HTML5 Canvas + vanilla JavaScript (no frameworks or build step)
- 🔉 Web Audio API for sound synthesis
- 🎨 CSS custom properties for the claymorphism theme

## 🚀 Getting Started

No installation or build required.

1. Clone or download this repository.
2. Open `index.html` directly in any modern browser (Chrome, Edge, Firefox, Safari).

```bash
git clone https://github.com/anushka-n2204/PAC_MAN_GAME.git
cd PAC_MAN_GAME
open index.html   # or just double-click the file
```

## 🎯 How to Play

| Action | Desktop | Mobile |
|---|---|---|
| Move | Arrow keys / WASD | Swipe on the maze |
| Start / Restart | Click "Start Game" / "Play Again" | Tap "Start Game" / "Play Again" |

- 🟡 Eat all pellets (`.`) to clear the level.
- 💊 Eat a power pellet (`o`) to briefly turn the ghosts blue and vulnerable — eat them for escalating point bonuses.
- ⚠️ Avoid ghosts outside of frightened mode; losing all lives ends the game.
- 🌀 The side tunnels wrap Pac-Man and the ghosts around to the opposite edge of the maze.

## 📁 Project Structure

Everything lives in a single file:

```
index.html
├── HTML   — HUD, canvas board, and modal overlays
├── CSS    — responsive claymorphism styling, life icons, popups, animations
└── JS     — maze data, rendering, input handling, audio, game state, A* ghost AI, main loop
```

## 📝 Notes

This project was built as a hands-on exercise in implementing A* pathfinding for real-time game AI, alongside canvas rendering and finite-state game logic (scatter/chase/frightened/eyes modes).

## 📄 License

This project is licensed under the [MIT License](LICENSE).
