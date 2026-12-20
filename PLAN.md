# 2D Top-Down Arcade Drift Racer — 5-Day Project Plan (3-Developer Team)

**Team Size:** 3 Members | **Stack:** C/C++17 & Raylib | **Timeline:** 5 Days

> **Design Strategy:** A 2D top-down arcade racer (similar to *Micro Machines* or *Circuit Superstars*) avoids 3D asset complexity while letting the team write all drift physics, collision math, and AI steering from scratch—directly fulfilling the "no black boxes" requirement.

---

## 1. Core Feature Scope

- **Custom 2D Drift Physics:** Acceleration, braking, steering, lateral grip (controlled sliding), and surface friction where driving on grass slows the car down.
- **Track & Checkpoint System:** A closed circuit with ordered checkpoints (preventing reverse-lap cheating), lap counter, and lap/best-time tracking.
- **AI Opponents:** 2–3 rival cars using smooth waypoint steering, corner speed control, and basic car-to-car bumping.
- **Game Loop & Polish:** Main menu, 3-2-1 race countdown, dynamic follow-camera, skid marks, drift smoke particles, HUD (speedometer, lap time, race position, minimap), and results screen.
- **F3 Debug ("X-Ray") Mode:** Toggles live overlays of velocity vectors, drift force, collision hitboxes, and AI waypoint paths for clear demonstration during the viva.

---

## 2. Project Folder Structure

Separating simulation, track/AI, and rendering into distinct modules keeps the codebase clean and eliminates Git merge conflicts across all three teammates.

```text
DriftRacer/
├── src/
│   ├── main.cpp            // Window init, fixed-timestep loop, game states (Menu/Race/Finish)
│   ├── car.h / car.cpp     // Car struct, custom 2D drift physics, player input, car collisions
│   ├── ai.h / ai.cpp       // Waypoint steering, speed control for corners, obstacle avoidance
│   ├── track.h / track.cpp // Track geometry, road vs. grass detection, checkpoints & lap logic
│   └── render.h / render.cpp // All Raylib drawing: track, cars, camera, particles, HUD, F3 debug
├── assets/                 // Optional: 1 font (.ttf), simple engine/skid .wav sounds
├── CMakeLists.txt
├── PLAN.md
└── README.md               // Controls + build instructions
```

---

## 3. 3-Person Role Split

| Teammate | Owned Modules | Key Responsibilities |
| --- | --- | --- |
| **Dev 1** (Vehicle Physics & Collisions) | `car.*` | `Car` struct, player input, 2D drift physics (forward vs. lateral velocity via dot product), grass friction slowdown, circle-to-circle car collision math, and `best_lap.txt` persistence. |
| **Dev 2** (Track, Rules & AI) | `track.*`, `ai.*` | Closed circuit geometry, road vs. grass detection, boundary wall bounce, ordered checkpoint & lap validation (anti-cheat), waypoint-following AI steering, corner braking, and obstacle avoidance. |
| **Dev 3** (Visuals, UI & Game Loop) | `main.cpp`, `render.*`, `assets/` | Raylib & CMake setup, fixed-timestep loop, game state machine (`MENU -> COUNTDOWN -> RACING -> FINISHED`), track & car rendering, smooth `Camera2D`, skid marks & smoke particles, HUD/minimap, audio, and `F3` X-Ray debug overlay. |

---

## 4. 5-Day Execution Plan

| Day | Dev 1 (Physics: `car.*`) | Dev 2 (Track & AI: `track.*`, `ai.*`) | Dev 3 (Visuals & Loop: `main.cpp`, `render.*`) | End-of-Day Milestone |
| --- | --- | --- | --- | --- |
| **Day 1**<br>Foundation | Build `Car` struct, player input, and 2D drift physics (velocity, heading angle, grip damping). | Define `TrackSegment`, `Checkpoint`, and `Track` structs plus starter track/road stub helpers. | Set up Raylib + Git repo, fixed-timestep loop, rotating car box rendering, and smooth `Camera2D`. | A drivable car that drifts smoothly around an open screen. |
| **Day 2**<br>Track & Rules | Add `PointToSegmentDistanceSq` helper and wire off-road grass slowdown into `Car` physics. | Design 1 complete closed track (segments, checkpoints, waypoints); implement road/grass detection, wall bounce, and ordered lap logic. | Render closed track road, red/white kerbs, start/finish line, and live lap timer on HUD. | Complete 3-lap time-trial runs with working off-road slowdown and lap timer. |
| **Day 3**<br>Racing & AI | Implement circle-to-circle car-to-car collision (`ResolveCarCollision`) and race progress calculation. | Build waypoint-following AI (`UpdateAIInput`) that slows before sharp turns and avoids nearby cars. | Build state machine (`MENU -> COUNTDOWN -> RACING -> FINISHED`), live race rank (`1st/4`), and results screen. | A full, playable 4-car race from start menu to finish screen. |
| **Day 4**<br>Polish & Juice | Tune drift/grip physics feel and save/load best lap time to a local `best_lap.txt` file. | Tune AI racing lines, corner speed factors, and competitiveness across laps. | Add drift skid marks, tire smoke particles, HUD (speedometer + minimap), and basic `.wav` audio. | Polished presentation that looks, sounds, and feels like a complete arcade game. |
| **Day 5**<br>Debug & Viva | Stress-test high-FPS delta-time parity and multi-car collision edge cases; document physics math. | Stress-test wall sticking, reverse-lap cheating, and AI recovery; document track/AI logic. | Build `F3` X-Ray overlay (velocity/drift vectors, waypoints, hitboxes) and clean up comments. | Bug-free demo where all three teammates can explain every function internally. |

---

## 5. Key Internals for Viva Preparation

To satisfy the "no black boxes" rule, all three teammates should be ready to explain these four underlying mechanisms:

1. **Delta Time (`GetFrameTime()`) & Fixed Timestep:** Accumulating frame delta time into fixed physics steps ensures car speed and drift handling remain identical across 60 Hz and 144 Hz displays.
2. **Double Buffering (`BeginDrawing()` / `EndDrawing()`):** Rendering each frame to an off-screen back buffer before swapping it to the monitor in a single step prevents screen tearing and flickering.
3. **2D Drift Math (Dot Product Projection):** Splitting the car's velocity vector into a *forward component* (preserving momentum) and a *lateral component* (scaled by a grip factor such as `0.92`) produces realistic, controllable drifting.
4. **Custom Collision Detection:** Computing circle-to-circle and point-to-segment distances directly in C++ rather than relying on Raylib's built-in `CheckCollision...` helpers.
