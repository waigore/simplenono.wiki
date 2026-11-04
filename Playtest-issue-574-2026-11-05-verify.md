# Playtest — issue #574 layout verification (PTU-gallery-layout at both test viewports)

- **Issue:** #574 Gallery at 640×360: the wide-frame layout exceeds the window — cards and chrome clip off both edges (`type:defect`, `status:pending-verification`)
- **Run id:** `2026-11-05-verify`
- **Build / build id:** branch `defect/574-gallery-fits-landscape-frame` at `ee1d2fd` (PR #580 head), session `issue-574-verify`, Godot 4.7.2.stable, display "Apple M5 (Apple9)", macOS arm64, fresh `user://` per run (isolated `HOME`)
- **Coverage mode:** graphical — [`PTU-gallery-layout`](https://github.com/waigore/simplenono/blob/main/specs/playtest/ux/gallery-layout.md) through the real shell, shipped pack, shipped `DBG` seams, and real pointer/touch input at the two test viewports in [`specs/view/view.md`](https://github.com/waigore/simplenono/blob/main/specs/view/view.md)
- **Expected reference:** [`MC.gallery-mobile`](https://github.com/waigore/simplenono/blob/main/specs/ux/mockups/screens/gallery-mobile.html) / `MC.gallery-desktop`, both `approved` in [`specs/ux/mockups/catalog.md`](https://github.com/waigore/simplenono/blob/main/specs/ux/mockups/catalog.md) (rows unchanged by this work)
- **In-repo manifest:** [`docs/playtest/evidence/issue-574/2026-11-05-verify/manifest.md`](https://github.com/waigore/simplenono/blob/defect/574-gallery-fits-landscape-frame/docs/playtest/evidence/issue-574/2026-11-05-verify/manifest.md) (landed on the open fix PR, per the verify evidence README)

## Scope

Verification of the fix (the `_columns_for_width` step-down in `game/presentation/gallery.gd`): the re-record of the
#545 baseline's frame-fit finding at both viewports plus the protocol's full point list (P1–P6), judged per point per
viewport. Screenshots: first viewport and final scrolled state per viewport.

## Judged states

| Screenshot | Judged state |
|------------|--------------|
| [`screenshots/01-portrait-first.png`](screenshots/01-portrait-first.png) | R2 first viewport, 360×640: 2-column grid at 153 px cards, page margin 18.5 px visible, 10 px gap, chrome R1/R3 inside the frame |
| [`screenshots/02-portrait-scrolled.png`](screenshots/02-portrait-scrolled.png) | 360×640 scrolled to the last row (offset 24115): pack-199 fully in frame at y 386, page margin still visible |
| [`screenshots/01-landscape-first.png`](screenshots/01-landscape-first.png) | R2 first viewport, 640×360: 3-column grid at ~179 px cards beside the 32 px margins — **the recorded defect does not reproduce**: no `x = −8` / 656 px scroll region, every card inside the window, gutter visible on both sides, header and Settings unclipped |
| [`screenshots/02-landscape-scrolled.png`](screenshots/02-landscape-scrolled.png) | 640×360 scrolled to the last row (offset 17125): pack-199 fully in frame at y 113, page margin still visible |

## Results (per point, per viewport)

| Point | 360×640 portrait | 640×360 landscape |
|-------|------------------|-------------------|
| P1 frame fit + page margin | **pass** | **pass** |
| P2 columns and gaps follow the mockup's share | **pass** — 2 columns, gap 10, margin 18.5 | **pass** — 3 columns (~179 px floors) beside the 32 px margins, gap 16.41; the wide minimum (~713 px) provably exceeds the 640 px frame, so the count steps down |
| P3 labels inside their cards | **pass** | **pass** |
| P4 thumbnails square, full-width, centred | **pass** — mockup `.open` is full-bleed; only `.meta` takes the 8 px padding | **pass** — same shape at 179 px, 12 px metadata padding |
| P5 a C1 drag scrolls R2; no drag opens; the reached below-fold tile opens through C1 | **pass** — 229 card drags to the last row, 0 drag-opens, pack-199 opens on tap | **pass** — 161 card drags to the last row, 0 drag-opens, pack-199 opens on tap |
| P6 metadata-strip tap reaches C1 (C2 when allowed); strip drag scrolls; no blank strip on a fresh card | **pass** — pack-001 | **pass** — pack-002 |

Capture: **495 checks `capture: PASS` (206 landscape + 289 portrait), 0 `capture: FAIL`**, both runs exit 0 —
[`logs/capture-574-landscape.log`](logs/capture-574-landscape.log) and
[`logs/capture-574-portrait.log`](logs/capture-574-portrait.log) on this page (media stays off `git`; per
[`docs/playtest/wiki-evidence.md`](https://github.com/waigore/simplenono/blob/main/docs/playtest/wiki-evidence.md)).

## Verification framing

This is a **verification** run for #574 (`status:pending-verification` → `status:pending-acceptance` gate), not an
acceptance run: `accept-project-issue` owns the acceptance gate and its deterministic-rubric citation
(run `2026-11-05-verify` in `docs/quality/evidence/issue-574/`, landed on the same PR).
