# Claymorphism Pac-Man Walkthrough

I have successfully completed the implementation of the fully playable single-file Pac-Man game! The codebase combines the robustness of an HTML5 grid-based engine with custom DOM-layered CSS styling to achieve the precise visual look you requested.

## What Was Completed

### 🖌️ **Visuals & Claymorphism Polish**
- **Pac-Man Model:** Styled as a true clay sphere with a custom `radial-gradient(#FFE566, #FFB800)` and a tailored drop shadow + inset combo. The mouth rotation handles smoothly with CSS `transform`.
- **Squished Ghosts:** The ghost bodies are designed with `border-radius: 50% 50% 20% 20%` for a squashed organic look at the bottom, complete with a constant CSS `@keyframes wiggle` animation that distorts their edges dynamically while they move.
- **Power Pellets:** Scaled using a gentle `1s` loop animation (`transform: scale(1) -> 1.15`), and given a soft white inner inset glow.
- **Floating Scores:** Upon eating a ghost, a dynamically generated green clay popup appears indicating the exact points scored (+200, +400, etc.) and gracefully floats up and fades.
- **Canvas Map Design:** The maze walls were coded perfectly within `<canvas>` logic utilizing `lineCap = 'round'` while being injected with a soft pastel indigo (`#7B5EA7`) base line and a lighter (`#9e7dc9`) inner highlight stroke to simulate depth without performance loss.

### 🎮 **Gameplay Logic & AI**
- **Grid Layout:** Fully functional 19x21 grid containing the base pellets, empty paths, ghost house, and wrapping horizontal tunnels on rows.
- **Pathfinding AI Mechanics:** 
  - **Blinky** intensely chases Pac-Man's tile directly.
  - **Pinky** targets tiles strategically exactly 4 steps ahead of the player's vector.
  - **Inky** runs simpler flanking logic near to Pac-Man.
  - **Clyde** chases if far away but wanders into his corner if within an 8-tile radius limit.
- **Game Loops:** Handled via smooth `requestAnimationFrame()` fixed-step interpolation mapping the grid structure flawlessly into pixel space on the screen.

### 🎵 **Audio Synthesizer System**
- Created a robust pure JavaScript Web Audio engine (`initAudio` with an `OscillatorNode` setup) to dynamically synthesize the signature sound bytes (the waka-waka effect, siren hums during power pelleted modes, high pitch siren, and a decaying slide for death) without relying on any external files! Mobile touch limits apply but logic forces the first swipe to activate context safely.

## How to Test
1. Just double-click the `index.html` file inside your `PAC-MAN` directory.
2. Use **arrow keys or `WASD`** on your keyboard (or try swiping aggressively on a mobile viewport!) to steer Pac-Man. Eat a glowing pellet and hunt the blue, wiggling ghost blobs.
3. Observe how your high score successfully persists through LocalStorage even after a refresh.

Enjoy your stylized retro game experience! Let me know if any collision logic feels slightly off, or if you'd like tuning on the ghost speeds.
