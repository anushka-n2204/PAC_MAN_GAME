# Building the Claymorphism Pac-Man Game

This plan covers the architecture and steps to build the requested fully playable, single-file HTML Pac-Man game with a polished claymorphism UI and advanced ghost AI.

## User Review Required
> [!IMPORTANT]
> The requirements mention using a "Canvas element for the maze + game rendering" but also request "CSS wiggle animation to ghosts", "soft scale animation" on power pellets, and a "radial gradient" + "CSS shadow" on Pac-Man. 
> 
> **Proposed Solution:** I plan to construct the game board with a hybrid approach:
> 1. **Canvas for the Maze & Regular Pellets:** The walls (with rounded caps and inner highlights) and normal pellets will be drawn efficiently on `<canvas>`.
> 2. **DOM Elements for Entities & Power Pellets:** Pac-Man, the Ghosts, and Power Pellets will be rendered as absolutely positioned `<div>` elements floating perfectly over the canvas grid. This allows us to use pure CSS for the wiggle animations, radial gradients, clay drop shadows, squished border-radii, and pulsing animations without writing complex custom canvas rendering logic for these specific CSS effects.
> 
> Is this hybrid approach acceptable, or would you strictly prefer *everything* to be drawn on the Canvas element (which would require simulating CSS animations/gradients in canvas drawing logic)?

## Proposed Architecture & Changes

### 1. `index.html` (Single file)
We will create a single, self-contained `index.html` featuring:
- **Google Fonts Import:** Loading 'Nunito' (800 weight).
- **CSS Styling (`<style>`):** 
  - Implementation of the claymorphism design tokens (colors, shadows, inset highlights).
  - CSS keyframes for ghost wiggling, power pellet pulsing, score popup floating, and modal bouncing.
  - Layout using Flexbox/Grid for the center stage, HUD, and overlay modals.
- **HTML Structure:**
  - Game HUD (Lives using DOM clay icons, Score, Level).
  - Game Container wrapping the `<canvas id="maze">` and the `#entity-layer` for DOM-based Sprites.
  - Modals for "Ready", "Game Over", and "Level Complete".
- **Game Engine (JavaScript):**
  - **Game Loop:** Powered by `requestAnimationFrame` at 60fps. Fixed timestep logic for smooth movement.
  - **Input Handling:** Keyboard event listeners (Arrow keys, WASD) and Touch swipe detectors for mobile.
  - **Audio Engine:** `AudioContext` synthesizers to dynamically generate waka-waka, siren, eat, and death sounds without external files.
  - **Grid & Collision:** 19x21 numeric array map. Pathfinding and smooth tile-to-tile movement.
  - **Ghost AI State Machine:** Chase, Scatter, Frightened, Eaten modes. Blinky (aggressor), Pinky (ambush), Inky (flank), Clyde (random/wander).

## Implementation Steps
1. **Setup & Styling:** Lay out the basic HTML/CSS skeleton. Apply `#fef6e4` background and set up the clay HUD.
2. **Game Grid & Canvas:** Define the 19x21 map. Write the canvas rendering logic for soft indigo walls and regular pellets.
3. **Player & Entities:** Create CSS-styled DOM elements for Pac-Man and Ghosts. Map their `transform: translate` positions to logical grid coordinates.
4. **Game Loop Mechanics:** Implement smooth grid-based movement and collision detection with walls.
5. **Game Rules & AI:** Implement pellet consumption logic, scoring, classic target-tile ghost AI, and the power-pellet chain mechanism.
6. **Polishing via CSS/Audio:** Add Web Audio API synthesizers. Attach the requested CSS animations (wiggle, pulse, death, floating score popups).

## Open Questions
- Do you have a specific map layout in mind, or should I design a standard symmetrical 19x21 maze with tunnels on the sides?
- For the mobile swipe controls, should a single swipe queue the next turn indefinitely until a wall is hit, similar to the classic game's cornering mechanics?

## Verification Plan
### Automated & Manual Verification
- Code structure verification.
- We will manually test the game to ensure it runs at 60fps, ghost behaviors are distinct, the claymorphism aesthetic meets the brief (radial gradients, specific shadows), and sound effects play properly.
