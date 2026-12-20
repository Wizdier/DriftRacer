# AGENTS.md — AI Coding Assistant Instructions & Safety Rules

This file defines mandatory rules for any AI coding agent or assistant working in the **DriftRacer** repository.

---

## 1. Git Branch & Pull Request Policy (Strict)

- **NEVER push directly to `main`.** Do not commit directly on `main`, do not push to `origin/main`, and do not bypass branch rules.
- **Always work on a dedicated feature/fix/docs branch** created from an up-to-date `main` (for example: `feat/day1-car-physics`, `fix/wall-bounce`, `docs/update-readme`).
- **Always open a Pull Request (PR)** for every update (for example via `gh pr create`), including:
  - A clear summary of what changed and why.
  - Which module(s) and teammate role(s) are affected.
  - Exact build/test commands run and their observed results (or an explicit note if no compiler/runtime check was executed).
- **NEVER merge a PR autonomously.** A PR may only be merged after a human team member reviews the diff, confirms all checks pass, and explicitly merges or approves merging.
- **NEVER rewrite shared Git history.** Do not run `git push --force`, `git push --force-with-lease` on shared branches, or delete remote branches created by teammates without explicit instruction.

---

## 2. Course Rules: "No Black Boxes" & Team Ownership

- **Write core systems from scratch.** Do not introduce external physics engines (e.g., Box2D, Bullet), external AI/LLM APIs, or Raylib's `CheckCollision...` helpers for car-to-car or car-to-track collision detection.
- **Keep code viva-ready.** Prefer clean, readable C++17 (structs + focused functions) over unnecessary abstraction, and add concise comments explaining *why* non-obvious math or physics steps work so all three teammates can explain every function.
- **Respect the 3-developer module split** (see `PLAN.md` and `README.md`):
  - **Dev 1:** `src/car.h`, `src/car.cpp`
  - **Dev 2:** `src/track.h`, `src/track.cpp`, `src/ai.h`, `src/ai.cpp`
  - **Dev 3:** `src/main.cpp`, `src/render.h`, `src/render.cpp`, `assets/`
- **Minimize merge conflicts.** Keep each PR scoped to the requested task/module. Avoid modifying another developer's files unless required by a shared header change, and call out any header/interface changes prominently in the PR description.
- **Do not write unrequested implementation code.** Only implement features the user explicitly asks for.

---

## 3. Build, Verification & Reporting Integrity

- **Compile with warnings enabled before opening a PR** whenever a C++ toolchain and CMake are available:
  ```powershell
  cmake -B build
  cmake --build build --config Release
  ```
  Fix all errors and compiler warnings (`/W4` on MSVC; `-Wall -Wextra -Wpedantic` on GCC/Clang). Never disable or suppress warnings in `CMakeLists.txt` to hide issues.
- **Verify edge cases relevant to the change:**
  - Fixed-timestep parity (`FIXED_DT` + clamped `GetFrameTime()`) so physics behave identically across 60 Hz and 144 Hz displays.
  - Zero-length / division-by-zero guards (`1e-6f` epsilon checks in vector normalization and `PointToSegmentDistanceSq`).
  - Anti-cheat ordered checkpoints and wall-bounce behavior (no wall sticking or reverse-lap skipping).
- **Never fabricate or extrapolate test results.** Only report a build or test as passing if you ran it after your final edit and observed it succeed. If no compiler is installed in the environment, state that clearly in the PR.

---

## 4. Repository, File & Secret Safety

- **Inspect `git status` and `git diff` before committing.** Never stage or commit:
  - Build outputs or dependencies (`build/`, `_deps/`, `*.exe`, `*.obj`, `*.o`, `*.pdb`)
  - Runtime artifacts (`best_lap.txt`) or IDE user settings (`.vscode/`, `.vs/`, `.idea/`)
  - Secrets, API keys, tokens, `.env` files, or personal/system paths.
- **No destructive operations without explicit confirmation.** Never run `git reset --hard`, `git clean -fd`, `rm -rf`, or delete existing teammate code/assets unless explicitly asked.
- **Keep `CMakeLists.txt` and `.gitignore` clean.** Only update build configuration or ignore rules when intentionally adding/removing source files or asset rules.
