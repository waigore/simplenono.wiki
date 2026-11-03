# Playtest — issue #281 (pack-192–pack-195, 20×20)

- **Issue:** #281 Puzzle pictures pack-192–pack-195 (20×20) (`type:task`)
- **Build / session id:** `main@3f8e524` / `issue-281-accept` (Godot 4.7.2 stable)
- **Coverage mode:** `full` ([coverage.md](https://github.com/waigore/simplenono/blob/main/specs/playtest/coverage.md))
- **Run:** 2026-11-03, graphical (`godot --path game`, not `--headless`), `--debug-seams`, in a worktree at `3f8e524`
- **Detailed record:** [docs/playtest/evidence/issue-281/2026-11-03-accept/manifest.md](https://github.com/waigore/simplenono/blob/main/docs/playtest/evidence/issue-281/2026-11-03-accept/manifest.md)
- **Deterministic quality record:** [issue-281/2026-11-03-verify/manifest.md](https://github.com/waigore/simplenono/blob/main/docs/quality/evidence/issue-281/2026-11-03-verify/manifest.md)

## Results

| Protocol | Level | Result |
|----------|-------|--------|
| `PTU-play-puzzle` | UX | pass |
| `PTU-mark-input` | UX | pass |
| `PTD-ready-and-marks` | Design | pass |
| `PTD-crosses-and-fills` | Design | pass |
| `PTD-solve-and-pb` | Design | pass |
| `PTD-pack-finished`, `PTU-leave-resume`, `PTU-settings`, `PTU-gallery-reset` | — | N/A — not reached by a picture slice |

Final line: `capture: RESULT pass (9 shots, 0 checks failed)`, 47 `capture: PASS` lines, 200 puzzles accepted and 0 rejected.

## Screenshots

All images come from this graphical run of this build.

| File | Protocol / pass item | What it shows |
|------|----------------------|---------------|
| [01-gallery-fresh.png](playtest/issue-281/2026-11-03-accept/screenshots/01-gallery-fresh.png) | `PTU-play-puzzle` S1 | Gallery, 200 puzzles load, none completed |
| [02-puzzle-192-open-ready.png](playtest/issue-281/2026-11-03-accept/screenshots/02-puzzle-192-open-ready.png) | `PTU-play-puzzle` P1, `PTD-ready-and-marks` | pack-192 opened via `DBG.3`, Ready beat, clues drawn (empty-clue lines as dashes) |
| [03-puzzle-192-one-fill-from-solve.png](playtest/issue-281/2026-11-03-accept/screenshots/03-puzzle-192-one-fill-from-solve.png) | `PTD-crosses-and-fills` P2, `PTD-solve-and-pb` P1 | pack-192 board one fill from solve |
| [04-result-192-pictures.png](playtest/issue-281/2026-11-03-accept/screenshots/04-result-192-pictures.png) | `PTU-play-puzzle` P1–P2 | pack-192 solved → result screen; both picture ids resolve |
| [05-gallery-192-done.png](playtest/issue-281/2026-11-03-accept/screenshots/05-gallery-192-done.png) | `PTU-play-puzzle` P2 | Back → gallery, #192 Done with its own picture tile; 193–195 hidden until ever-completed (`GS.gallery-thumbnail`) |
| [06-puzzle-193-marks.png](playtest/issue-281/2026-11-03-accept/screenshots/06-puzzle-193-marks.png) | `PTU-mark-input` P1–P5, `PTD-ready-and-marks` P2/P3 | pack-193: 192 auto-crossed cells on 7 empty-clue rows / 4 empty-clue columns, marks, wrong fill still playable |
| [07-gallery-193-in-progress.png](playtest/issue-281/2026-11-03-accept/screenshots/07-gallery-193-in-progress.png) | `PTU-mark-input` | pack-193 In progress after unsolved marks; #192 still Done |
| [08-puzzle-194-crossed.png](playtest/issue-281/2026-11-03-accept/screenshots/08-puzzle-194-crossed.png) | `PTD-crosses-and-fills` P1 | pack-194 with all 261 non-solution cells crossed (shot after crossing, before the fills) |
| [09-puzzle-195-last-fill.png](playtest/issue-281/2026-11-03-accept/screenshots/09-puzzle-195-last-fill.png) | `PTD-solve-and-pb` P1 | pack-195 solved on its last fill → result screen (118 fills, a clean C-ring) |

## Logs

| File | Contents |
|------|----------|
| [capture.log](playtest/issue-281/2026-11-03-accept/logs/capture.log) | The graphical capture run: 47 `capture: PASS` lines and the final result |
| [derive-judge.log](playtest/issue-281/2026-11-03-accept/logs/derive-judge.log) | `puzzle_derive.py` re-derives each pixel byte-identically from its square, then judges it |
| [expectations.log](playtest/issue-281/2026-11-03-accept/logs/expectations.log) | Independent expectations from the committed pixels, without `puzzle_derive.py` |
| [expect.json](playtest/issue-281/2026-11-03-accept/logs/expect.json) | The checkerboard of record the probe asserts against |
| [state-pack-195.json](playtest/issue-281/2026-11-03-accept/logs/state-pack-195.json) | `DBG.1` state dump at the end of the run |
| [acceptance-checks.log](playtest/issue-281/2026-11-03-accept/logs/acceptance-checks.log) | `generate_pack.py --check`, `asset_manifest.py --check`, `asset_catalog.py`, `spec_lint.py` |

## Note on where the slice landed

The pictures, catalog entries, and rebuilt pack rows arrived on `main` in **PR #493** (`3f8e524`), not in PR #491,
which merged as an empty squash (`+0 −0`, tree identical to its parent). This acceptance was judged on `3f8e524`,
where the deliverables are present. Record-keeping only; no game or interface defect.
