# Playtest — issue #282 (pack-196–pack-199, 20×20)

- **Issue:** #282 Puzzle pictures pack-196–pack-199 (20×20) (`type:task`)
- **Build / session id:** `main@1b5dbc9` / `issue-282-accept` (Godot 4.7.2 stable)
- **Coverage mode:** `full` ([coverage.md](https://github.com/waigore/simplenono/blob/main/specs/playtest/coverage.md))
- **Run:** 2026-11-03, graphical (`godot --path game`, not `--headless`), `--debug-seams`, in a worktree at `1b5dbc9`
- **Detailed record:** [docs/playtest/evidence/issue-282/2026-11-03-accept/manifest.md](https://github.com/waigore/simplenono/blob/main/docs/playtest/evidence/issue-282/2026-11-03-accept/manifest.md)
- **Deterministic quality record:** [issue-282/2026-11-03-verify/manifest.md](https://github.com/waigore/simplenono/blob/main/docs/quality/evidence/issue-282/2026-11-03-verify/manifest.md)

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
| [01-gallery-fresh.png](playtest/issue-282/2026-11-03-accept/screenshots/01-gallery-fresh.png) | `PTU-play-puzzle` S1 | Gallery, 200 puzzles load, none completed |
| [02-puzzle-196-open-ready.png](playtest/issue-282/2026-11-03-accept/screenshots/02-puzzle-196-open-ready.png) | `PTU-play-puzzle` P1, `PTD-ready-and-marks` | pack-196 opened via `DBG.3`, Ready beat, clues drawn (empty-clue lines as dashes) |
| [03-puzzle-196-one-fill-from-solve.png](playtest/issue-282/2026-11-03-accept/screenshots/03-puzzle-196-one-fill-from-solve.png) | `PTD-crosses-and-fills` P2, `PTD-solve-and-pb` P1 | pack-196 board one fill from solve |
| [04-result-196-pictures.png](playtest/issue-282/2026-11-03-accept/screenshots/04-result-196-pictures.png) | `PTU-play-puzzle` P1–P2 | pack-196 solved → result screen; both picture ids resolve |
| [05-gallery-196-done.png](playtest/issue-282/2026-11-03-accept/screenshots/05-gallery-196-done.png) | `PTU-play-puzzle` P2 | Back → gallery, #196 Done with its own picture tile |
| [06-puzzle-197-marks.png](playtest/issue-282/2026-11-03-accept/screenshots/06-puzzle-197-marks.png) | `PTU-mark-input` P1–P5, `PTD-ready-and-marks` P2/P3 | pack-197: 246 auto-crossed cells on 6 empty-clue rows / 9 empty-clue columns, marks, wrong fill still playable |
| [07-gallery-197-in-progress.png](playtest/issue-282/2026-11-03-accept/screenshots/07-gallery-197-in-progress.png) | `PTU-mark-input` | pack-197 In progress after unsolved marks; #196 still Done |
| [08-puzzle-198-crossed.png](playtest/issue-282/2026-11-03-accept/screenshots/08-puzzle-198-crossed.png) | `PTD-crosses-and-fills` P1 | pack-198 with all 227 non-solution cells crossed (shot after crossing, before the fills) |

| [09-puzzle-199-last-fill.png](playtest/issue-282/2026-11-03-accept/screenshots/09-puzzle-199-last-fill.png) | `PTD-solve-and-pb` P1 | pack-199 solved on its last fill → result screen (148 fills, 30 enclosed background cells) |

## Logs

| File | Content |
|------|---------|
| [capture.log](playtest/issue-282/2026-11-03-accept/logs/capture.log) | The graphical run, every check and shot, `TEL.1`–`TEL.5` session lines (`session=issue-282-accept build=main@1b5dbc9`) |
| [expectations.log](playtest/issue-282/2026-11-03-accept/logs/expectations.log) | Independent derivation of all four rows (`tools/expectations_282.py`, own fill rule + own solver) |
| [derive-judge.log](playtest/issue-282/2026-11-03-accept/logs/derive-judge.log) | Repo `puzzle_derive.py` derive (byte-identical) and judge (`verdict: pass`) |
| [acceptance-checks.log](playtest/issue-282/2026-11-03-accept/logs/acceptance-checks.log) | `generate_pack --check`, `asset_manifest --check`, `asset_catalog`, `spec_lint`, `pytest` |
| [state-pack-199.json](playtest/issue-282/2026-11-03-accept/logs/state-pack-199.json) | `DBG.1` state dump of the final judged board |
| [expect.json](playtest/issue-282/2026-11-03-accept/logs/expect.json) | The checkerboard the probe judged against |
