# Playtest — issue #279 — `2026-11-03-accept`

- **Issue:** [#279](https://github.com/waigore/simplenono/issues/279)
- **Run id:** `2026-11-03-accept`
- **In-repo manifest:** [`docs/playtest/evidence/issue-279/2026-11-03-accept/manifest.md`](https://github.com/waigore/simplenono/blob/main/docs/playtest/evidence/issue-279/2026-11-03-accept/manifest.md)
- **Notes:** [`notes.md`](https://github.com/waigore/simplenono/blob/main/docs/playtest/evidence/issue-279/2026-11-03-accept/notes.md)
- **Reproduce:** [`reproduce.md`](https://github.com/waigore/simplenono/blob/main/docs/playtest/evidence/issue-279/2026-11-03-accept/reproduce.md)

Graphical run of `main@05ef321` (the slice landed at PR #478, merged `58e6637`; nothing in `game/`, the catalog, or the
asset manifest moved between the two). `capture: RESULT pass (9 shots, 0 checks failed)`, 35 `capture: PASS` lines, pack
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

Build / session id: `main@05ef321` / `issue-279-accept`. Coverage mode: `full`.

## Screenshots

| Image | File |
|-------|------|
| ![@01-gallery-fresh.png](playtest/issue-279/2026-11-03-accept/screenshots/01-gallery-fresh.png) | [`01-gallery-fresh.png`](playtest/issue-279/2026-11-03-accept/screenshots/01-gallery-fresh.png) |
| ![@02-puzzle-184-open-ready.png](playtest/issue-279/2026-11-03-accept/screenshots/02-puzzle-184-open-ready.png) | [`02-puzzle-184-open-ready.png`](playtest/issue-279/2026-11-03-accept/screenshots/02-puzzle-184-open-ready.png) |
| ![@03-puzzle-184-one-fill-from-solve.png](playtest/issue-279/2026-11-03-accept/screenshots/03-puzzle-184-one-fill-from-solve.png) | [`03-puzzle-184-one-fill-from-solve.png`](playtest/issue-279/2026-11-03-accept/screenshots/03-puzzle-184-one-fill-from-solve.png) |
| ![@04-result-184-pictures.png](playtest/issue-279/2026-11-03-accept/screenshots/04-result-184-pictures.png) | [`04-result-184-pictures.png`](playtest/issue-279/2026-11-03-accept/screenshots/04-result-184-pictures.png) |
| ![@05-gallery-184-done.png](playtest/issue-279/2026-11-03-accept/screenshots/05-gallery-184-done.png) | [`05-gallery-184-done.png`](playtest/issue-279/2026-11-03-accept/screenshots/05-gallery-184-done.png) |
| ![@06-puzzle-185-marks.png](playtest/issue-279/2026-11-03-accept/screenshots/06-puzzle-185-marks.png) | [`06-puzzle-185-marks.png`](playtest/issue-279/2026-11-03-accept/screenshots/06-puzzle-185-marks.png) |
| ![@07-gallery-185-in-progress.png](playtest/issue-279/2026-11-03-accept/screenshots/07-gallery-185-in-progress.png) | [`07-gallery-185-in-progress.png`](playtest/issue-279/2026-11-03-accept/screenshots/07-gallery-185-in-progress.png) |
| ![@08-puzzle-186-crossed.png](playtest/issue-279/2026-11-03-accept/screenshots/08-puzzle-186-crossed.png) | [`08-puzzle-186-crossed.png`](playtest/issue-279/2026-11-03-accept/screenshots/08-puzzle-186-crossed.png) |
| ![@09-puzzle-187-last-fill.png](playtest/issue-279/2026-11-03-accept/screenshots/09-puzzle-187-last-fill.png) | [`09-puzzle-187-last-fill.png`](playtest/issue-279/2026-11-03-accept/screenshots/09-puzzle-187-last-fill.png) |

## Logs

| File |
|------|
| [`acceptance-checks.log`](playtest/issue-279/2026-11-03-accept/logs/acceptance-checks.log) |
| [`capture.log`](playtest/issue-279/2026-11-03-accept/logs/capture.log) |
| [`derive-judge.log`](playtest/issue-279/2026-11-03-accept/logs/derive-judge.log) |
| [`expectations.log`](playtest/issue-279/2026-11-03-accept/logs/expectations.log) |
| [`import.log`](playtest/issue-279/2026-11-03-accept/logs/import.log) |
| [`state-pack-187.json`](playtest/issue-279/2026-11-03-accept/logs/state-pack-187.json) |
