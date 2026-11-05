# Playtest evidence — issue #644 — 2026-11-05-accept-graphical

- **Issue:** #644 Puzzle chrome: elapsed timer not visibly shown (Ink on Paper)
- **Build / session id:** `main@d356b1fc` (PR #655 squash) · session `issue-644-accept`
- **Coverage mode:** `full` · graphical, 900×1200 Metal 4.0 on Apple M5, fresh `user://`
- **In-repo run folder:** `docs/playtest/evidence/issue-644/2026-11-05-accept-graphical/manifest.md`

## Results

| Story or protocol | Outcome | Note |
|-------------------|---------|------|
| Issue AC / R1 get-set-ready | **pass** | timer `0:00`, theme Ink, glyphs Ink on Paper |
| Issue AC / R1 ready ticking | **pass** | timer `0:01`, attempt elapsed 1, Ink on Paper |
| `PTD-ready-and-marks` P1 / P3 | **pass** | blocked beat mark; fill / clear / cross; C6 pause froze elapsed at 2; Back resumed |
| `PTU-mark-input` P1–P3 | **pass** | a real tap fills, a second tap clears, complement crosses |
| `PTU-leave-resume` S2 / P1–P2 | **pass** | C1 → tile In progress → reopen restores the mark, elapsed resumes, timer Ink |

Capture: `capture: RESULT pass (7 shots, 0 checks failed)`, exit 0 — [`logs/capture.log`](playtest/issue-644/2026-11-05-accept-graphical/logs/capture.log).

**Control (pre-fix tree, `ba100182`).** Theme `font_color=(1, 1, 1, 1)`; darkest label
pixel is Paper `(0.9569, 0.9686, 0.9725)` with lightest white — no Ink glyphs, the
invisible timer the defect reports —
[`screenshots/control-01-prefix-elapsed.png`](playtest/issue-644/2026-11-05-accept-graphical/screenshots/control-01-prefix-elapsed.png),
[`logs/control-prefix-capture.log`](playtest/issue-644/2026-11-05-accept-graphical/logs/control-prefix-capture.log).

## Judged states (graphical run of this build)

| Screenshot | What it shows |
|------------|---------------|
| [01-puzzle-elapsed-get-set-ready](playtest/issue-644/2026-11-05-accept-graphical/screenshots/01-puzzle-elapsed-get-set-ready.png) | R1 timer `0:00` Ink on Paper in get-set-ready |
| [02-puzzle-elapsed-ready](playtest/issue-644/2026-11-05-accept-graphical/screenshots/02-puzzle-elapsed-ready.png) | R1 timer `0:01` ticking, Ink on Paper |
| [03-puzzle-marks-ready](playtest/issue-644/2026-11-05-accept-graphical/screenshots/03-puzzle-marks-ready.png) | board after fill, clear, complement |
| [04-settings-paused](playtest/issue-644/2026-11-05-accept-graphical/screenshots/04-settings-paused.png) | `UI-settings` while elapsed frozen |
| [05-puzzle-elapsed-after-resume](playtest/issue-644/2026-11-05-accept-graphical/screenshots/05-puzzle-elapsed-after-resume.png) | R1 timer still Ink after resume |
| [06-gallery-in-progress](playtest/issue-644/2026-11-05-accept-graphical/screenshots/06-gallery-in-progress.png) | tile reading In progress after C1 |
| [07-puzzle-reopened-elapsed](playtest/issue-644/2026-11-05-accept-graphical/screenshots/07-puzzle-reopened-elapsed.png) | reopened board: mark restored, timer Ink |

## Logs

- [`logs/capture.log`](playtest/issue-644/2026-11-05-accept-graphical/logs/capture.log) — the run's console (PASS/FAIL, label pixel readings).
- [`logs/state-pack-004.json`](playtest/issue-644/2026-11-05-accept-graphical/logs/state-pack-004.json) — `DBG.2` state dump at the end of the run.
