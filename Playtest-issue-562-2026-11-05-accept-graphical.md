# Playtest — issue #562 (empty-line auto-cross removed from the ready edge)

- **Issue:** #562 Remove empty-line auto-cross after ready (`type:task`, `priority:high`; origin: feedback #566)
- **Build / session id:** `main@6ec4077` / `issue-562-accept-main`, `-resume`, `-pause` (Godot 4.7.2 stable, Vulkan Forward+ on llvmpipe under Xvfb, 900×1200; `git diff 3288a38 6ec4077 -- game/play game/records game/presentation/debug_seams.gd game/presentation/state_snapshot.gd` is empty, so the ready edge equals the #562 merge `3288a38`)
- **Coverage mode:** `full` ([coverage.md](https://github.com/waigore/simplenono/blob/main/specs/playtest/coverage.md))
- **Run:** 2026-11-05, graphical (`godot --path game`, not `--headless`), `--debug-seams`, three processes sharing one fresh `HOME` so the relaunch legs are real relaunches
- **Detailed record:** [docs/playtest/evidence/issue-562/2026-11-05-accept-graphical/manifest.md](https://github.com/waigore/simplenono/blob/main/docs/playtest/evidence/issue-562/2026-11-05-accept-graphical/manifest.md)
- **Deterministic quality record:** [issue-562/2026-11-05-verify/manifest.md](https://github.com/waigore/simplenono/blob/main/docs/quality/evidence/issue-562/2026-11-05-verify/manifest.md) (cited, not re-run)

## Results

| Story or protocol | Level | Result |
|-------------------|-------|--------|
| `PTD-ready-and-marks` S1–S4 / P1–P3 (`pack-015`, 117 empty-clue cells) | Design | pass |
| `PTU-mark-input` S2–S5 / P1–P5 (`pack-018`) | UX | pass |
| `PTD-ready-and-marks` P2, cross-first start (`pack-016`) | Design | pass |
| `PTD-crosses-and-fills` S1–S3 / P1–P2 (`pack-183`, 295 player crosses, 232 on empty-clue lines) | Design | pass |
| `PTU-leave-resume` S1–S5 / P1–P3 (`pack-019`) | UX | pass |
| `PTD-solve-and-pb`, `PTD-pack-finished`, `PTU-play-puzzle`, `PTU-settings`, `PTU-gallery-reset`, `PTU-gallery-layout` | — | N/A — the deliverable changes the ready edge and the attempt status derivation only |

Final lines: `capture: RESULT pass phase=main|resume|pause` (9 + 3 + 2 shots), **89 `capture: PASS` checks, 0 failures**, exit 0 each; 200 puzzles accepted, 0 rejected.
Headline checks: after ready on a fresh `pack-015` board — 0 crosses, 0 fills, all 117 empty-clue cells clear, attempt `not_started`; first fill and first cross each set `in_progress`; reopen after leave and after a pause-quit restored the same marks with **0** crosses and elapsed continuing (7 → 11 → 15).

## Screenshots

All images come from this graphical run of this build.

| File | Protocol / pass item | What it shows |
|------|----------------------|---------------|
| [01-gallery-fresh.png](playtest/issue-562/2026-11-05-accept-graphical/screenshots/01-gallery-fresh.png) | context | Fresh gallery after `DBG.reset_puzzle` over all 200 ids |
| [02-ready-015-during-beat.png](playtest/issue-562/2026-11-05-accept-graphical/screenshots/02-ready-015-during-beat.png) | `PTD-ready-and-marks` S1/P1 | `pack-015` during get-set-ready: the attempted mark left the cell clear |
| [03-ready-015-after-ready-empty-lines-clear.png](playtest/issue-562/2026-11-05-accept-graphical/screenshots/03-ready-015-after-ready-empty-lines-clear.png) | `PTD-ready-and-marks` P2 | After ready: no cross anywhere, six empty clue rows and three empty clue columns all clear |
| [04-ready-015-marks-and-pause.png](playtest/issue-562/2026-11-05-accept-graphical/screenshots/04-ready-015-marks-and-pause.png) | `PTD-ready-and-marks` P1/P3 | Fill, complement cross, wrong fill, paused with elapsed frozen and marks blocked |
| [05-mark-018-input.png](playtest/issue-562/2026-11-05-accept-graphical/screenshots/05-mark-018-input.png) | `PTU-mark-input` P1–P5 | `pack-018` after fill, clear, complement, and the drag run |
| [06-cross-first-016-in-progress.png](playtest/issue-562/2026-11-05-accept-graphical/screenshots/06-cross-first-016-in-progress.png) | `PTD-ready-and-marks` P2 (cross-first) | `pack-016`: the player's first cross, attempt `in_progress` |
| [07-crossed-183-empty-lines.png](playtest/issue-562/2026-11-05-accept-graphical/screenshots/07-crossed-183-empty-lines.png) | `PTD-crosses-and-fills` P2 | `pack-183` with all 295 non-solution cells crossed, empty clue lines included, not solved |
| [08-result-183.png](playtest/issue-562/2026-11-05-accept-graphical/screenshots/08-result-183.png) | `PTD-crosses-and-fills` P1 | Solved from fills while every cross is still held |
| [09-gallery-019-in-progress.png](playtest/issue-562/2026-11-05-accept-graphical/screenshots/09-gallery-019-in-progress.png) | `PTU-leave-resume` S2 | `pack-019` tile reading In progress after Leave |
| [10-gallery-019-after-relaunch.png](playtest/issue-562/2026-11-05-accept-graphical/screenshots/10-gallery-019-after-relaunch.png) | `PTU-leave-resume` S3 | The tile still In progress after the process exited |
| [11-puzzle-019-resumed.png](playtest/issue-562/2026-11-05-accept-graphical/screenshots/11-puzzle-019-resumed.png) | `PTU-leave-resume` P1/P2 | Reopened `pack-019` after ready: 3 restored fills, empty clue lines clear, no auto-cross |
| [12-settings-paused-019.png](playtest/issue-562/2026-11-05-accept-graphical/screenshots/12-settings-paused-019.png) | `PTU-leave-resume` S4 | `UI-settings` while the attempt is paused |
| [13-gallery-019-after-pause-quit.png](playtest/issue-562/2026-11-05-accept-graphical/screenshots/13-gallery-019-after-pause-quit.png) | `PTU-leave-resume` S5 | The tile after the pause-then-quit relaunch |
| [14-puzzle-019-after-pause-quit.png](playtest/issue-562/2026-11-05-accept-graphical/screenshots/14-puzzle-019-after-pause-quit.png) | `PTU-leave-resume` P3 | Reopened after the pause-quit: marks and elapsed restored, empty clue lines clear |

## Logs

| File | Content |
|------|---------|
| [capture-main.log](playtest/issue-562/2026-11-05-accept-graphical/logs/capture-main.log) | Phase `main`: ready/marks, mark input, cross-first, crossed board, leave; every check, shot, and `TEL` line (`session=issue-562-accept-main`) |
| [capture-resume.log](playtest/issue-562/2026-11-05-accept-graphical/logs/capture-resume.log) | Phase `resume` (first relaunch): gallery tile, reopen restore, elapsed ticking, pause |
| [capture-pause.log](playtest/issue-562/2026-11-05-accept-graphical/logs/capture-pause.log) | Phase `pause` (second relaunch): restore after the pause-quit |
| [state-pack-019.json](playtest/issue-562/2026-11-05-accept-graphical/logs/state-pack-019.json) | `SIT.3` state dump of `pack-019` from the pause-quit phase |
| [state-attempt.json](playtest/issue-562/2026-11-05-accept-graphical/logs/state-attempt.json) | `SIT.3` state dump at the end of the `main` phase |

Notes: the resume and pause phases both dump `state-pack-019.json`; the copy kept here is the pause-quit one.
