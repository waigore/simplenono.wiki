# Playtest — issue #540 (graphical acceptance)

- **Issue:** #540 Mobile gallery tiles: cramped spacing, overlapping labels, uncentered thumbnails (`type:defect`)
- **Run id:** `2026-11-04-accept-graphical`
- **Build / session id:** `main@7e5d825` (carries PR [#547](https://github.com/waigore/simplenono/pull/547) `3762da9`, #549 `0f626cd`, #551 `26df61e`), Godot 4.7.2.stable, session `issue-540-accept`
- **Coverage mode:** `full` ([`coverage.md`](https://github.com/waigore/simplenono/blob/main/specs/playtest/coverage.md)) · graphical (390×844 phone frame), Metal Forward+ on macOS arm64, fresh `user://` (isolated `HOME`)
- **In-repo manifest:** [`docs/playtest/evidence/issue-540/2026-11-04-accept-graphical/manifest.md`](https://github.com/waigore/simplenono/blob/main/docs/playtest/evidence/issue-540/2026-11-04-accept-graphical/manifest.md)

## Scope

The R2 gallery tile layout on `main`, judged through `PTU-play-puzzle` S1/P3 (portrait and
landscape) and `PTU-gallery-reset` S1–S3/P1–P2, plus an explicit measurement of the defect's
three reported symptoms on every drawn tile.

## Results

| Story or protocol | Outcome |
|------------------|---------|
| `PTU-play-puzzle` S1 / P3 portrait | **pass** — 2 columns, 10 px gap, 20 px gutter, tiles inside the frame |
| `PTU-play-puzzle` S1 / P3 landscape | **pass** — 4 columns on 844×390 |
| R2 label containment | **pass** — no label leaves its card |
| R2 picture | **pass** — square and centered on every drawn tile |
| `PTU-gallery-reset` S1 / P1 | **pass** — Cancel leaves ever-completed / in-progress / PB / marks unchanged |
| `PTU-gallery-reset` S3 / P2 | **pass** — Confirm clears all four; tile reads Not started, C2 gone |
| Defect: tile metadata padding | **fail** — status/copy labels draw 0 px from the card border (mockups: 8 px); Reset keeps 8 px |

Capture: **5435 `capture: PASS`, 1206 `capture: FAIL`**, final line `capture: RESULT fail` in
[`logs/capture-headless.log`](logs/capture-headless.log) and
[`logs/capture-graphical.log`](logs/capture-graphical.log).

## Judged states

| Screenshot | Judged state |
|------------|--------------|
| [`screenshots/01-gallery-mobile-portrait.png`](screenshots/01-gallery-mobile-portrait.png) | R2 portrait 390×844 |
| [`screenshots/02-gallery-mobile-landscape.png`](screenshots/02-gallery-mobile-landscape.png) | R2 landscape 844×390 |
| [`screenshots/03-tile-detail-in-progress-done-best.png`](screenshots/03-tile-detail-in-progress-done-best.png) | widest copy: `Done · In progress` + `Best 9:01` |
| [`screenshots/04-reset-confirm.png`](screenshots/04-reset-confirm.png) | `EX.confirm` from C2 |
| [`screenshots/05-gallery-after-cancel.png`](screenshots/05-gallery-after-cancel.png) | after Cancel: Done and best kept |
| [`screenshots/06-gallery-after-confirm.png`](screenshots/06-gallery-after-confirm.png) | after Confirm: Not started |

## Logs

- [`logs/capture-headless.log`](logs/capture-headless.log) — headless judgement pass
- [`logs/capture-graphical.log`](logs/capture-graphical.log) — graphical pass that produced the screenshots
- [`logs/state.json`](logs/state.json) — `SIT.3` state dump of the judged puzzle
