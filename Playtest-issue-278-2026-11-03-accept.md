# Playtest — issue #278 — `2026-11-03-accept`

- **Issue:** [#278](https://github.com/waigore/simplenono/issues/278)
- **Run id:** `2026-11-03-accept`
- **In-repo manifest:** [`docs/playtest/evidence/issue-278/2026-11-03-accept/manifest.md`](https://github.com/waigore/simplenono/blob/main/docs/playtest/evidence/issue-278/2026-11-03-accept/manifest.md)
- **Notes:** [`notes.md`](https://github.com/waigore/simplenono/blob/main/docs/playtest/evidence/issue-278/2026-11-03-accept/notes.md)
- **Reproduce:** [`reproduce.md`](https://github.com/waigore/simplenono/blob/main/docs/playtest/evidence/issue-278/2026-11-03-accept/reproduce.md)

Graphical run of `main@893e60f`. The slice landed at PR #474 (merged `e0d8ff2`); its eight picture files, four
`pack.json` rows, and eight catalog entries are byte-identical between the two commits, so this is the delivered slice.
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

Build / session id: `main@893e60f` / `issue-278-accept`. Coverage mode: `full`.

## Screenshots

| Image | File |
|-------|------|
| ![01-gallery-fresh](playtest/issue-278/2026-11-03-accept/screenshots/01-gallery-fresh.png) | [`01-gallery-fresh.png`](playtest/issue-278/2026-11-03-accept/screenshots/01-gallery-fresh.png) |
| ![02-puzzle-180-open-ready](playtest/issue-278/2026-11-03-accept/screenshots/02-puzzle-180-open-ready.png) | [`02-puzzle-180-open-ready.png`](playtest/issue-278/2026-11-03-accept/screenshots/02-puzzle-180-open-ready.png) |
| ![03-puzzle-180-one-fill-from-solve](playtest/issue-278/2026-11-03-accept/screenshots/03-puzzle-180-one-fill-from-solve.png) | [`03-puzzle-180-one-fill-from-solve.png`](playtest/issue-278/2026-11-03-accept/screenshots/03-puzzle-180-one-fill-from-solve.png) |
| ![04-result-180-pictures](playtest/issue-278/2026-11-03-accept/screenshots/04-result-180-pictures.png) | [`04-result-180-pictures.png`](playtest/issue-278/2026-11-03-accept/screenshots/04-result-180-pictures.png) |
| ![05-gallery-180-done](playtest/issue-278/2026-11-03-accept/screenshots/05-gallery-180-done.png) | [`05-gallery-180-done.png`](playtest/issue-278/2026-11-03-accept/screenshots/05-gallery-180-done.png) |
| ![06-puzzle-181-marks](playtest/issue-278/2026-11-03-accept/screenshots/06-puzzle-181-marks.png) | [`06-puzzle-181-marks.png`](playtest/issue-278/2026-11-03-accept/screenshots/06-puzzle-181-marks.png) |
| ![07-gallery-181-in-progress](playtest/issue-278/2026-11-03-accept/screenshots/07-gallery-181-in-progress.png) | [`07-gallery-181-in-progress.png`](playtest/issue-278/2026-11-03-accept/screenshots/07-gallery-181-in-progress.png) |
| ![08-puzzle-182-crossed](playtest/issue-278/2026-11-03-accept/screenshots/08-puzzle-182-crossed.png) | [`08-puzzle-182-crossed.png`](playtest/issue-278/2026-11-03-accept/screenshots/08-puzzle-182-crossed.png) |
| ![09-puzzle-183-last-fill](playtest/issue-278/2026-11-03-accept/screenshots/09-puzzle-183-last-fill.png) | [`09-puzzle-183-last-fill.png`](playtest/issue-278/2026-11-03-accept/screenshots/09-puzzle-183-last-fill.png) |

## Logs

| File |
|------|
| [`acceptance-checks.log`](playtest/issue-278/2026-11-03-accept/logs/acceptance-checks.log) |
| [`capture.log`](playtest/issue-278/2026-11-03-accept/logs/capture.log) |
| [`derive-judge.log`](playtest/issue-278/2026-11-03-accept/logs/derive-judge.log) |
| [`expectations.log`](playtest/issue-278/2026-11-03-accept/logs/expectations.log) |
| [`import.log`](playtest/issue-278/2026-11-03-accept/logs/import.log) |
| [`state-pack-183.json`](playtest/issue-278/2026-11-03-accept/logs/state-pack-183.json) |
