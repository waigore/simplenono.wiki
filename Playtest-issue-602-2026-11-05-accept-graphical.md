# Playtest evidence — issue #602 (acceptance, `PTD-clue-dim`)

- **Issue:** #602 Per-run clue dimming from full-board match
- **Run:** `2026-11-05-accept-graphical`
- **Build:** `main` at `e097308` (deliverable `93b6238`, PR #612; #615 afterwards touches only `game/test/`)
- **Session:** `issue-602-accept`, Godot 4.7.2, 900×1200, Xvfb/llvmpipe, fresh `user://`
- **Coverage mode:** `full` · graphical
- **Verdict:** **fail** — `capture: RESULT fail (11 failures)`; the per-number rule and colours are right, but every row clue number is clipped to 1 px and never drawn (defect [#619](https://github.com/waigore/simplenono/issues/619))

In-repo manifest: [`docs/playtest/evidence/issue-602/2026-11-05-accept-graphical/manifest.md`](https://github.com/waigore/simplenono/blob/main/docs/playtest/evidence/issue-602/2026-11-05-accept-graphical/manifest.md) · notes: [`notes.md`](https://github.com/waigore/simplenono/blob/main/docs/playtest/evidence/issue-602/2026-11-05-accept-graphical/notes.md)

## Results

| Protocol / item | Outcome |
|-----------------|---------|
| `PTD-clue-dim` S1 / `E-clue` P3 — all-empty rows | pass (empty glyph dim) |
| `PTD-clue-dim` S2 / P1 — row 8 `1 4`, one fill | **fail on the drawn frame**: row clue bar blank (labels 1 px wide, clipped) |
| `PTD-clue-dim` S2 / P1 — column 0 `1 1`, one fill | pass (dim / highlighted) |
| `PTD-clue-dim` S3 / P2 — row 7 `3` un-dim, column 5 still dim | rule pass; row bar blank |
| `PTD-clue-dim` P1 / `E-clue` I4 — row 8 error over dim | pass (contradiction) |
| `PTD-clue-dim` P1 — row 7 `3`, two fills | rule pass; row bar blank |
| `PTD-clue-dim` S2/S4 / P1/P3 — column 6 `3 2` with a cross | pass (both dim, cross not a fill) |
| `PTD-clue-dim` S5 / P4 — row 6 `6 2` realized | rule pass; row bar blank |
| Reopen via C1 → gallery tile | cue pass; row bar blank |

## Media

| Path | Content |
|------|---------|
| [`screenshots/01-prefix-mixed.png`](screenshots/01-prefix-mixed.png) | row 8 `1 4` + column 0 `1 1` after one fill |
| [`screenshots/02-break-undim.png`](screenshots/02-break-undim.png) | row 7 `3` un-dimmed; column 5 stays dim |
| [`screenshots/03-error-over-dim.png`](screenshots/03-error-over-dim.png) | row 8 contradiction over dim |
| [`screenshots/04-incomplete-island.png`](screenshots/04-incomplete-island.png) | row 7 `3`, two fills |
| [`screenshots/05-column-prefix.png`](screenshots/05-column-prefix.png) | column 6 `3` dim, `2` highlighted |
| [`screenshots/06-cross-splits.png`](screenshots/06-cross-splits.png) | column 6 `3 2`, cross between islands |
| [`screenshots/07-full-line.png`](screenshots/07-full-line.png) | row 6 `6 2` fully realized |
| [`screenshots/08-reopened-cue.png`](screenshots/08-reopened-cue.png) | the cue after C1 leave and the gallery tile reopen |
| [`logs/capture.log`](logs/capture.log) | full capture console (`RESULT fail (11 failures)`) |
| [`logs/state-pack-000.json`](logs/state-pack-000.json) | `DBG.2` state dump (last leg) |
