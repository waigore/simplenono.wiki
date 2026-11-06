# Playtest evidence — issue #653 — 2026-11-06-accept-graphical

- **Issue:** #653 Line-level fillable hint: max legal run shade on fill-tap
- **Build / session id:** `main@cb529d6` · session `issue-653-accept`
- **Coverage mode:** `full` · graphical, 360×640 and 1280×800 Xvfb on Linux x86_64, Godot 4.7.2, fresh `user://`
- **In-repo run folder:** `docs/playtest/evidence/issue-653/2026-11-06-accept-graphical/manifest.md`

## Results

| Story or protocol | Outcome | Note |
|-------------------|---------|------|
| `PTU-play-hints` S4 / P1 — shade on a fill tap | **pass** | pack-004 row 6 clue `[7]`, tap column 3 shades `r6c4`–`r6c7`; the tap writes its own fill and the shade writes none |
| `PTU-play-hints` S4 / R1 — trimmed shared cells | **pass** | row 3 clue `[2,2,3]`, tap column 1 shades only column 1 |
| `PTU-play-hints` S4 / X1 — no legal run | **pass** | row 1 empty clue, tap column 5 shades nothing |
| `PTU-play-hints` S5 / P1 — toggle off | **pass** | the shade clears at once; marks unchanged; a tap with the hint off derives none |
| `PTU-play-hints` S4 / R3 — another tool | **pass** | Cross clears the shade; a Cross tap derives none and still marks |
| `PTU-play-hints` S4 / R3 — fresh attempt | **pass** | leave and reopen carries no shade |
| `PTU-play-hints` S4 / `PER.R8` / `PAL.K7` | **pass** | C9 `#C2CDD4` at 0.55 over Paper `(217,224,228)` and over Ink `(119,131,139)`; the mark stays readable; the shade is lighter than C8 and distinct |
| `MC.puzzle-desktop` — desktop shade | **pass** | 1280×800, row 5 clue `[4]`, tap column 0 shades `r5c1`–`r5c4`; same C9 / 0.55 look |
| Issue AC — shade writes no marks | **pass** | only the tapped cell changes; every other shade cell keeps its mark |
| Issue AC — no shade with the hint off or Fill not active | **pass** | toggle off and Cross both derive none |

Capture: `capture: RESULT pass (6 shots, 0 checks failed)`, exit 0 —
[`logs/capture.log`](playtest/issue-653/2026-11-06-accept-graphical/logs/capture.log).

## Judged states (graphical run of this build)

| Screenshot | What it shows |
|------------|---------------|
| [01-mobile-shade-on-fill-tap](playtest/issue-653/2026-11-06-accept-graphical/screenshots/01-mobile-shade-on-fill-tap.png) | 360×640: the tapped cell cleared, the other shade cells filled under the C9 shade |
| [02-mobile-no-legal-run](playtest/issue-653/2026-11-06-accept-graphical/screenshots/02-mobile-no-legal-run.png) | an empty clue line: no shade |
| [03-mobile-toggle-off-clears](playtest/issue-653/2026-11-06-accept-graphical/screenshots/03-mobile-toggle-off-clears.png) | toggle off: no shade, marks unchanged |
| [04-mobile-cross-tool-no-shade](playtest/issue-653/2026-11-06-accept-graphical/screenshots/04-mobile-cross-tool-no-shade.png) | Cross active: no shade, the cross mark written |
| [05-mobile-hint-and-shade-distinct](playtest/issue-653/2026-11-06-accept-graphical/screenshots/05-mobile-hint-and-shade-distinct.png) | the C8 hint overlay and the lighter C9 shade on the same board |
| [06-desktop-shade-on-fill-tap](playtest/issue-653/2026-11-06-accept-graphical/screenshots/06-desktop-shade-on-fill-tap.png) | 1280×800: the same shade on the desktop frame |

## Logs

- [`logs/capture.log`](playtest/issue-653/2026-11-06-accept-graphical/logs/capture.log) — the run's console (PASS/FAIL, shade pixel readings).
- [`logs/state-pack-004.json`](playtest/issue-653/2026-11-06-accept-graphical/logs/state-pack-004.json) — `DBG.2` state dump.
