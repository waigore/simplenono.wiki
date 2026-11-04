# Playtest — issue #573 acceptance (PTU-gallery-layout at both test viewports)

- **Issue:** #573 Gallery tile: the strip below the metadata swallows taps and drags (dead input band on every card) (`type:defect`, `status:pending-acceptance`)
- **Run id:** `2026-11-05-accept-graphical`
- **Runner:** `issue-workflow-accept-agent` (parallel id 1), unattended, 2026-11-05
- **Build / build id:** `main@9a32abc` (origin/main; the deliverable is PR #579 — merge `38937ec`; `git diff ee1d2fd 9a32abc -- game/` is empty, so `game/` is identical to the shipped-tree deterministic record [`issue-574/2026-11-05-verify`](https://github.com/waigore/simplenono/blob/defect/574-gallery-fits-landscape-frame/docs/quality/evidence/issue-574/2026-11-05-verify/manifest.md)), sessions `issue-573-accept` ×2 (portrait / landscape), Godot 4.7.2.stable, Metal Forward+ ("Apple M5 (Apple9)"), macOS arm64, fresh `user://` per run (isolated `HOME`)
- **Coverage mode:** `full` · graphical — [`PTU-gallery-layout`](https://github.com/waigore/simplenono/blob/main/specs/playtest/ux/gallery-layout.md) S1–S3 / P1–P6 through the real shell, shipped pack, shipped `DBG` seams, and real pointer/touch input at the two test viewports in [`specs/view/view.md`](https://github.com/waigore/simplenono/blob/main/specs/view/view.md)
- **Expected reference:** [`MC.gallery-mobile`](https://github.com/waigore/simplenono/blob/main/specs/ux/mockups/screens/gallery-mobile.html), `approved` in [`specs/ux/mockups/catalog.md`](https://github.com/waigore/simplenono/blob/main/specs/ux/mockups/catalog.md) (2026-11-02, unchanged)
- **In-repo manifest:** [`docs/playtest/evidence/issue-573/2026-11-05-accept-graphical/manifest.md`](https://github.com/waigore/simplenono/blob/main/docs/playtest/evidence/issue-573/2026-11-05-accept-graphical/manifest.md)

## Scope

Acceptance of the tile-band restore (#573 → PR #579): the reset-strip holder now lives inside C1 with `MOUSE_FILTER_IGNORE` holders, the strip draws only when Reset is allowed, and a fresh card has no strip at all — the approved mockup's shape. The judged protocol is the one the mockup gate routes through: `PTU-gallery-layout`, judged **per point per viewport**, with #573's own P6 stage (fresh-tile strip routing plus the seeded replay tile's Reset-row etiquette). The progress document was seeded for `pack-003` (ever-completed + in-progress + PB 1:01 + marks + elapsed 42 s) so the Reset row is drawn on one tile in both sessions.

## Judged states

| Screenshot | Judged state |
|------------|--------------|
| [`screenshots/01-portrait-first.png`](screenshots/01-portrait-first.png) | R2 first viewport, 360×640: 2 columns of 153 px cards, page margin 18.5 px visible, 10 px gap; `pack-003` seeded (`Done · In progress`, `Best 1:01`) |
| [`screenshots/02-portrait-scrolled.png`](screenshots/02-portrait-scrolled.png) | 360×640 scrolled to the last row (offset 24151): pack-199 fully in frame, page margin still visible |
| [`screenshots/01-landscape-first.png`](screenshots/01-landscape-first.png) | R2 first viewport, 640×360: 3 columns of ~179 px cards beside the 32 px margins (#574's fit), chrome R1/R3 inside the frame |
| [`screenshots/02-landscape-scrolled.png`](screenshots/02-landscape-scrolled.png) | 640×360 scrolled to the last row (offset 17193): pack-199 fully in frame |

## Results (per point, per viewport)

| Point | 360×640 portrait | 640×360 landscape |
|-------|------------------|-------------------|
| P1 frame fit + page margin | **pass** | **pass** |
| P2 columns and gaps follow the mockup's share | **pass** — 2 columns, gap 10.0, margin 18.5, tile padding 8 | **pass** — 3 columns (~179 px floors), gap 16.41, margin 32.0, tile padding 12 |
| P3 labels inside their cards, untruncated | **pass** — 0 of the settled scroll's labels outside or clipped | **pass** |
| P4 thumbnails square, full-width, centred | **pass** — aspect 1.000, thumb x/width = card x/width | **pass** |
| P5 a C1 drag scrolls R2; no drag opens; the reached below-fold tile opens through C1 | **pass** — 229 card drags to the last row, 0 drag-opens, pack-199 opens on tap | **pass** — 163 card drags to the last row, 0 drag-opens, pack-199 opens on tap |
| P6 strip tap reaches C1; strip drag scrolls R2; a fresh card draws no strip; the row's empty side is C1, only the button raises C2 | **pass** — see below | **pass** — see below |

### P6 detail (the #573 deliverable)

- **Fresh tiles:** `pack-001` (portrait) / `pack-002` (landscape) — `reset_visible() == false`; the C1 open button spans the card top-to-bottom (`button.end.y == card.end.y`): **no blank reserved strip**; a tap 4 px above the card's bottom raised that tile's C1 (`capture: PASS ... reaches this tile's C1`, `TEL event=open`); a drag from the same band scrolled R2 and opened nothing.
- **Replay tile `pack-003`:** `reset_visible() == true`; the Reset row sits inside C1's floor (`reset.end.y 537.0 <= button.end.y 545.0` at portrait; same shape at landscape); the row's empty side (x 205.0, left of the 286.0 button) **dragged as an R2 scroll** and **tapped as C1** (puzzle opened, no confirm dialog); the **Reset button raised EX.confirm (C2)**, and Cancel dismissed it leaving the seeded record unchanged.

Capture: **517 checks `capture: PASS` (293 portrait + 224 landscape), 0 `capture: FAIL`**, both runs exit 0 —
[`logs/capture-portrait.log`](logs/capture-portrait.log), [`logs/capture-landscape.log`](logs/capture-landscape.log),
and the S5 state dump [`logs/state-landscape.json`](logs/state-landscape.json) on this page (nulls in R2: no attempt is open from a scroll, which P5 asserts; media stays off `git` per
[`docs/playtest/wiki-evidence.md`](https://github.com/waigore/simplenono/blob/main/docs/playtest/wiki-evidence.md)).

## Acceptance framing

This is an **acceptance** run for #573 (`status:pending-acceptance` → `status:accepted` gate): the criteria tested are the defect's own — a band tap opens the puzzle, a band drag scrolls R2, no blank strip on a fresh card, and the Reset row's etiquette per the approved mockup. The deterministic rubric record is **cited, not re-run**, per [`docs/quality/evidence/README.md`](https://github.com/waigore/simplenono/blob/main/docs/quality/evidence/README.md); details in the in-repo manifest.
