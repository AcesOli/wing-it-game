# Wing It! — 3D Plane Builder & Flight Career

A 3D browser game built with **Three.js**, featuring procedural PBR textures, organic fBM-displaced island terrain, airfoil aircraft geometry, and a custom GLSL atmospheric sky shader.

## Features
- **Node-Snapping Plane Builder**: Swap fuselages, wings, engines, tails, landing gear (wheels or water pontoons), and special gadgets (rocket boosters, eject seat + parachute, cargo hook).
- **Islands & Ocean World**: Home Island runway, Cliffside Outpost, Atoll Lagoon, moving Aircraft Carrier, patrolling Cargo Boat, and floating Sky Rings.
- **Flight Controls Toggle**: Switch anytime between **Arcade** (auto-leveling) and **Sim-Lite** (Pitch, Roll, Yaw, Throttle).
- **Crash Physics Toggle**: **Goofy & Chaotic** (parts burst apart) or **Semi-Realistic Damage**.
- **Career Mode**: Contracts, cash, XP, Pilot Ranks (Rookie → Sky Legend), and Reputation saved in `localStorage`.
- **Weather & Atmosphere**: Sunshine, Golden Sunset, and Tropical Storm with animated ocean waves, drifting soft clouds, and PMREM sky reflections.

## How to Play
1. **Locally**: Download `index.html` and double-click it to open in any modern browser (Chrome, Edge, Firefox, Safari). Requires internet access to load Three.js from `cdn.jsdelivr.net`.
2. **GitHub Pages**: In this repo's **Settings → Pages**, set Source to **Deploy from a branch** → `main` / `/ (root)` to get a live playable URL.

See [game_design_plan.md](game_design_plan.md) for the full design plan.
