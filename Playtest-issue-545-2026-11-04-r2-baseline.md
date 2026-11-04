# Playtest — issue #545 (R2 layout baseline, both mobile test viewports)

- **Issue:** #545 Mobile gallery: record a graphical R2 layout baseline at both test viewports for #539 / #540 (`type:task`, `priority:normal`)
- **Run id:** `2026-11-04-r2-baseline`
- **Build / session id:** `main@47dae7a`, Godot 4.7.2.stable, display "Apple M5 (Apple9)", macOS arm64, fresh `user://` (isolated `HOME`)
- **Coverage mode:** `critical-only` ([`coverage.md`](https://github.com/waigore/simplenono/blob/main/specs/playtest/coverage.md)) — graphical, driven on the shipped shell; the two mobile test viewports from [`specs/view/view.md`](https://github.com/waigore/simplenono/blob/main/specs/view/view.md) (`360×640` and `640×360` dp)
- **Expected reference:** [`specs/ux/mockups/screens/gallery-mobile.html`](https://github.com/waigore/simplenono/blob/main/specs/ux/mockups/screens/gallery-mobile.html); `MC.gallery-mobile` was `approved` in [`specs/ux/mockups/catalog.md`](https://github.com/waigore/simplenono/blob/main/specs/ux/mockups/catalog.md) at run time (row unchanged by this task)
- **In-repo manifest:** [`docs/playtest/evidence/issue-545/2026-11-04-r2-baseline/manifest.md`](https://github.com/waigore/simplenono/blob/main/docs/playtest/evidence/issue-545/2026-11-04-r2-baseline/manifest.md)

## Scope

The R2 gallery layout on the current `main` — the baseline #539 / #540 build against. Judged
explicitly and separately: the #540 points (card spacing, per-tile label containment,
thumbnail centring) and the #539 point (R2 scrolls so later tiles are reachable), each at
both test viewports, first viewport and after a scroll attempt.

**This is a non-accepting baseline.** It records layout for #539 / #540 to build against; it
accepts nothing, and it must not be counted as acceptance evidence for another issue.

## Judged states

| Screenshot | Judged state |
|------------|--------------|
| [`screenshots/01-360x640-first.png`](screenshots/01-360x640-first.png) | R2 first viewport, 360×640: 2-column grid, 18.5 px gutter, 10 px gap; seeded long card `Done · In progress` + `Best 9:01` visible (#003's placeholder) |
| [`screenshots/02-360x640-scrolled.png`](screenshots/02-360x640-scrolled.png) | 360×640 after the swipe scroll attempt (offset 27715 of 28190): the last row `20×20 · #198` / `#199` inside R2's view, `#199`'s card ending exactly at the fold; every card's blank below-metadata strip (the reserved reset row) visible under the labels |
| [`screenshots/03-640x360-first.png`](screenshots/03-640x360-first.png) | R2 first viewport, 640×360: 4-column wide-rule grid at a 16.4 px gap — and the frame overshoot: the page gutter never lands, the first card is clipped at the left edge, and the R1 header is clipped too |
| [`screenshots/04-640x360-scrolled.png`](screenshots/04-640x360-scrolled.png) | 640×360 after the swipe scroll attempt (offset 13750 of 13934): the last row `20×20 · #196`–`#199` reachable inside R2's view |

## Results (per point, per viewport)

| Point | 360×640 | 640×360 |
|-------|---------|---------|
| `#540a` card spacing vs the mockup's share | **pass** — 2 columns, gutter 18.5 px and gap 10 px (the mockup's 20 / 10 shares at this 390-wide-frame rule; the first-row neighbours sit exactly one gap apart) | **fail** — the gap is a consistent 16.4 px and the columns follow the wide breakpoint, but the layout does not fit the frame: R2's rect starts at x=−8 and is 656 px wide, the first card is drawn clipped off the left edge, the 32 px page margin never appears on screen, and even R1's header text clips |
| `#540b` per-tile label containment | **pass** — 0 of 600 labels outside their card, 0 truncated | **pass** — 0 of 600 outside, 0 truncated |
| `#540c` thumbnail centring | **pass** — every picture square (0 not), spans the card's inner width (0 not), centred (0 not) | **pass** — square / inner width / centred (0 not) |
| `#539` R2 scrolls so later tiles are reachable | **pass** — 231 touch swipes, 0 of them opened a tile; offset 27715 of 28190; the last tile (`#199`, y 350–622 inside view 147–622) comes into R2's viewport and opens through C1 | **pass** — 115 touch swipes, 0 opens; offset 13750 of 13934; the last row (`#199`, y 65–328 in view 144–328) is inside R2's viewport and opens through C1 |

Capture: **42 checks `capture: PASS`, 0 `capture: FAIL`**, final line
`capture: RESULT pass (4 shots, 42 checks, 0 failed)`, exit 0 —
[`logs/capture.log`](logs/capture.log) on this page (kept out of the in-repo run folder per `specs/playtest/evidence.md`).

## Observations filed or carried by this baseline

- **Dead strip below C1 (filed as its own defect).** At 360×640, a tap and a 120 px touch drag
  that start on the tile's empty strip below the metadata (the reset row's blank area, present
  on every card) both do nothing: the strip swallows input, so a finger that starts there
  neither opens the tile nor scrolls R2 — `observe: 360x640 tile strip below C1 (y=407): tap
  did nothing; drag-up moved nothing` in the capture log. The strip lies outside R2's view at
  the 640×360 fold, so it was not probed there. The approved mockup draws no reset row on a
  fresh tile and stretches C1 over the whole card.
- **Frame overshoot at 640×360** — the fail recorded on `#540a` above; the R1 header
  clipping is also on that shot, which is an R3 symptom the grid overshoot sits inside.
- **Every card reserves an empty strip below its metadata.** The grid holds exactly 200
  tiles (the run's fixture asserts 200 and the scrolled shot's last row is `#199`), but
  every card draws a ~50–64 px blank band under its labels — the reset row's reserved
  height — where the approved mockup draws none on a fresh tile. That is the same strip
  the dead-band observation above measured; recorded here because it shows on the frames.
- **`PTU-gallery-reset` cannot judge R2 layout** — its steps and I1–I4 judge tile status and
  reset, not layout. Follow-up task filed to add a layout protocol.

## Notes

The two viewports were judged on the shown frames: each screenshot is the display's drawn
frame after the window was sized to that frame; the swipes were real touch-drag sequences
(`InputEventScreenTouch` + `ScreenDrag`) starting on each tile's tappable C1 area, so the
scroll evidence is the shipped tree's own touch path, not a scroll bar or debug seam.

At 640×360 the shipped tree applies its wide breakpoint (4 columns); its per-tile values are
logged (`page margin=32.0 grid gap=16.4 font=9`) and the first row's card rects
(`x=-8 … 640`) record the overshoot for #540's owner. The run does not re-judge the tile
metadata padding divergence that #540's own acceptance run already recorded; that is #540's.

## Paths

| Artifact | Path |
|----------|------|
| Probe (run from the repo root, project given by `--path game`) | [`docs/playtest/evidence/issue-545/probe/probe_gallery_r2_baseline.gd`](https://github.com/waigore/simplenono/blob/main/docs/playtest/evidence/issue-545/probe/probe_gallery_r2_baseline.gd) |
| Capture console (42 PASS, final RESULT) | [`logs/capture.log`](logs/capture.log) |
| Screenshots (4 frames) | this page, `playtest/issue-545/2026-11-04-r2-baseline/screenshots/` |
| In-repo run folder | [`docs/playtest/evidence/issue-545/2026-11-04-r2-baseline/`](https://github.com/waigore/simplenono/tree/main/docs/playtest/evidence/issue-545/2026-11-04-r2-baseline) (`manifest.md` + `notes.md` only) |

## Reproduce

```sh
run=/tmp/opencode/run545
mkdir -p "$run/home"
HOME="$run/home" godot --path game \
  -s docs/playtest/evidence/issue-545/probe/probe_gallery_r2_baseline.gd -- \
  --build-id=main@47dae7a --shot-dir="$run/shots" --run-folder="$run"
```

The probe sizes the window to each judged frame directly (`root.size` +
`DisplayServer.window_set_size`) because the desktop floor refuses 360 px through
`DisplayServer` alone, drives the shipped shell's gallery at each viewport, and captures
`root.get_texture().get_image()` after the frame that was actually drawn.
