# Playtest — issue #277 — `2026-11-03-accept`

- **Issue:** [#277](https://github.com/waigore/simplenono/issues/277)
- **Run id:** `2026-11-03-accept`
- **In-repo manifest:** [`docs/playtest/evidence/issue-277/2026-11-03-accept/manifest.md`](https://github.com/waigore/simplenono/blob/main/docs/playtest/evidence/issue-277/2026-11-03-accept/manifest.md)
- **Notes:** [`notes.md`](https://github.com/waigore/simplenono/blob/main/docs/playtest/evidence/issue-277/2026-11-03-accept/notes.md)
- **Reproduce:** [`reproduce.md`](https://github.com/waigore/simplenono/blob/main/docs/playtest/evidence/issue-277/2026-11-03-accept/reproduce.md)

Graphical run of `main@58e6637` (the slice landed at PR #469, merged `0eb2d1d`; this slice's picture files, catalog
entries, and pack rows are byte-identical between the two). `capture: RESULT pass (9 shots, 0 checks failed)`, 30
`capture: PASS` lines, pack 200 accepted / 0 rejected.

## Results

| Protocol | Level | Result |
|----------|-------|--------|
| `PTU-play-puzzle` | UX | pass |
| `PTU-mark-input` | UX | pass |
| `PTD-ready-and-marks` | Design | pass |
| `PTD-crosses-and-fills` | Design | pass |
| `PTD-solve-and-pb` | Design | pass |
| `PTU-gallery-reset`, `PTD-pack-finished`, `PTU-leave-resume`, `PTU-settings` | — | N/A — not reached by a picture slice |

Build / session id: `main@58e6637` / `issue-277-accept`. Coverage mode: `full`.

## Screenshots

| Image | File |
|-------|------|
| ![@01-gallery-fresh.png](playtest/issue-277/2026-11-03-accept/screenshots/01-gallery-fresh.png) | [`01-gallery-fresh.png`](playtest/issue-277/2026-11-03-accept/screenshots/01-gallery-fresh.png) |
| ![@02-puzzle-178-open-ready.png](playtest/issue-277/2026-11-03-accept/screenshots/02-puzzle-178-open-ready.png) | [`02-puzzle-178-open-ready.png`](playtest/issue-277/2026-11-03-accept/screenshots/02-puzzle-178-open-ready.png) |
| ![@03-puzzle-178-one-fill-from-solve.png](playtest/issue-277/2026-11-03-accept/screenshots/03-puzzle-178-one-fill-from-solve.png) | [`03-puzzle-178-one-fill-from-solve.png`](playtest/issue-277/2026-11-03-accept/screenshots/03-puzzle-178-one-fill-from-solve.png) |
| ![@04-result-178-pictures.png](playtest/issue-277/2026-11-03-accept/screenshots/04-result-178-pictures.png) | [`04-result-178-pictures.png`](playtest/issue-277/2026-11-03-accept/screenshots/04-result-178-pictures.png) |
| ![@05-gallery-178-done.png](playtest/issue-277/2026-11-03-accept/screenshots/05-gallery-178-done.png) | [`05-gallery-178-done.png`](playtest/issue-277/2026-11-03-accept/screenshots/05-gallery-178-done.png) |
| ![@06-puzzle-179-marks.png](playtest/issue-277/2026-11-03-accept/screenshots/06-puzzle-179-marks.png) | [`06-puzzle-179-marks.png`](playtest/issue-277/2026-11-03-accept/screenshots/06-puzzle-179-marks.png) |
| ![@07-gallery-179-in-progress.png](playtest/issue-277/2026-11-03-accept/screenshots/07-gallery-179-in-progress.png) | [`07-gallery-179-in-progress.png`](playtest/issue-277/2026-11-03-accept/screenshots/07-gallery-179-in-progress.png) |
| ![@08-puzzle-179-crossed.png](playtest/issue-277/2026-11-03-accept/screenshots/08-puzzle-179-crossed.png) | [`08-puzzle-179-crossed.png`](playtest/issue-277/2026-11-03-accept/screenshots/08-puzzle-179-crossed.png) |
| ![@09-puzzle-179-last-fill.png](playtest/issue-277/2026-11-03-accept/screenshots/09-puzzle-179-last-fill.png) | [`09-puzzle-179-last-fill.png`](playtest/issue-277/2026-11-03-accept/screenshots/09-puzzle-179-last-fill.png) |

## Logs

| File |
|------|
| [`acceptance-checks.log`](playtest/issue-277/2026-11-03-accept/logs/acceptance-checks.log) |
| [`capture.log`](playtest/issue-277/2026-11-03-accept/logs/capture.log) |
| [`derive-judge.log`](playtest/issue-277/2026-11-03-accept/logs/derive-judge.log) |
| [`expectations.log`](playtest/issue-277/2026-11-03-accept/logs/expectations.log) |
| [`import.log`](playtest/issue-277/2026-11-03-accept/logs/import.log) |
| [`state-pack-179.json`](playtest/issue-277/2026-11-03-accept/logs/state-pack-179.json) |
