# Playtest — issue #275 — `2026-11-03-accept-graphical`

- **Issue:** [#275](https://github.com/waigore/simplenono/issues/275)
- **Run id:** `2026-11-03-accept-graphical`
- **In-repo manifest:** [`docs/playtest/evidence/issue-275/2026-11-03-accept-graphical/manifest.md`](https://github.com/waigore/simplenono/blob/main/docs/playtest/evidence/issue-275/2026-11-03-accept-graphical/manifest.md)
- **Notes:** [`notes.md`](https://github.com/waigore/simplenono/blob/main/docs/playtest/evidence/issue-275/2026-11-03-accept-graphical/notes.md)
- **Reproduce:** [`reproduce.md`](https://github.com/waigore/simplenono/blob/main/docs/playtest/evidence/issue-275/2026-11-03-accept-graphical/reproduce.md)

Graphical run of `main@ef1c0b7` (the slice landed at PR #453, merged as `d688934`; this slice's files, catalog entries,
and pack rows are byte-identical). `capture: RESULT pass (9 shots, 0 checks failed)`, 35 `capture: PASS` lines, pack
200 accepted / 0 rejected.

## Results

| Protocol | Level | Result |
|----------|-------|--------|
| `PTU-play-puzzle` | UX | pass |
| `PTU-mark-input` | UX | pass |
| `PTD-ready-and-marks` | Design | pass |
| `PTD-crosses-and-fills` | Design | pass |
| `PTD-solve-and-pb` | Design | pass |
| `PTU-gallery-reset`, `PTD-pack-finished`, `PTU-leave-resume`, `PTU-settings` | — | N/A — not reached by a picture slice |

Build / session id: `main@ef1c0b7` / `issue-275-accept`. Coverage mode: `full`.

## Screenshots

| Image | File |
|-------|------|
| ![@01-gallery-fresh.png](playtest/issue-275/2026-11-03-accept-graphical/screenshots/01-gallery-fresh.png) | [`01-gallery-fresh.png`](playtest/issue-275/2026-11-03-accept-graphical/screenshots/01-gallery-fresh.png) |
| ![@02-puzzle-170-open-ready.png](playtest/issue-275/2026-11-03-accept-graphical/screenshots/02-puzzle-170-open-ready.png) | [`02-puzzle-170-open-ready.png`](playtest/issue-275/2026-11-03-accept-graphical/screenshots/02-puzzle-170-open-ready.png) |
| ![@03-puzzle-170-one-fill-from-solve.png](playtest/issue-275/2026-11-03-accept-graphical/screenshots/03-puzzle-170-one-fill-from-solve.png) | [`03-puzzle-170-one-fill-from-solve.png`](playtest/issue-275/2026-11-03-accept-graphical/screenshots/03-puzzle-170-one-fill-from-solve.png) |
| ![@04-result-170-pictures.png](playtest/issue-275/2026-11-03-accept-graphical/screenshots/04-result-170-pictures.png) | [`04-result-170-pictures.png`](playtest/issue-275/2026-11-03-accept-graphical/screenshots/04-result-170-pictures.png) |
| ![@05-gallery-170-done.png](playtest/issue-275/2026-11-03-accept-graphical/screenshots/05-gallery-170-done.png) | [`05-gallery-170-done.png`](playtest/issue-275/2026-11-03-accept-graphical/screenshots/05-gallery-170-done.png) |
| ![@06-puzzle-171-marks.png](playtest/issue-275/2026-11-03-accept-graphical/screenshots/06-puzzle-171-marks.png) | [`06-puzzle-171-marks.png`](playtest/issue-275/2026-11-03-accept-graphical/screenshots/06-puzzle-171-marks.png) |
| ![@07-gallery-171-in-progress.png](playtest/issue-275/2026-11-03-accept-graphical/screenshots/07-gallery-171-in-progress.png) | [`07-gallery-171-in-progress.png`](playtest/issue-275/2026-11-03-accept-graphical/screenshots/07-gallery-171-in-progress.png) |
| ![@08-puzzle-172-crossed.png](playtest/issue-275/2026-11-03-accept-graphical/screenshots/08-puzzle-172-crossed.png) | [`08-puzzle-172-crossed.png`](playtest/issue-275/2026-11-03-accept-graphical/screenshots/08-puzzle-172-crossed.png) |
| ![@09-puzzle-173-last-fill.png](playtest/issue-275/2026-11-03-accept-graphical/screenshots/09-puzzle-173-last-fill.png) | [`09-puzzle-173-last-fill.png`](playtest/issue-275/2026-11-03-accept-graphical/screenshots/09-puzzle-173-last-fill.png) |

## Logs

| File |
|------|
| [`acceptance-checks.log`](playtest/issue-275/2026-11-03-accept-graphical/logs/acceptance-checks.log) |
| [`capture.log`](playtest/issue-275/2026-11-03-accept-graphical/logs/capture.log) |
| [`derive-judge.log`](playtest/issue-275/2026-11-03-accept-graphical/logs/derive-judge.log) |
| [`expectations.log`](playtest/issue-275/2026-11-03-accept-graphical/logs/expectations.log) |
| [`parity.log`](playtest/issue-275/2026-11-03-accept-graphical/logs/parity.log) |
| [`state-pack-173.json`](playtest/issue-275/2026-11-03-accept-graphical/logs/state-pack-173.json) |
