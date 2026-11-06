# Playtest evidence — issue #654 — 2026-11-06-accept-graphical

- **Issue:** #654 Hint-free solve status + gallery star
- **Build / session id:** `main@377af2b` · session `issue-654-accept`
- **Coverage mode:** `full` · graphical, 900×1200 Xvfb on Linux x86_64, Godot 4.7.2, fresh `user://`
- **In-repo run folder:** `docs/playtest/evidence/issue-654/2026-11-06-accept-graphical/manifest.md`

## Results

| Story or protocol | Outcome | Note |
|-------------------|---------|------|
| `PTD-solve-and-pb` S4 / P4 (earn) | **pass** | a real clean solve (39 pointer fills) set ever-completed and hint-free |
| Issue AC / star upper-left | **pass** | `PER.R7` star at the thumb's upper-left: 18 Ink px; held 14 px at 6 px (`UIS.I1`) |
| `PTD-solve-and-pb` S4 / P4 (void) | **pass** | an enable mid-attempt cleared the flag at once; gallery entry and tile drop the star (0 Ink px) |
| Issue AC / unused enable | **pass** | solved with the assist enabled but unused: hint-free stays false, no star |
| `PTD-solve-and-pb` S4 / P4 (re-earn) | **pass** | a later clean solve re-earns; star back on the tile |
| `PTU-gallery-reset` P1 | **pass** | Cancel kept ever-completed, hint-free, and the PB |
| `PTU-gallery-reset` P2 | **pass** | Confirm cleared ever-completed, PB, and hint-free; tile `Not started`, no star |

Capture: `capture: RESULT pass (7 shots, 0 checks failed)`, exit 0 —
[`logs/capture.log`](playtest/issue-654/2026-11-06-accept-graphical/logs/capture.log).

## Judged states (graphical run of this build)

| Screenshot | What it shows |
|------------|---------------|
| [01-clean-solve-sets-hint-free](playtest/issue-654/2026-11-06-accept-graphical/screenshots/01-clean-solve-sets-hint-free.png) | result screen after the clean solve; record carries hint-free |
| [02-gallery-star-upper-left](playtest/issue-654/2026-11-06-accept-graphical/screenshots/02-gallery-star-upper-left.png) | gallery tile with the Ink star at the thumb's upper-left |
| [03-enabled-hint-voids](playtest/issue-654/2026-11-06-accept-graphical/screenshots/03-enabled-hint-voids.png) | gallery after the mid-attempt enable: no star |
| [04-unused-enable-no-star](playtest/issue-654/2026-11-06-accept-graphical/screenshots/04-unused-enable-no-star.png) | gallery after solving with the assist enabled but unused: no star |
| [05-clean-solve-re-earns](playtest/issue-654/2026-11-06-accept-graphical/screenshots/05-clean-solve-re-earns.png) | gallery after a later clean solve: star back |
| [06-reset-confirm](playtest/issue-654/2026-11-06-accept-graphical/screenshots/06-reset-confirm.png) | `EX.confirm` for the hint-free puzzle |
| [07-reset-clears-hint-free](playtest/issue-654/2026-11-06-accept-graphical/screenshots/07-reset-clears-hint-free.png) | tile back to Default with no star |

## Logs

- [`logs/capture.log`](playtest/issue-654/2026-11-06-accept-graphical/logs/capture.log) — the run's console (PASS/FAIL, star pixel readings).
- [`logs/state-pack-004.json`](playtest/issue-654/2026-11-06-accept-graphical/logs/state-pack-004.json) — `DBG.2` state dump.
