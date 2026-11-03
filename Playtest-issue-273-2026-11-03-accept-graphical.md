# Playtest — issue #273 — `2026-11-03-accept-graphical`

- **Issue:** [#273](https://github.com/waigore/simplenono/issues/273)
- **Run id:** `2026-11-03-accept-graphical`
- **In-repo manifest:** [`docs/playtest/evidence/issue-273/2026-11-03-accept-graphical/manifest.md`](https://github.com/waigore/simplenono/blob/main/docs/playtest/evidence/issue-273/2026-11-03-accept-graphical/manifest.md)
- **Notes:** [`notes.md`](https://github.com/waigore/simplenono/blob/main/docs/playtest/evidence/issue-273/2026-11-03-accept-graphical/notes.md)
- **Reproduce:** [`reproduce.md`](https://github.com/waigore/simplenono/blob/main/docs/playtest/evidence/issue-273/2026-11-03-accept-graphical/reproduce.md)

Graphical run of `main@e945c88` (the slice landed at PR #445 squash `df95619`; this slice's eight picture files,
eight `.import` sidecars, eight catalog entries and four pack rows are unchanged between the two trees).
`capture: RESULT pass (9 shots, 0 checks failed)`, 35 `capture: PASS` lines, pack 200 accepted / 0 rejected.

## Results

| Protocol | Level | Result |
|----------|-------|--------|
| `PTU-play-puzzle` | UX | pass |
| `PTU-mark-input` | UX | pass |
| `PTD-ready-and-marks` | Design | pass |
| `PTD-crosses-and-fills` | Design | pass |
| `PTD-solve-and-pb` | Design | pass |
| `PTU-gallery-reset`, `PTD-pack-finished`, `PTU-leave-resume`, `PTU-settings` | — | N/A — not reached by a picture slice |

Build / session id: `main@e945c88` / `issue-273-accept`. Coverage mode: `full`.

## Screenshots

| Image | File |
|-------|------|
| ![01-gallery-fresh.png](playtest/issue-273/2026-11-03-accept-graphical/screenshots/01-gallery-fresh.png) | [`01-gallery-fresh.png`](playtest/issue-273/2026-11-03-accept-graphical/screenshots/01-gallery-fresh.png) |
| ![02-puzzle-162-open-ready.png](playtest/issue-273/2026-11-03-accept-graphical/screenshots/02-puzzle-162-open-ready.png) | [`02-puzzle-162-open-ready.png`](playtest/issue-273/2026-11-03-accept-graphical/screenshots/02-puzzle-162-open-ready.png) |
| ![03-puzzle-162-one-fill-from-solve.png](playtest/issue-273/2026-11-03-accept-graphical/screenshots/03-puzzle-162-one-fill-from-solve.png) | [`03-puzzle-162-one-fill-from-solve.png`](playtest/issue-273/2026-11-03-accept-graphical/screenshots/03-puzzle-162-one-fill-from-solve.png) |
| ![04-result-162-pictures.png](playtest/issue-273/2026-11-03-accept-graphical/screenshots/04-result-162-pictures.png) | [`04-result-162-pictures.png`](playtest/issue-273/2026-11-03-accept-graphical/screenshots/04-result-162-pictures.png) |
| ![05-gallery-162-done.png](playtest/issue-273/2026-11-03-accept-graphical/screenshots/05-gallery-162-done.png) | [`05-gallery-162-done.png`](playtest/issue-273/2026-11-03-accept-graphical/screenshots/05-gallery-162-done.png) |
| ![06-puzzle-163-marks.png](playtest/issue-273/2026-11-03-accept-graphical/screenshots/06-puzzle-163-marks.png) | [`06-puzzle-163-marks.png`](playtest/issue-273/2026-11-03-accept-graphical/screenshots/06-puzzle-163-marks.png) |
| ![07-gallery-163-in-progress.png](playtest/issue-273/2026-11-03-accept-graphical/screenshots/07-gallery-163-in-progress.png) | [`07-gallery-163-in-progress.png`](playtest/issue-273/2026-11-03-accept-graphical/screenshots/07-gallery-163-in-progress.png) |
| ![08-puzzle-164-crossed.png](playtest/issue-273/2026-11-03-accept-graphical/screenshots/08-puzzle-164-crossed.png) | [`08-puzzle-164-crossed.png`](playtest/issue-273/2026-11-03-accept-graphical/screenshots/08-puzzle-164-crossed.png) |
| ![09-puzzle-165-last-fill.png](playtest/issue-273/2026-11-03-accept-graphical/screenshots/09-puzzle-165-last-fill.png) | [`09-puzzle-165-last-fill.png`](playtest/issue-273/2026-11-03-accept-graphical/screenshots/09-puzzle-165-last-fill.png) |

## Logs

| File |
|------|
| [`acceptance-checks.log`](playtest/issue-273/2026-11-03-accept-graphical/logs/acceptance-checks.log) |
| [`capture.log`](playtest/issue-273/2026-11-03-accept-graphical/logs/capture.log) |
| [`derive-judge.log`](playtest/issue-273/2026-11-03-accept-graphical/logs/derive-judge.log) |
| [`expectations.log`](playtest/issue-273/2026-11-03-accept-graphical/logs/expectations.log) |
| [`import.log`](playtest/issue-273/2026-11-03-accept-graphical/logs/import.log) |
| [`state-pack-165.json`](playtest/issue-273/2026-11-03-accept-graphical/logs/state-pack-165.json) |
