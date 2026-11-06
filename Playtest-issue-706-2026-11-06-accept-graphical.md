# Playtest evidence — issue #706 — 2026-11-06-accept-graphical

- **Issue:** #706 Open board: draw major grid lines every 5 cells in PAL.C7 Major
- **Build / session id:** `main@5bf6d88` (`game/` identical to the deliverable `007d70c`) · session `issue-706-accept`
- **Coverage mode:** `full` · graphical, 1280×800 desktop, 360×640 and 640×360 mobile, Xvfb on Linux x86_64, Godot 4.7.2, fresh `user://`
- **In-repo run folder:** `docs/playtest/evidence/issue-706/2026-11-06-accept-graphical/manifest.md`

## Results

| Story or protocol | Outcome | Note |
|-------------------|---------|------|
| AC 1 / 10×10 desktop | **pass** | boundary 5 Major, every other boundary Rule, outer edge Rule |
| AC 1 / 15×15 desktop | **pass** | boundaries 5 and 10 Major, 15 Rule |
| AC 1 / 20×20 desktop | **pass** | boundaries 5, 10, 15 Major |
| AC 1 / 10×10 mobile portrait | **pass** | boundary 5 Major at the mobile cell side |
| AC 1 / 20×20 mobile portrait | **pass** | boundaries 5, 10, 15 Major |
| AC 1 / 20×20 mobile landscape | **pass** | boundaries 5, 10, 15 Major |
| AC 2 / production draw path | **pass** | `edge_color` returns `PresentationPalette.MAJOR`; no literal hex |
| AC 3 / geometry | **pass** | cell side, frame, clue bars, and tap areas unchanged |
| `PTU-play-puzzle` P1 | **pass** | gallery → puzzle → result → gallery completes |
| `PTU-play-puzzle` P2 | **pass** | the solved puzzle reads `Done` after Back |
| `PTU-play-puzzle` P3 | **pass** | 20×20 board inside the portrait and landscape frames |

Capture: `capture: RESULT pass (8 shots, 0 checks failed)`, exit 0 —
[`logs/capture.log`](playtest/issue-706/2026-11-06-accept-graphical/logs/capture.log).

## Judged states (graphical run of this build)

| Screenshot | What it shows |
|------------|---------------|
| [01-10x10-desktop](playtest/issue-706/2026-11-06-accept-graphical/screenshots/01-10x10-desktop.png) | 10×10 open board: one darker line at 5 on each axis |
| [02-20x20-desktop](playtest/issue-706/2026-11-06-accept-graphical/screenshots/02-20x20-desktop.png) | 20×20 open board: darker lines at 5, 10, 15 |
| [03-15x15-desktop](playtest/issue-706/2026-11-06-accept-graphical/screenshots/03-15x15-desktop.png) | 15×15 open board: darker lines at 5 and 10, not 15 |
| [04-10x10-mobile-portrait](playtest/issue-706/2026-11-06-accept-graphical/screenshots/04-10x10-mobile-portrait.png) | 10×10 at 360×640 |
| [05-20x20-mobile-portrait](playtest/issue-706/2026-11-06-accept-graphical/screenshots/05-20x20-mobile-portrait.png) | 20×20 at 360×640, one framing |
| [06-20x20-mobile-landscape](playtest/issue-706/2026-11-06-accept-graphical/screenshots/06-20x20-mobile-landscape.png) | 20×20 at 640×360, one framing |
| [07-result](playtest/issue-706/2026-11-06-accept-graphical/screenshots/07-result.png) | the result screen after the last fill |
| [08-gallery-ever-completed](playtest/issue-706/2026-11-06-accept-graphical/screenshots/08-gallery-ever-completed.png) | the solved puzzle reads `Done` |

The rendered frames carry the exact swatches: `#B0BBC3` (Major) and `#C5D0D6`
(Rule) are both present in each desktop capture (790 / 10 966 px on 10×10,
3 420 / 24 282 px on 20×20, 2 250 / 19 485 px on 15×15).

`DBG.2` state dump: [`logs/state-pack-000.json`](playtest/issue-706/2026-11-06-accept-graphical/logs/state-pack-000.json).

In this repository: `docs/playtest/evidence/issue-706/2026-11-06-accept-graphical/`.
