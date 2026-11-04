# Playtest — issue #574 acceptance (landscape frame fit, PTU-gallery-layout at both test viewports)

- **Issue:** #574 Gallery at 640×360: the wide-frame layout exceeds the window — cards and chrome clip off both edges (`type:defect`, `status:pending-acceptance`)
- **Run id:** `2026-11-05-accept-graphical`
- **Runner:** `issue-workflow-accept-agent` (parallel id 1), unattended, 2026-11-05
- **Build / build id:** the deliverable tree `main@9a32abc` — the #580 merge (`game/` at the #580 head `ee1d2fd` is identical to it; main's later commits — #585 docs, #555 harness/test files, #587 spec — add no game runtime code), sessions `issue-574-accept` ×2 (portrait / landscape), Godot 4.7.2.stable, Metal Forward+ ("Apple M5 (Apple9)"), macOS arm64, fresh `user://` per run (isolated `HOME`)
- **Coverage mode:** `full` · graphical — [`PTU-gallery-layout`](https://github.com/waigore/simplenono/blob/main/specs/playtest/ux/gallery-layout.md) S1–S3 / P1–P6 through the real shell, shipped pack, shipped `DBG` seams, and real pointer/touch input at the two test viewports in [`specs/view/view.md`](https://github.com/waigore/simplenono/blob/main/specs/view/view.md)
- **Expected reference:** [`MC.gallery-mobile`](https://github.com/waigore/simplenono/blob/main/specs/ux/mockups/screens/gallery-mobile.html), `approved` in [`specs/ux/mockups/catalog.md`](https://github.com/waigore/simplenono/blob/main/specs/ux/mockups/catalog.md) (2026-11-02, unchanged)
- **In-repo manifest:** [`docs/playtest/evidence/issue-574/2026-11-05-accept-graphical/manifest.md`](https://github.com/waigore/simplenono/blob/main/docs/playtest/evidence/issue-574/2026-11-05-accept-graphical/manifest.md)

## Scope

Acceptance of the landscape frame fit (#574 → PR #580): past the height-scaled wide
breakpoint `_columns_for_width` steps the column count down while
`columns × TILE_WIDTH + (columns − 1) × gap + 2 × margin` exceeds the frame width — the
same hold-between-the-mockups logic the frame-relative margin, gap, and padding already
follow (#540, #557). At 640×360 the wide rule lays three columns of ~179 px beside the
32 px margins instead of the desktop mockup's four 150 px floors whose ~712 px minimum
overflowed the 640 px frame (the #545 baseline: R2 at x = −8 / 656 px wide, first column
clipped, margin never in frame, header drawn as `cal pack`/`allery`). The judged protocol
is the one the mockup gate routes through: `PTU-gallery-layout`, judged **per point per
viewport**, with the shared P6 stage (fresh-tile strip routing plus the seeded replay
tile's Reset-row etiquette, `pack-003` seeded ever-completed / in-progress / PB 1:01 /
elapsed 42 s).

## Judged states

| Screenshot | Judged state |
|------------|--------------|
| [`screenshots/01-landscape-first.png`](screenshots/01-landscape-first.png) | R2 first viewport, 640×360 — **the shipped defect's viewport**: 3 columns of ~179 px cards beside the 32 px margins (`_columns_for_width`'s fit); header R1 fully drawn (`story: landscape` / `Local pack` / `Gallery` — no more `cal pack`/`allery` clipping), `Settings` fully inside the window |
| [`screenshots/02-landscape-scrolled.png`](screenshots/02-landscape-scrolled.png) | 640×360 scrolled to the last row (offset 17193): pack-199 fully in frame and opened through C1 |
| [`screenshots/01-portrait-first.png`](screenshots/01-portrait-first.png) | R2 first viewport, 360×640: 2 columns of 153 px cards, page margin 18.5 px visible, 10 px gap; `pack-003` seeded (`Done · In progress`, `Best 1:01`) |
| [`screenshots/02-portrait-scrolled.png`](screenshots/02-portrait-scrolled.png) | 360×640 scrolled to the last row (offset 24151): pack-199 fully in frame, page margin still visible |

## Results (per point, per viewport)

| Point | 360×640 portrait | 640×360 landscape |
|-------|------------------|-------------------|
| P1 frame fit + page margin (`F1`) | **pass** — margin 18.5 px visible on both sides; R1 header, R3, and every row-0 card inside the window | **pass** — `Margin` at 32.0 px per side, first-column cards at x 32.0 / 227.0 / 422.0, the recorded `x = −8` / `656 px` overflow does not reproduce, header and `Settings` inside the window |
| P2 columns and gaps follow the mockup's share | **pass** — 2 columns, gap 10.0, margin 18.5, tile padding 8 | **pass** — 3 columns (~179 px floors; the wide four-floor minimum, ~712 px, still provably exceeds the 640 px frame and the count steps down), gap 16.41, margin 32.0, tile padding 12 |
| P3 labels inside their cards, untruncated | **pass** — 0 misses at the settled scroll | **pass** — 0 misses across the scroll |
| P4 thumbnails square, full-width, centred | **pass** — aspect 1.000, thumb x/width = card x/width | **pass** — aspect 1.000, thumb = card width 179 |
| P5 a C1 drag scrolls R2; no drag opens; the reached below-fold tile opens through C1 | **pass** — 229 card drags to the last row, 0 drag-opens, pack-199 opens on tap | **pass** — 163 card drags to the last row, 0 drag-opens, pack-199 opens on tap |
| P6 strip tap reaches C1; strip drag scrolls R2; a fresh card draws no strip; the row's empty side is C1, only the button raises C2 | **pass** — see below | **pass** — see below |

### P6 detail (shared replay stage)

- **Fresh tiles:** `pack-001` (portrait) / `pack-002` (landscape) — `reset_visible() == false`; the C1 open button spans the card top-to-bottom (`button.end.y == card.end.y`): **no blank reserved strip**; a tap 4 px above the card's bottom raised that tile's C1 (`TEL event=open`); a drag from the same band scrolled R2 and opened nothing.
- **Replay tile `pack-003`:** `reset_visible() == true`; the Reset row sits inside C1's floor (portrait `reset.end.y 537.0 <= button.end.y 545.0`; same shape at landscape); the row's empty side (landscape: x 56.0, left of the 176.0 button) **dragged as an R2 scroll** and **tapped as C1** (puzzle opened, no confirm dialog); the **Reset button raised EX.confirm (C2)**, and Cancel dismissed it leaving the seeded record unchanged.

Capture: **517 `capture: PASS` checks (293 portrait + 224 landscape), 0 `capture: FAIL`**, both runs exit 0 —
[`logs/capture-portrait.log`](logs/capture-portrait.log), [`logs/capture-landscape.log`](logs/capture-landscape.log),
and the S5 state dumps [`logs/state-portrait.json`](logs/state-portrait.json) / [`logs/state-landscape.json`](logs/state-landscape.json) on this page (nulls in R2: no attempt is open from a scroll, which P5 asserts; media stays off `git` per
[`docs/playtest/wiki-evidence.md`](https://github.com/waigore/simplenono/blob/main/docs/playtest/wiki-evidence.md)).

## Acceptance framing

This is an **acceptance** run for #574 (`status:pending-acceptance` → `status:accepted` gate): the criteria tested are the defect's own — the whole screen content fits the 640×360 frame, the page margin is visible, and no card or chrome draws outside the window. The deterministic rubric record is **cited, not re-run**, per [`docs/quality/evidence/README.md`](https://github.com/waigore/simplenono/blob/main/docs/quality/evidence/README.md) — details in the in-repo manifest.
