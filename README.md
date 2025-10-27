# Interactive Cockroach Smash Game (p5.js + Real Hand Overlay)

## Overview
A physically responsive interactive game where players smash moving cockroaches using a realistic transparent PNG hand that follows the cursor with easing, squash/stretch animation, and blood particle effects upon hits.

## Patterns Used
- **Mouse Easing / Motion Interpolation** - Smooth hand following with lerp-based easing
- **Particle System** - Blood explosion with physics (gravity, friction, fade-out)

## Technical Highlights
- **Hybrid Rendering**: WEBGL canvas for 3D elements + HTML img overlay for crisp hand image
- **Rotation-aware Hit Detection**: Local coordinate transformation for accurate palm collision
- **Dynamic Texture Loading**: PNG images for both hand and cockroach sprites
- **Multi-kill Support**: Can catch multiple cockroaches in one slap

## Challenges Solved
- Preventing WebGL shader errors by using HTML overlay instead of texture-based rendering
- Calculating accurate strike zone for a rotated/scaled hand image
- Blending 3D cockroach movement with 2D hand overlay seamlessly
- Cockroach rotation based on movement direction for realistic animation

## File Structure
```
├── index.html         # Main game file
├── hand.png          # Transparent hand image (required)
├── roach.png         # Transparent cockroach sprite (required)
└── README.md
```

## How To Run
1. Place `hand.png` and `roach.png` in the same folder as `index.html`
2. Open `index.html` in any modern browser
3. Click to smash cockroaches!

**No server required** — pure client-side p5.js application.

## Future Improvements
- Replace static PNG with full **GLB motion-tracked 3D hand model**
- Add sound effects (slap impact / cockroach squeak)
- Implement difficulty levels, timer, combo system
- Add score animations and visual feedback
- Mobile touch support with multi-touch gestures
