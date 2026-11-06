# Playtest evidence — issue #693 — 2026-11-06-accept-graphical

- **Issue:** #693 Gallery persisted incomplete-only filter toggle
- **Build / session id:** `main@23e1856` · session `issue-693-accept`
- **Coverage mode:** `full` · graphical, 900×1200 and 1080×900 Xvfb on Linux x86_64, Godot 4.7.2, fresh `user://`
- **In-repo run folder:** `docs/playtest/evidence/issue-693/2026-11-06-accept-graphical/manifest.md`

## Results

| Story or protocol | Outcome | Note |
|-------------------|---------|------|
| AC 2 / default off | **pass** | first launch with no document: C5 off, `Off · shows all 200` |
| AC 2 / durable, survives relaunch | **pass** | C5 on stores `incomplete-only=true`; a fresh child process reads `stored=true shown=true` |
| AC 3 / off lists all pack puzzles | **pass** | `tiles=200`, R1 `Completed 1 / 200` |
| AC 4 / on hides ever-completed | **pass** | solved `pack-000` hidden; `pack-001` in progress stays; `199 of 200` |
| AC 5 / toggle updates in place | **pass** | same gallery view before and after both flips; off restores 200 |
| `US1.14` / focus skips hidden tiles | **pass** | no hidden tile in the keyboard-order walk |
| `PTU-gallery-reset` P2 / reset reappears | **pass** | with C5 on, a reset puzzle returns to R2; `tiles=200` |
| `US1.14` / `EX.confirm` blocks C5 | **pass** | C5 `disabled` behind the box; live again after Cancel |
| `PTU-gallery-layout` P1 / P2 | **pass** | R1, R3 and tiles fit 1080×900 (4 columns) and 900×1200 (2 columns) |

Capture: `capture: RESULT pass (7 shots, 0 checks failed)`, exit 0 —
[`logs/capture.log`](playtest/issue-693/2026-11-06-accept-graphical/logs/capture.log).

## Judged states (graphical run of this build)

| Screenshot | What it shows |
|------------|---------------|
| [01-filter-off-all-puzzles](playtest/issue-693/2026-11-06-accept-graphical/screenshots/01-filter-off-all-puzzles.png) | 900×1200, first launch: C5 off in its filter row below R1, 200 tiles |
| [02-filter-on-hides-completed](playtest/issue-693/2026-11-06-accept-graphical/screenshots/02-filter-on-hides-completed.png) | C5 on: `On · hides completed`, the solved tile gone |
| [03-completed-hidden-below-fold](playtest/issue-693/2026-11-06-accept-graphical/screenshots/03-completed-hidden-below-fold.png) | C5 on, grid at the top: the narrowed list |
| [04-reset-reappears](playtest/issue-693/2026-11-06-accept-graphical/screenshots/04-reset-reappears.png) | after a reset with C5 on: the reset tile is back |
| [05-filter-off-again](playtest/issue-693/2026-11-06-accept-graphical/screenshots/05-filter-off-again.png) | C5 off again: all 200 back |
| [06-wide-filter-row](playtest/issue-693/2026-11-06-accept-graphical/screenshots/06-wide-filter-row.png) | 1080×900: R3 row and four columns inside the frame |
| [07-confirm-blocks-c5](playtest/issue-693/2026-11-06-accept-graphical/screenshots/07-confirm-blocks-c5.png) | `EX.confirm`: C5 and the chrome draw disabled |

`DBG.2` state dump: [`logs/state-attempt.json`](playtest/issue-693/2026-11-06-accept-graphical/logs/state-attempt.json).

In this repository: `docs/playtest/evidence/issue-693/2026-11-06-accept-graphical/`.
