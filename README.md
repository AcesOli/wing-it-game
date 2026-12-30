# Wing It! — 3D Plane Builder & Flight Career

A 3D browser game built with **Three.js**, featuring procedural PBR textures, organic fBM-displaced island terrain, airfoil aircraft geometry, and a custom GLSL atmospheric sky shader.

## Features
- **Node-Snapping Plane Builder**: Swap fuselages, wings, engines, tails, landing gear (wheels or water pontoons), and special gadgets (rocket boosters, eject seat + parachute, cargo hook).
- **Islands & Ocean World**: Home Island runway, Cliffside Outpost, Atoll Lagoon, moving Aircraft Carrier, patrolling Cargo Boat, and floating Sky Rings.
- **Flight Controls Toggle**: Switch anytime between **Arcade** (auto-leveling) and **Sim-Lite** (Pitch, Roll, Yaw, Throttle).
- **Crash Physics Toggle**: **Goofy & Chaotic** (parts burst apart) or **Semi-Realistic Damage**.
- **Career Mode**: Contracts, cash, XP, Pilot Ranks (Rookie → Sky Legend), and Reputation saved in `localStorage`.
- **Weather & Atmosphere**: Sunshine, Golden Sunset, and Tropical Storm with animated ocean waves, drifting soft clouds, and PMREM sky reflections.

## Photoscanned Assets (CC0)
This repo includes real CC0 photoscanned `.gltf` models with 1k PBR maps (`diff`, `nor_gl`, `arm`) from [Poly Haven](https://polyhaven.com/models):
- `assets/barrel_03/` — weathered fuel drums near the hangar & Cliffside Outpost
- `assets/wooden_crate_02/` — supply crates near the hangar & used for cargo drops (`G`)
- `assets/rock_face_01/` — rock cliff faces flanking the islands

## 3D Aircraft Models (Blender-Separated Modular Parts)
- `assets/planes/parts/{a320,b747,crj9,c182}/` — 36 modular `.glb` parts (`cockpit`, `fuselage`, `tailcone`, `wing_l`, `wing_r`, `engine_l`/`engine_r`/`engine`, `tail_v`, `tail_h`, `gear`) separated using **Blender 4.0** from [FlightAirMap-3dmodels](https://github.com/Ysurac/FlightAirMap-3dmodels) (originating from FlightGear / FGMEMBERS), licensed under **GNU GPL v2** (see `assets/planes/A320_LICENSE_GPLv2.txt`).
- `assets/planes/parts/manifest.json` — assembled Hangar coordinates, bounding sizes, and triangle counts for each modular part.
- `assets/planes/A320.glb` — full separated-node Airbus A320 model (GPLv2).
- `assets/planes/airbus_a320-200_v2.glb` — **Airbus A320-200 V2** by [Dlourine](https://sketchfab.com/fDlruosne) on [Sketchfab](https://sketchfab.com/3d-models/airbus-a320-200-v2-c078f9af15884a6b820c7e778831b110), licensed under **CC-BY-4.0**.

## How to Play
1. **GitHub Pages (Recommended for photoscanned assets)**: In this repo's **Settings → Pages**, set Source to **Deploy from a branch** → `main` / `/ (root)` to get a live playable URL.
2. **Locally**: Double-click `index.html` to play immediately with procedural fallbacks (browsers block local `.gltf` fetches over `file://`), or serve the folder locally with `python3 -m http.server 8000` and open `http://localhost:8000` to see the photoscanned `.gltf` assets.

See [game_design_plan.md](game_design_plan.md) for the full design plan.
