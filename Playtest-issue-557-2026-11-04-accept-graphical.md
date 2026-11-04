# Playtest — issue #557 (graphical acceptance)

- **Issue:** #557 Gallery R2 tiles: metadata copy draws flush to the card border (Reset keeps its 8 px padding) (`type:defect`)
- **Run id:** `2026-11-04-accept-graphical`
- **Build / session id:** `main@6453a43` (carries PR [#561](https://github.com/waigore/simplenono/pull/561) squash `a8811a3`, so `game/` equals the #557 deliverable commit), Godot 4.7.2.stable, session `issue-557-accept`
- **Coverage mode:** `full` ([`coverage.md`](https://github.com/waigore/simplenono/blob/main/specs/playtest/coverage.md)) · graphical (390×844 phone frame and 1080×900 desktop frame), Metal Forward+ on macOS arm64, fresh `user://` (isolated `HOME`)
- **In-repo manifest:** [`docs/playtest/evidence/issue-557/2026-11-04-accept-graphical/manifest.md`](https://github.com/waigore/simplenono/blob/main/docs/playtest/evidence/issue-557/2026-11-04-accept-graphical/manifest.md)

## Scope

The gallery tile body padding on `main`, judged through `PTU-play-puzzle` S1/P3
(portrait and landscape) and `PTU-gallery-reset` S1–S3/P1–P2, plus an explicit
measurement of the defect's reported symptom — the metadata copy flush against
the card's border — on every drawn tile at both mockup frames.

## Results

| Story or protocol | Outcome |
|------------------|---------|
| `PTU-play-puzzle` S1 / P3 portrait (390×844) | **pass** — 2 columns, 10 px gap, 20 px gutter, tile body padding 8.00 px |
| `PTU-play-puzzle` S1 / P3 landscape (844×390) | **pass** — 4 columns, every column fits, padding held inside 8–12 px |
| R2 desktop frame (1080×900) | **pass** — tile body padding 12.00 px (the desktop mockup's value) |
| R2 metadata padding (`#557` expected behavior) | **pass** — on every drawn tile at both frames, every metadata label keeps its padding to the card's border |
| R2 Reset alignment (`#557` expected behavior) | **pass** — the Reset row keeps the same padding the copy above it has |
| R2 label containment / picture | **pass** — no label leaves its card; the picture is square and centered |
| `PTU-gallery-reset` S1 / P1 | **pass** — Cancel leaves ever-completed / in-progress / PB / marks unchanged |
| `PTU-gallery-reset` S3 / P2 | **pass** — Confirm clears all four; tile reads Not started, C2 gone |

Capture: **9650 `capture: PASS`, 0 `capture: FAIL`**, final line
`capture: RESULT pass (7 shots, 0 checks failed, graphical)` in
[`logs/capture-graphical.log`](logs/capture-graphical.log).

## Judged states

| Screenshot | Judged state |
|------------|--------------|
| [`screenshots/01-gallery-mobile-portrait.png`](screenshots/01-gallery-mobile-portrait.png) | R2 portrait 390×844 |
| [`screenshots/02-gallery-mobile-landscape.png`](screenshots/02-gallery-mobile-landscape.png) | R2 landscape 844×390 |
| [`screenshots/03-tile-detail-in-progress-done-best.png`](screenshots/03-tile-detail-in-progress-done-best.png) | widest phone copy: `#003`, `Done · In progress` + `Best 1:01`, Reset kept |
| [`screenshots/04-tile-detail-desktop-12px.png`](screenshots/04-tile-detail-desktop-12px.png) | desktop frame 1080×900: 12 px padding on `#003` and every tile |
| [`screenshots/05-reset-confirm.png`](screenshots/05-reset-confirm.png) | `EX.confirm` from C2 |
| [`screenshots/06-gallery-after-cancel.png`](screenshots/06-gallery-after-cancel.png) | after Cancel: Done and best kept |
| [`screenshots/07-gallery-after-confirm.png`](screenshots/07-gallery-after-confirm.png) | after Confirm: Not started |

## Logs

- [`logs/capture-graphical.log`](logs/capture-graphical.log) — the graphical run that produced the screenshots and the judged checks
- [`logs/state-attempt.json`](logs/state-attempt.json) — `SIT.3` state dump of the judged puzzle
