# Playtest evidence — issue #619 (acceptance, row clue numbers drawn at glyph width)

- **Issue:** #619 Puzzle row clue numbers are clipped to 1 px and never drawn
- **Run:** `2026-11-05-accept-graphical`
- **Build:** `main` at `6d1d7bb` (deliverable `ae009f7`, PR #625; no `game/` change after it)
- **Session:** `issue-619-accept`, Godot 4.7.2, 900×1200, Xvfb/llvmpipe, fresh `user://`
- **Coverage mode:** `full` · graphical
- **Verdict:** **pass** — `capture: RESULT pass (8 shots, 0 checks failed)`, 42 `capture: PASS` checks

In-repo manifest: [`docs/playtest/evidence/issue-619/2026-11-05-accept-graphical/manifest.md`](https://github.com/waigore/simplenono/blob/main/docs/playtest/evidence/issue-619/2026-11-05-accept-graphical/manifest.md) · notes: [`notes.md`](https://github.com/waigore/simplenono/blob/main/docs/playtest/evidence/issue-619/2026-11-05-accept-graphical/notes.md)

## Results

| Protocol / item | Outcome |
|-----------------|---------|
| `PTD-clue-dim` S1 / `E-clue` P3 — all-empty rows 0–1 | pass — one empty glyph, `DIM`, no fills |
| `PTD-clue-dim` S2 / P1 — row 8 `1 4`, one fill | pass — `1` dim, `4` highlighted, both drawn on the frame |
| `PTD-clue-dim` S2 / P1 — column 0 `1 1`, one fill | pass — `1` dim, `1` highlighted |
| `PTD-clue-dim` S3 / P2 — row 7 `3` filled then cleared to two | pass — number returns to highlighted; column 5 `3 1` stays dimmed |
| `PTD-clue-dim` P1 / `E-clue` I4 — row 8 island `1` beside an island of five | pass — `CONTRADICTION` outranks dim on both numbers |
| `PTD-clue-dim` P1 — row 7 `3`, two fills | pass — incomplete island stays highlighted, no line error |
| `PTD-clue-dim` S2/S4 / P1/P3 — column 6 `3 2`, three then cross then two | pass — `3` dims alone, then both dim; the cross is not a fill |
| `PTD-clue-dim` S5 / P4 — row 6 `6 2` exactly realized | pass — both numbers dim |
| Reopen leg — C1 leave, gallery tile, reopen | pass — tile reads in progress, cue holds `DIM` / `INK` |

Every state also checked all 20 lines against an independent island walk over the marks.
The drawn-frame check requires each clue label to be laid out wider than 8 px and its
darkest glyph pixel to be the expected `INK` / `DIM` / `CONTRADICTION` colour, so a
correct colour override that never reaches the screen fails.

## Media

| Path | Content |
|------|---------|
| [`screenshots/01-prefix-mixed.png`](screenshots/01-prefix-mixed.png) | row 8 `1 4` and column 0 `1 1` after one fill: mixed dim/highlight |
| [`screenshots/02-break-undim.png`](screenshots/02-break-undim.png) | row 7 `3` un-dimmed after the clear, column 5 still dimmed |
| [`screenshots/03-error-over-dim.png`](screenshots/03-error-over-dim.png) | row 8 in contradiction, error over dim |
| [`screenshots/04-incomplete-island.png`](screenshots/04-incomplete-island.png) | row 7 `3`, two fills, highlighted |
| [`screenshots/05-column-prefix.png`](screenshots/05-column-prefix.png) | column 6 `3` dim, `2` highlighted |
| [`screenshots/06-cross-splits.png`](screenshots/06-cross-splits.png) | column 6 `3 2` both dimmed with a cross between the islands |
| [`screenshots/07-full-line.png`](screenshots/07-full-line.png) | row 6 `6 2` fully realized, both dimmed |
| [`screenshots/08-reopened-cue.png`](screenshots/08-reopened-cue.png) | the `01` cue after C1 leave and the gallery tile reopen |
| [`logs/capture.log`](logs/capture.log) | capture console, `RESULT pass` |
| [`logs/state-pack-000.json`](logs/state-pack-000.json) | `DBG.2` state dump, last leg |
