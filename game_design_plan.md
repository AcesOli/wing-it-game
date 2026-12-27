# Game Design & Build Plan: *Wing It!* (3D Browser Edition)

## 1. Core Concept
A **3D, low-poly, colorful browser game** (built with HTML5 + Three.js) where players design custom aircraft using a node-snapping builder, fly across an **Islands & Ocean** archipelago, take on **contracts and passenger flights** to build their pilot career, and experience hilarious or intense **crash physics** when things go wrong.

---

## 2. Plane Builder (Node-Snapping Hangar)
Players build aircraft by picking a core fuselage and snapping parts onto attachment nodes (wing mounts, engine hardpoints, tail slot, belly/underwing mounts, cockpit).

### Part Categories
- **Fuselages / Cabins**: Light Scout Frame, Cargo Hull, Passenger Cabin (adds passenger seats for airline missions).
- **Wings & Tails**: Glider Wings (high lift, fragile), Stunt Wings (agile), Heavy Cargo Wings, Stabilizer Tails.
- **Propulsion**: Propeller Engine (fuel-efficient), Jet Turbine (fast, high fuel burn), **Rocket Boosters & Afterburners** (burst thrust).
- **Landing & Water Gear**: Standard Wheels, **Pontoons / Water Floats** (lets you land and take off directly on the ocean).
- **Special Gadgets**:
  - **Parachute / Emergency Eject Seat** (deploy mid-air to save your pilot & reputation during a catastrophic crash).
  - **Cargo Hook** (pick up and drop crates on islands or boats).

### Live Builder Stats
As parts snap on, the hangar displays live gauges:
- **Thrust-to-Weight Ratio** (can it take off?)
- **Lift & Stability** (how easy it is to fly)
- **Fuel Capacity** & **Passenger/Cargo Capacity**
- **Build Cost** (unlockable parts purchased with career cash)

---

## 3. Flight Controls & Settings
Players can switch settings anytime from the pause/settings menu:

### Flight Control Modes
| Mode | Feel | Controls |
| :--- | :--- | :--- |
| **Arcade (Default)** | Easy, snappy, auto-leveling | `W/S` pitch, `A/D` turn/bank, `Shift` throttle, `Space` boost, `E` eject/parachute, `G` cargo hook |
| **Sim-Lite** | Full 3-axis control, stall physics | `W/S` pitch, `A/D` roll, `Q/E` yaw, `R/F` throttle slider, `Space` boost, `X` eject, `G` cargo hook |

### Crash Physics Modes
| Mode | Behavior |
| :--- | :--- |
| **Goofy & Chaotic** | Parts snap off with dramatic bounces, wings spin away, plane tumbles, funny eject/ragdoll launch, exaggerated sparks & smoke. |
| **Semi-Realistic** | Impact speed & G-force damage specific parts; losing a wing or engine makes the plane pull/spin while trailing fire and smoke, letting skilled pilots attempt an emergency water or runway landing. |

---

## 4. Career Mode (Contracts + Pilot Ranking)
Combines **Contract Missions** (earn cash to buy parts and unlock islands) with an **Airline / Pilot Career** (rank up from Rookie to Sky Legend).

- **Pilot Ranks**: Rookie → Island Hopper → Bush Pilot → Cargo Captain → Ace Aviator → Sky Legend.
- **Reputation System**: Smooth landings, on-time deliveries, and keeping passengers happy boost reputation; crashing with passengers or failing contracts lowers it (using the Eject Seat saves your pilot bonus!).
- **Mission Types**:
  1. **Passenger Shuttle**: Fly passengers between island runways (bonus for gentle touchdown).
  2. **Cargo Drop / Hook**: Deliver supplies to cliffside strips or moving boats.
  3. **Carrier Landing**: Touch down on a **moving aircraft carrier** at sea.
  4. **Sky Rings**: Fly through floating ring courses around cliffs and islands.
- **Progression**: Spend earned cash in the Hangar to unlock stronger engines, pontoons, passenger cabins, rocket boosters, and new starting islands.

---

## 5. World & Dynamic Challenges (Islands & Ocean)
A bright, low-poly tropical archipelago with distinct landmarks:
- **Home Island**: Main runway, hangar, and starter contracts.
- **Cliffside Outpost**: High-elevation short runway for tricky takeoffs/landings.
- **Atoll & Lagoon**: Calm water zones ideal for pontoon/seaplane missions.
- **Moving Targets**: Patrolling **Aircraft Carrier**, cargo boats, and floating stunt rings.

### Dynamic Systems
- **Fuel**: Engines consume fuel based on throttle; rocket boosters burn fast. Refuel at any island runway or carrier.
- **Wind & Turbulence**: Visible wind streaks and gusts near cliffs and during storms that push the plane.
- **Day/Night & Weather**: Toggleable or cycling presets — **Sunshine**, **Golden Sunset**, and **Tropical Storm** (rain, darker skies, stronger wind).

---

## 6. Phased Build Roadmap
To get a fun, playable game quickly and expand it cleanly:

1. **Phase 1 — Playable Core (v1)**:
   - 3D Three.js Islands & Ocean world (runway, ocean, islands, low-poly sky).
   - Node-snapping Plane Builder (fuselage, wings, tail, engines, wheels/pontoons).
   - Both **Arcade** and **Sim-Lite** flight controls + Fuel gauge.
2. **Phase 2 — Crash Physics & Gadgets**:
   - **Goofy/Chaotic** and **Semi-Realistic** crash physics toggle in Settings.
   - Rocket Boosters, Parachute/Eject Seat, Water Pontoons, and Cargo Hook.
3. **Phase 3 — Career Mode & Missions**:
   - Cash, Pilot Rank, Reputation, Part Shop, and Contract board (Passenger, Cargo, Rings, Moving Aircraft Carrier).
   - Local save system (`localStorage`) so progress is kept.
4. **Phase 4 — Weather, Wind & Polish**:
   - Wind/turbulence zones, Day/Night + Weather (Sunshine, Sunset, Storm), sound effects (Web Audio engine hum, boost roar, crash bangs), and HUD polish.
