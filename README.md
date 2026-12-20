# DriftRacer — 2D Top-Down Arcade Drift Racer

A 2D top-down arcade drift racer built in **C++** and **Raylib** with custom drift physics, custom collision math, and waypoint AI—written from scratch with **no black boxes**.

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
│   ├── main.cpp            # Window init, fixed-timestep loop, game states (Menu/Race/Finish)
│   ├── car.h / car.cpp     # Car struct, custom 2D drift physics, player input, car collisions
│   ├── ai.h / ai.cpp       # Waypoint steering, speed control for corners, obstacle avoidance
│   ├── track.h / track.cpp # Track geometry, road vs. grass detection, checkpoints & lap logic
│   └── render.h / render.cpp # All Raylib drawing: track, cars, camera, particles, HUD, F3 debug
├── assets/                 # Optional: 1 font (.ttf), simple engine/skid .wav sounds
├── CMakeLists.txt
├── .gitignore
└── README.md
```

---

## 2-Person Role Split

| Teammate | Owned Modules | Key Responsibilities |
| --- | --- | --- |
| **Dev 1** (Simulation & AI) | `car.*`, `ai.*`, `track.*` (logic) | 2D car physics (forward vs. lateral velocity), wall/car collision math, checkpoint & lap validation, AI waypoint steering |
| **Dev 2** (Visuals, UI & Loop) | `main.cpp`, `render.*`, `track.*` (visuals) | Raylib setup, game state machine, track rendering, smooth follow-camera, skid marks & particles, HUD/minimap, audio, F3 debug |

---

## 5-Day Execution Checklist

- [ ] **Day 1 — Foundation**: Raylib setup, `Car` struct & 2D drift physics, rotating car rendering, smooth `Camera2D`.
- [ ] **Day 2 — Track & Rules**: Closed circuit track, road vs. grass detection, boundary wall bounce, ordered checkpoints & lap timer.
- [ ] **Day 3 — Racing & AI**: Waypoint-following AI, circle-based car-to-car collision, state machine (`MENU -> COUNTDOWN -> RACING -> FINISHED`), live race rank (`1st/4`).
- [ ] **Day 4 — Polish & Juice**: Physics/AI tuning, `best_lap.txt` persistence, skid marks, tire smoke particles, HUD (speedometer + minimap), basic audio.
- [ ] **Day 5 — Debug & Viva**: Edge-case stress testing (wall sticking, reverse-lap cheating, high-FPS parity), `F3` X-Ray overlay, code cleanup.
