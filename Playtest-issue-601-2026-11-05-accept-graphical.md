# Playtest evidence — issue #601 — 2026-11-05-accept-graphical

- **Issue:** #601 Puzzle Leave button: label invisible until clicked
- **Build / session id:** `main@ed91db1` (PR #607 squash) · session `issue-601-accept`
- **Coverage mode:** `full` · graphical, 900×1200 Vulkan Forward+ on llvmpipe under Xvfb, fresh `user://`
- **In-repo run folder:** `docs/playtest/evidence/issue-601/2026-11-05-accept-graphical/manifest.md`

## Results

| Story or protocol | Outcome | Note |
|-------------------|---------|------|
| `PTU-leave-resume` S1 / P1 | **pass** | open `pack-004`; C1 Leave focused and Ink on Paper before any press |
| `PTD-ready-and-marks` P1 / P3 | **pass** | blocked beat mark; fill / clear / cross; C6 pause froze elapsed and blocked marks; Back resumed |
| `PTU-mark-input` P1–P3 | **pass** | a real tap fills, a second tap clears, complement crosses |
| `PTU-leave-resume` S2 / P1–P2 | **pass** | C1 pressed → gallery tile In progress → reopen restores the mark, elapsed resumes |
| `UI-puzzle` C1 / C6 / C3–C5 labels | **pass** | every label Ink (or Paper on the Ink selection) with no interaction |

Capture: `capture: RESULT pass (8 shots, 0 checks failed)`, exit 0 — [`logs/capture.log`](logs/capture.log).

**Control (pre-fix tree, `6ec4077`).** The same focused-idle reading draws C1's label at
`(0.949, 0.949, 0.949)` on Paper `(0.9569, 0.9686, 0.9725)` — the engine's
`font_focus_color` default, i.e. the invisible "Leave" the defect reports —
[`screenshots/control-01-prefix-leave-focused.png`](screenshots/control-01-prefix-leave-focused.png),
[`logs/control-prefix-capture.log`](logs/control-prefix-capture.log).

## Judged states (graphical run of this build)

| Screenshot | What it shows |
|------------|---------------|
| [01-puzzle-leave-get-set-ready](screenshots/01-puzzle-leave-get-set-ready.png) | C1 focused in get-set-ready, never touched: "Leave" in Ink on Paper |
| [02-puzzle-leave-ready](screenshots/02-puzzle-leave-ready.png) | C1 focused once ready, never touched: Ink on Paper |
| [03-puzzle-settings-label-focused](screenshots/03-puzzle-settings-label-focused.png) | C6 focused: "Settings" in Ink |
| [04-puzzle-tool-labels-focused](screenshots/04-puzzle-tool-labels-focused.png) | C3–C5 labels with Cross selected |
| [05-puzzle-marks-ready](screenshots/05-puzzle-marks-ready.png) | board after fill, clear, complement |
| [06-settings-paused](screenshots/06-settings-paused.png) | `UI-settings` while paused |
| [07-gallery-in-progress](screenshots/07-gallery-in-progress.png) | tile reading In progress after C1 |
| [08-puzzle-reopened-ready](screenshots/08-puzzle-reopened-ready.png) | reopened board: mark restored, elapsed resumed |

## Logs

- [`logs/capture.log`](logs/capture.log) — the run's console (PASS/FAIL, label pixel readings).
- [`logs/state-pack-004.json`](logs/state-pack-004.json) — `DBG.2` state dump at the end of the run.
