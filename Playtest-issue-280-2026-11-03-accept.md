# Playtest — issue #280 — `2026-11-03-accept`

- **Issue:** [#280](https://github.com/waigore/simplenono/issues/280)
- **Run id:** `2026-11-03-accept`
- **In-repo manifest:** [`docs/playtest/evidence/issue-280/2026-11-03-accept/manifest.md`](https://github.com/waigore/simplenono/blob/main/docs/playtest/evidence/issue-280/2026-11-03-accept/manifest.md)
- **Notes:** [`notes.md`](https://github.com/waigore/simplenono/blob/main/docs/playtest/evidence/issue-280/2026-11-03-accept/notes.md)
- **Reproduce:** [`reproduce.md`](https://github.com/waigore/simplenono/blob/main/docs/playtest/evidence/issue-280/2026-11-03-accept/reproduce.md)

Graphical run of `main@6147776` (the slice landed at PR #481, merged `a3c50b7`; nothing in `game/`, the catalog, or the
asset manifest moved between the two). `capture: RESULT pass (9 shots, 0 checks failed)`, 35 `capture: PASS` lines, pack
200 accepted / 0 rejected, 1250 `TEL event` lines keyed to this session and build.

## Results

| Protocol | Level | Result |
|----------|-------|--------|
| `PTU-play-puzzle` | UX | pass |
| `PTU-mark-input` | UX | pass |
| `PTD-ready-and-marks` | Design | pass |
| `PTD-crosses-and-fills` | Design | pass |
| `PTD-solve-and-pb` | Design | pass |
| `PTU-gallery-reset`, `PTD-pack-finished`, `PTU-leave-resume`, `PTU-settings` | — | N/A — not reached by a picture slice |

Build / session id: `main@6147776` / `issue-280-accept`. Coverage mode: `full`.

## Screenshots

| Image | File |
|-------|------|
| ![01-gallery-fresh.png](playtest/issue-280/2026-11-03-accept/screenshots/01-gallery-fresh.png) | [`01-gallery-fresh.png`](playtest/issue-280/2026-11-03-accept/screenshots/01-gallery-fresh.png) |
| ![02-puzzle-188-open-ready.png](playtest/issue-280/2026-11-03-accept/screenshots/02-puzzle-188-open-ready.png) | [`02-puzzle-188-open-ready.png`](playtest/issue-280/2026-11-03-accept/screenshots/02-puzzle-188-open-ready.png) |
| ![03-puzzle-188-one-fill-from-solve.png](playtest/issue-280/2026-11-03-accept/screenshots/03-puzzle-188-one-fill-from-solve.png) | [`03-puzzle-188-one-fill-from-solve.png`](playtest/issue-280/2026-11-03-accept/screenshots/03-puzzle-188-one-fill-from-solve.png) |
| ![04-result-188-pictures.png](playtest/issue-280/2026-11-03-accept/screenshots/04-result-188-pictures.png) | [`04-result-188-pictures.png`](playtest/issue-280/2026-11-03-accept/screenshots/04-result-188-pictures.png) |
| ![05-gallery-188-done.png](playtest/issue-280/2026-11-03-accept/screenshots/05-gallery-188-done.png) | [`05-gallery-188-done.png`](playtest/issue-280/2026-11-03-accept/screenshots/05-gallery-188-done.png) |
| ![06-puzzle-189-marks.png](playtest/issue-280/2026-11-03-accept/screenshots/06-puzzle-189-marks.png) | [`06-puzzle-189-marks.png`](playtest/issue-280/2026-11-03-accept/screenshots/06-puzzle-189-marks.png) |
| ![07-gallery-189-in-progress.png](playtest/issue-280/2026-11-03-accept/screenshots/07-gallery-189-in-progress.png) | [`07-gallery-189-in-progress.png`](playtest/issue-280/2026-11-03-accept/screenshots/07-gallery-189-in-progress.png) |
| ![08-puzzle-191-crossed.png](playtest/issue-280/2026-11-03-accept/screenshots/08-puzzle-191-crossed.png) | [`08-puzzle-191-crossed.png`](playtest/issue-280/2026-11-03-accept/screenshots/08-puzzle-191-crossed.png) |
| ![09-puzzle-190-last-fill.png](playtest/issue-280/2026-11-03-accept/screenshots/09-puzzle-190-last-fill.png) | [`09-puzzle-190-last-fill.png`](playtest/issue-280/2026-11-03-accept/screenshots/09-puzzle-190-last-fill.png) |

## Logs

| File |
|------|
| [`capture.log`](playtest/issue-280/2026-11-03-accept/logs/capture.log) |
| [`import.log`](playtest/issue-280/2026-11-03-accept/logs/import.log) |
| [`expectations.log`](playtest/issue-280/2026-11-03-accept/logs/expectations.log) |
| [`derive-judge.log`](playtest/issue-280/2026-11-03-accept/logs/derive-judge.log) |
| [`acceptance-checks.log`](playtest/issue-280/2026-11-03-accept/logs/acceptance-checks.log) |
| [`state-pack-190.json`](playtest/issue-280/2026-11-03-accept/logs/state-pack-190.json) |

## Shared picture bar on #294

All four puzzles pass every item. Filled counts 188→154, 189→119, 190→111, 191→138 (band 100–180); one line-logic solution each; derive byte-identical; subject classes match the index rule (188/189/191 multi-subject and/or holed, 190 single-subject). Details in the [manifest](https://github.com/waigore/simplenono/blob/main/docs/playtest/evidence/issue-280/2026-11-03-accept/manifest.md).
