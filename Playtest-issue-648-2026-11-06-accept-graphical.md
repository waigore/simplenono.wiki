# Playtest evidence — issue #648 — 2026-11-06-accept-graphical

- **Issue:** #648 Hint systems + hint-free gallery star
- **Build / session id:** `main@ffb6e29` · session `issue-648-accept`
- **Coverage mode:** `full` · graphical, 390×844 / 1280×800 / 900×1200 Xvfb on Linux x86_64, Godot 4.7.2, fresh `user://` per phase
- **In-repo run folder:** `docs/playtest/evidence/issue-648/2026-11-06-accept-graphical/manifest.md`

## Results

| Story or protocol | Outcome | Note |
|-------------------|---------|------|
| `PTU-settings` S1 / P1 | **pass** | cold start on `UI-menu`; C1 reaches `UI-gallery`; gallery C3 opens `UI-settings`; C3 Back returns |
| `PTU-settings` S2 / P2 | **pass** | C5 and C6 flip On; the store holds both; the values stick on reopen |
| `PTU-settings` S3 / P2 | **pass** | a fresh process on the same `user://` still shows C5/C6 On; C7 stayed Off |
| `PTU-settings` S6 / P5 | **pass** | a fresh attempt is eligible; enabling C6 while paused makes it ineligible and latches the enable |
| `PTU-play-hints` S1–S3 / P1 / F1 | **pass** | F8 ghosts only with single-line; F8+F9 with multi-line; both off leaves 0 ghosts; marks unchanged |
| `PTU-play-hints` S4–S5 / P1 | **pass** | a fill tap shades r5c3–r5c8 (the max legal run); only the tap's own mark changed; toggle-off clears the shade |
| `PER.R8` / `PAL.K7` | **pass** | C8 `#8FA2AF` ghost at 0.85 over Paper `(158,175,186)`; C9 `#C2CDD4` shade at 0.55 over Paper `(217,224,228)`; the two read distinct |
| `PTD-solve-and-pb` S4 / P4 / F3 | **pass** | clean solve sets hint-free; enable during an active attempt clears it; a later clean solve re-earns |
| `PTU-gallery-reset` S1–S3 / P1–P2 | **pass** | Cancel keeps ever-completed/hint-free/PB; Confirm clears all three; the tile returns to `Not started` |
| `US1.8`–`US1.11` | **pass** | the toggles, overlays, and shade behave as the stories state |
| `MC.settings-*`, `MC.puzzle*`, `MC.gallery-*` | **pass** | the approved rows, overlay/shade states, and star placement on the mobile and desktop frames |

Capture: `capture: RESULT pass` on every phase (9 + 1 + 6 + 4 shots, 0 checks failed), exit 0 —
[`logs/capture-first.log`](playtest/issue-648/2026-11-06-accept-graphical/logs/capture-first.log),
[`logs/capture-relaunch.log`](playtest/issue-648/2026-11-06-accept-graphical/logs/capture-relaunch.log),
[`logs/capture-star.log`](playtest/issue-648/2026-11-06-accept-graphical/logs/capture-star.log),
[`logs/capture-desktop.log`](playtest/issue-648/2026-11-06-accept-graphical/logs/capture-desktop.log).

## Judged states (graphical run of this build)

| Screenshot | What it shows |
|------------|---------------|
| [01-settings-default](playtest/issue-648/2026-11-06-accept-graphical/screenshots/01-settings-default.png) | 390×844: C5/C6/C7 default Off |
| [02-settings-toggled](playtest/issue-648/2026-11-06-accept-graphical/screenshots/02-settings-toggled.png) | C5 and C6 On |
| [03-settings-reopened](playtest/issue-648/2026-11-06-accept-graphical/screenshots/03-settings-reopened.png) | the values stick on reopen |
| [04-void-on-enable](playtest/issue-648/2026-11-06-accept-graphical/screenshots/04-void-on-enable.png) | the paused puzzle after enabling C6 |
| [05-single-line-overlays](playtest/issue-648/2026-11-06-accept-graphical/screenshots/05-single-line-overlays.png) | F8 ghost crosses and fills, no marks |
| [06-multi-line-overlays](playtest/issue-648/2026-11-06-accept-graphical/screenshots/06-multi-line-overlays.png) | F8 + F9 ghosts |
| [07-overlays-off](playtest/issue-648/2026-11-06-accept-graphical/screenshots/07-overlays-off.png) | both off, no ghost, marks unchanged |
| [08-fillable-shade](playtest/issue-648/2026-11-06-accept-graphical/screenshots/08-fillable-shade.png) | the C9 shade on the max legal run |
| [09-shade-cleared](playtest/issue-648/2026-11-06-accept-graphical/screenshots/09-shade-cleared.png) | shade gone, marks unchanged |
| [10-settings-after-relaunch](playtest/issue-648/2026-11-06-accept-graphical/screenshots/10-settings-after-relaunch.png) | a fresh process still shows C5/C6 On |
| [11-clean-solve](playtest/issue-648/2026-11-06-accept-graphical/screenshots/11-clean-solve.png) | the clean solve reaches the result |
| [12-gallery-star](playtest/issue-648/2026-11-06-accept-graphical/screenshots/12-gallery-star.png) | the star at the thumb's upper-left |
| [13-void-no-star](playtest/issue-648/2026-11-06-accept-graphical/screenshots/13-void-no-star.png) | the voided tile shows no star |
| [14-re-earn-star](playtest/issue-648/2026-11-06-accept-graphical/screenshots/14-re-earn-star.png) | the re-earned tile shows the star |
| [15-reset-confirm](playtest/issue-648/2026-11-06-accept-graphical/screenshots/15-reset-confirm.png) | `EX.confirm` for the hint-free puzzle |
| [16-reset-cleared](playtest/issue-648/2026-11-06-accept-graphical/screenshots/16-reset-cleared.png) | Confirm clears hint-free; tile Default |
| [desktop-01-settings](playtest/issue-648/2026-11-06-accept-graphical/screenshots/desktop-01-settings.png) | 1280×800: C5–C7 visible, C4 absent |
| [desktop-02-overlays](playtest/issue-648/2026-11-06-accept-graphical/screenshots/desktop-02-overlays.png) | 1280×800: single-line overlays |
| [desktop-03-shade](playtest/issue-648/2026-11-06-accept-graphical/screenshots/desktop-03-shade.png) | 1280×800: the C9 shade |
| [desktop-04-gallery-star](playtest/issue-648/2026-11-06-accept-graphical/screenshots/desktop-04-gallery-star.png) | 1280×800: the hint-free star |

## Logs

- [`logs/capture-first.log`](playtest/issue-648/2026-11-06-accept-graphical/logs/capture-first.log) — 390×844 settings, overlays, shade, void.
- [`logs/capture-relaunch.log`](playtest/issue-648/2026-11-06-accept-graphical/logs/capture-relaunch.log) — fresh-process persistence.
- [`logs/capture-star.log`](playtest/issue-648/2026-11-06-accept-graphical/logs/capture-star.log) — 900×1200 hint-free earn/void/re-earn/reset.
- [`logs/capture-desktop.log`](playtest/issue-648/2026-11-06-accept-graphical/logs/capture-desktop.log) — 1280×800 settings, overlays, shade, star.
- [`logs/state-pack-004.json`](playtest/issue-648/2026-11-06-accept-graphical/logs/state-pack-004.json) — `DBG.2` state dump (star puzzle).
- [`logs/state-pack-005.json`](playtest/issue-648/2026-11-06-accept-graphical/logs/state-pack-005.json) — `DBG.2` state dump (desktop star puzzle).
