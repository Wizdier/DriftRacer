# DriftRacer — 2D Top-Down Arcade Drift Racer

A 2D top-down arcade drift racer built in **C++17** and **Raylib** with custom drift physics, custom collision math, and waypoint AI—written from scratch with **no black boxes**.

For the full 5-day blueprint and viva preparation notes, see [PLAN.md](PLAN.md).

---

## Planned Controls

| Key | Action |
| --- | --- |
| `W` / `Up Arrow` | Accelerate |
| `S` / `Down Arrow` | Brake / Reverse |
| `A` / `D` or `Left` / `Right` | Steer |
| `Space` | Handbrake (slide / drift) |
| `F3` | Toggle **X-Ray Debug** overlay (velocity vectors, drift force, hitboxes, AI waypoints) |
| `Esc` | Quit |

---

## Prerequisites & Building

### Prerequisites
- A C++17 compiler (`g++` via MSYS2/MinGW-w64, `clang++`, or MSVC / Visual Studio Build Tools)
- [CMake](https://cmake.org/download/) (3.16 or newer)
- Git (used by CMake `FetchContent` to download Raylib 5.5 automatically if not installed locally)

### Build & Run (CMake)

```powershell
# From the DriftRacer/ root directory:
cmake -B build
cmake --build build --config Release

# Run (Windows / MSVC multi-config):
.\build\Release\DriftRacer.exe

# Run (MinGW / Ninja / Linux / macOS single-config):
.\build\DriftRacer.exe   # or ./build/DriftRacer on Linux/macOS
```

---

## Project Folder Structure

```text
DriftRacer/
├── src/
│   ├── main.cpp              # Window init, fixed-timestep loop, game states (Menu/Race/Finish)
│   ├── car.h / car.cpp       # Car struct, custom 2D drift physics, player input, car collisions
│   ├── ai.h / ai.cpp         # Waypoint steering, speed control for corners, obstacle avoidance
│   ├── track.h / track.cpp   # Track geometry, road vs. grass detection, checkpoints & lap logic
│   └── render.h / render.cpp # All Raylib drawing: track, cars, camera, particles, HUD, F3 debug
├── assets/                   # Optional: 1 font (.ttf), simple engine/skid .wav sounds
├── CMakeLists.txt
├── PLAN.md                   # Full 3-dev, 5-day project plan & viva prep
├── .gitignore
└── README.md
```

---

## 3-Person Role Split

| Teammate | Owned Modules | Key Responsibilities |
| --- | --- | --- |
| **Dev 1** (Physics & Collisions) | `car.*` | `Car` struct, player input, 2D drift physics (forward vs. lateral velocity), grass friction, circle-to-circle car collisions, `best_lap.txt` persistence |
| **Dev 2** (Track, Rules & AI) | `track.*`, `ai.*` | Closed circuit geometry, road vs. grass detection, wall bounce, ordered checkpoint & lap validation, waypoint AI steering & corner braking |
| **Dev 3** (Visuals, UI & Loop) | `main.cpp`, `render.*`, `assets/` | Raylib setup, fixed-timestep loop, game state machine, track/car rendering, smooth `Camera2D`, skid marks & particles, HUD/minimap, audio, `F3` debug |

---

## 5-Day Execution Checklist

- [ ] **Day 1 — Foundation**: Raylib setup (`Dev 3`), `Car` struct & 2D drift physics (`Dev 1`), track structs/stubs (`Dev 2`), rotating car + smooth `Camera2D` (`Dev 3`).
- [ ] **Day 2 — Track & Rules**: Grass slowdown & distance math (`Dev 1`), closed circuit, road/grass detection, wall bounce & ordered laps (`Dev 2`), track/kerb rendering & lap timer (`Dev 3`).
- [ ] **Day 3 — Racing & AI**: Circle car-to-car collisions (`Dev 1`), waypoint-following AI (`Dev 2`), state machine (`MENU -> COUNTDOWN -> RACING -> FINISHED`) & live race rank (`Dev 3`).
- [ ] **Day 4 — Polish & Juice**: Physics tuning & `best_lap.txt` (`Dev 1`), AI competitiveness tuning (`Dev 2`), skid marks, smoke particles, HUD minimap & audio (`Dev 3`).
- [ ] **Day 5 — Debug & Viva**: Collision & high-FPS stress tests (`Dev 1`), wall-stick & reverse-lap anti-cheat tests (`Dev 2`), `F3` X-Ray overlay & code cleanup (`Dev 3`).
