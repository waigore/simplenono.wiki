# Playtest — issue 540 — 2026-11-05 accept-graphical (layout)

- **Issue:** [#540 Mobile gallery tiles: cramped spacing, overlapping labels, uncentered thumbnails](https://github.com/waigore/simplenono/issues/540) (`type:defect`, `priority:high`)
- **Run id:** `2026-11-05-accept-graphical`
- **Runner:** `issue-workflow-accept-agent` (parallel id 1), unattended
- **Build / session id:** `main@9a32abc`, Godot 4.7.2.stable, Metal Forward+ (macOS, Apple M5) — three sessions: `portrait` (360×640), `landscape` (640×360), `issue-540-accept` (390×844 mockup frame for the reset journey)
- **Coverage mode:** `full` — graphical runs of [`PTU-gallery-layout`](specs/playtest/ux/gallery-layout.md) S1–S3 (per point, per viewport), `PTU-play-puzzle` S1 / P3, `PTU-gallery-reset` S1–S3 / P1–P2
- **Results:** see in-repo [`manifest.md`](https://github.com/waigore/simplenono/blob/main/docs/playtest/evidence/issue-540/2026-11-05-accept-graphical/manifest.md) — all judged points **pass**

## Screenshots

| Media | Judged state |
|-------|--------------|
| ![portrait-first](playtest/issue-540/2026-11-05-accept-graphical/screenshots/01-portrait-first.png) | R2 first viewport at 360×640 — 2 columns, 18.5 px gutter, 10 px gap, margin visible |
| ![portrait-scrolled](playtest/issue-540/2026-11-05-accept-graphical/screenshots/02-portrait-scrolled.png) | final scrolled state after 229 drags — last row #196–#199 inside the window |
| ![landscape-first](playtest/issue-540/2026-11-05-accept-graphical/screenshots/01-landscape-first.png) | R2 first viewport at 640×360 — 3 columns × 179 px (the wide rule's fit, #574's fix) |
| ![landscape-scrolled](playtest/issue-540/2026-11-05-accept-graphical/screenshots/02-landscape-scrolled.png) | final scrolled state after 161 drags at 640×360 |
| ![gallery-portrait-390](playtest/issue-540/2026-11-05-accept-graphical/screenshots/01-gallery-mobile-portrait.png) | mobile mockup frame 390×844 with the seeded record |
| ![gallery-landscape-390](playtest/issue-540/2026-11-05-accept-graphical/screenshots/02-gallery-mobile-landscape.png) | 844×390 — every column fits the frame |
| ![tile-detail](playtest/issue-540/2026-11-05-accept-graphical/screenshots/03-tile-detail-in-progress-done-best.png) | the longest-copy tile: `10×10 · #003`, `Done · In progress`, `Best 1:01` |
| ![reset-confirm](playtest/issue-540/2026-11-05-accept-graphical/screenshots/04-reset-confirm.png) | C2 → `EX.confirm` drawn over the gallery |
| ![after-cancel](playtest/issue-540/2026-11-05-accept-graphical/screenshots/05-gallery-after-cancel.png) | after Cancel: tile unchanged, record byte-identical |
| ![after-confirm](playtest/issue-540/2026-11-05-accept-graphical/screenshots/06-gallery-after-confirm.png) | after Confirm: tile `Not started`, C2 gone, `Completed` back to `1 / 200` |

## Logs

| Media | Content |
|-------|---------|
| [capture-portrait.log](playtest/issue-540/2026-11-05-accept-graphical/logs/capture-portrait.log) | `PTU-gallery-layout` at 360×640: geometry info lines + 289 PASS checks + `capture: RESULT pass` |
| [capture-landscape.log](playtest/issue-540/2026-11-05-accept-graphical/logs/capture-landscape.log) | `PTU-gallery-layout` at 640×360: geometry info lines + 206 PASS checks + `capture: RESULT pass` |
| [capture-reset.log](playtest/issue-540/2026-11-05-accept-graphical/logs/capture-reset.log) | `PTU-play-puzzle` S1/P3 + `PTU-gallery-reset` S1–S3/P1–P2: 6640 PASS checks, `capture: RESULT pass (6 shots, 0 checks failed, graphical)` |
| [state-portrait.json](playtest/issue-540/2026-11-05-accept-graphical/logs/state-portrait.json) | S5 state dump, portrait run |
| [state-landscape.json](playtest/issue-540/2026-11-05-accept-graphical/logs/state-landscape.json) | S5 state dump, landscape run |
| [state-reset.json](playtest/issue-540/2026-11-05-accept-graphical/logs/state-reset.json) | S5 state dump, reset run |
