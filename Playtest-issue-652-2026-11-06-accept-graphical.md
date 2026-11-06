# Playtest evidence — issue #652 — 2026-11-06-accept-graphical

- **Issue:** #652 Single- and multi-line fill hint overlays + pack precompute
- **Build / session id:** `main@cb529d6` · session `issue-652-accept`
- **Coverage mode:** `full` · graphical, 360×640 and 1280×800 Xvfb on Linux x86_64, Godot 4.7.2, fresh `user://`
- **In-repo run folder:** `docs/playtest/evidence/issue-652/2026-11-06-accept-graphical/manifest.md`

## Results

| Story or protocol | Outcome | Note |
|-------------------|---------|------|
| `PTU-play-hints` S1 / S2 — single-line on | **pass** | F8 ghosts only: cross at r1c1, fill at r3c8; an F9-only cell stays hidden; no mark written |
| `PTU-play-hints` S3 — multi-line on | **pass** | F8 ghosts stay; F9 adds a cross at r3c1 and a fill at r7c10 |
| `PTU-play-hints` S3 / `US1.9` — both off | **pass** | 0 ghosts remain; marks unchanged |
| `PTU-play-hints` S4 / `US1.10` — fillable shade | **pass** | a fill tap on r5c3 shades r5c3–r5c8 (the max legal run); only the tap's own mark changed |
| `PTU-play-hints` S5 / `US1.11` — shade clears | **pass** | toggle off: 0 shaded cells; marks unchanged |
| `PER.R8` / `PAL.K7` — colours distinct | **pass** | C8 `#8FA2AF` ghost at 0.85 over Paper `(158,175,186)`; C9 `#C2CDD4` shade at 0.55 over Paper `(217,224,228)`; the two read distinct |
| `MC.puzzle` / `MC.puzzle-desktop` | **pass** | the same overlay and shade states on the approved 360×640 and 1280×800 frames |

Capture: `capture: RESULT pass (5 shots, 0 checks failed)` on each frame, exit 0 —
[`logs/capture-mobile.log`](playtest/issue-652/2026-11-06-accept-graphical/logs/capture-mobile.log),
[`logs/capture-desktop.log`](playtest/issue-652/2026-11-06-accept-graphical/logs/capture-desktop.log).

## Judged states (graphical run of this build)

| Screenshot | What it shows |
|------------|---------------|
| [mobile-01-single-line-overlays](playtest/issue-652/2026-11-06-accept-graphical/screenshots/mobile-01-single-line-overlays.png) | 360×640: single-line on, F8 ghost crosses and fills, no marks |
| [mobile-02-multi-line-overlays](playtest/issue-652/2026-11-06-accept-graphical/screenshots/mobile-02-multi-line-overlays.png) | 360×640: multi-line on, F8 + F9 ghosts |
| [mobile-03-overlays-off](playtest/issue-652/2026-11-06-accept-graphical/screenshots/mobile-03-overlays-off.png) | 360×640: both off, no ghost, marks unchanged |
| [mobile-04-fillable-shade](playtest/issue-652/2026-11-06-accept-graphical/screenshots/mobile-04-fillable-shade.png) | 360×640: the C9 shade on the max legal run after a fill tap |
| [mobile-05-shade-cleared](playtest/issue-652/2026-11-06-accept-graphical/screenshots/mobile-05-shade-cleared.png) | 360×640: toggle off, shade gone, marks unchanged |
| [desktop-01-single-line-overlays](playtest/issue-652/2026-11-06-accept-graphical/screenshots/desktop-01-single-line-overlays.png) | 1280×800: single-line overlays |
| [desktop-02-multi-line-overlays](playtest/issue-652/2026-11-06-accept-graphical/screenshots/desktop-02-multi-line-overlays.png) | 1280×800: multi-line overlays |
| [desktop-03-overlays-off](playtest/issue-652/2026-11-06-accept-graphical/screenshots/desktop-03-overlays-off.png) | 1280×800: overlays off |
| [desktop-04-fillable-shade](playtest/issue-652/2026-11-06-accept-graphical/screenshots/desktop-04-fillable-shade.png) | 1280×800: the C9 shade |
| [desktop-05-shade-cleared](playtest/issue-652/2026-11-06-accept-graphical/screenshots/desktop-05-shade-cleared.png) | 1280×800: shade cleared |

## Logs

- [`logs/capture-mobile.log`](playtest/issue-652/2026-11-06-accept-graphical/logs/capture-mobile.log) — 360×640 console (PASS/FAIL, pixel readings).
- [`logs/capture-desktop.log`](playtest/issue-652/2026-11-06-accept-graphical/logs/capture-desktop.log) — 1280×800 console.
- [`logs/state-pack-000-mobile.json`](playtest/issue-652/2026-11-06-accept-graphical/logs/state-pack-000-mobile.json) — `DBG.2` state dump (mobile).
- [`logs/state-pack-000-desktop.json`](playtest/issue-652/2026-11-06-accept-graphical/logs/state-pack-000-desktop.json) — `DBG.2` state dump (desktop).
