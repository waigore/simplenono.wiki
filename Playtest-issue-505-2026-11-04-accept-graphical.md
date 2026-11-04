# Playtest — issue #505 (graphical acceptance, mobile puzzle framing)

- **Issue:** #505 Mobile: maximize puzzle board in remaining viewport (`type:task`) — evidence owed by #535
- **Run id:** `2026-11-04-accept-graphical`
- **Build / session id:** `main@754ac2c`, Godot 4.7.2.stable, session `issue-505-graphical`
- **Coverage mode:** `critical-only` ([`coverage.md`](https://github.com/waigore/simplenono/blob/main/specs/playtest/coverage.md)) · graphical, Vulkan on llvmpipe under Xvfb, Linux x86_64, fresh `user://` (isolated `HOME`)
- **In-repo manifest:** [`docs/playtest/evidence/issue-505/2026-11-04-accept-graphical/manifest.md`](https://github.com/waigore/simplenono/blob/main/docs/playtest/evidence/issue-505/2026-11-04-accept-graphical/manifest.md)
- **Prepares:** the acceptance decision recorded on [#532](https://github.com/waigore/simplenono/issues/532)

## Scope

`PTU-play-puzzle` S1 / P3 / F3 (`specs/playtest/ux/play-puzzle.md`) — the mobile framing protocol:
one framing for the clue-led board at 10×10, 15×15 and 20×20, in portrait and in landscape, with no
scroll, pan or pinch-zoom, every row and column clue legible. This run is the graphical re-run of the
headless judgement of the same build family (`2026-11-04-accept-headless`) that could not turn the
frame or write protocol screenshots. It also settles that run's cell-paint observation.

## Results

| Story / protocol | Outcome |
|------------------|---------|
| `PTU-play-puzzle` S1 / P3 / F3 portrait 10×10 | **pass** — one framing, every clue inside its bar, no scroll/pan/zoom |
| `PTU-play-puzzle` S1 / P3 / F3 portrait 15×15 | **pass** |
| `PTU-play-puzzle` S1 / P3 / F3 portrait 20×20 | **pass** — 19 px clue face, 38 px cells at 900×1600 |
| `PTU-play-puzzle` S1 / P3 / F3 landscape 20×20 | **pass** — real 1600×900 frame; 16 px clue face, 33 px cells |
| Viewport 360×640, 20×20 | **pass** — 7 px clue face (the `UIS.T1` floor), 14 px cells |
| Viewport 640×360, 20×20 | **pass** — 9 px cells, 7 px clue face |
| Cell paint (headless run's observation) | **closed** — cells paint: every cell interior is a C1–C4 swatch and clears are Paper |

Capture: **112 checks `capture: PASS`, 0 `capture: FAIL`**, final line
`capture: RESULT pass (8 shots, 112 checks, 0 failed)`, exit 0 — [log](playtest/issue-505/2026-11-04-accept-graphical/logs/capture.log).

## Judged states (graphical run of this build)

| File | Protocol item | What it shows |
|------|---------------|---------------|
| [`screenshots/01-portrait-10x10.png`](playtest/issue-505/2026-11-04-accept-graphical/screenshots/01-portrait-10x10.png) | S1 / P3 portrait | 900×1600, `pack-000` 10×10 framed board |
| [`screenshots/02-portrait-15x15.png`](playtest/issue-505/2026-11-04-accept-graphical/screenshots/02-portrait-15x15.png) | S1 / P3 portrait | 900×1600, `pack-010` 15×15 |
| [`screenshots/03-portrait-20x20.png`](playtest/issue-505/2026-11-04-accept-graphical/screenshots/03-portrait-20x20.png) | S1 / P3 portrait | 900×1600, `pack-180` 20×20 — the portrait/20×20 screenshot the protocol asks for |
| [`screenshots/04-portrait-20x20-paused.png`](playtest/issue-505/2026-11-04-accept-graphical/screenshots/04-portrait-20x20-paused.png) | S1 / P3 after pause | same board after puzzle → settings → back resumes it |
| [`screenshots/05-portrait-20x20-marks.png`](playtest/issue-505/2026-11-04-accept-graphical/screenshots/05-portrait-20x20-marks.png) | P3 marks | 130 fills and a cross in their cells; clues stay legible |
| [`screenshots/06-landscape-20x20.png`](playtest/issue-505/2026-11-04-accept-graphical/screenshots/06-landscape-20x20.png) | S1 / P3 landscape | 1600×900 frame, `pack-180` 20×20 — the landscape/20×20 screenshot |
| [`screenshots/07-360x640-20x20.png`](playtest/issue-505/2026-11-04-accept-graphical/screenshots/07-360x640-20x20.png) | S1 test viewport | 360×640 portrait, 20×20 at the 7 px clue floor |
| [`screenshots/08-640x360-20x20.png`](playtest/issue-505/2026-11-04-accept-graphical/screenshots/08-640x360-20x20.png) | S1 test viewport | 640×360 landscape, 20×20 |

The evidence rule asks for one screenshot per orientation at the largest tested size; `03` (portrait)
and `06` (landscape) are those two, and `01`, `02`, `07`, `08` add the other sizes and viewports.

## Notes

- **Display.** No monitor on this host; Xvfb (`xvfb-run`, 1800×1700×24) with Vulkan on llvmpipe. The
  window was really resized for each judged frame (900×1600 portrait, 1600×900 landscape, then the
  two protocol viewports) and each shot is the display's frame texture.
- **Mobile branch on a desktop host.** The shipped scene picks the desktop framing rule on Linux, so
  the opened board is switched to `PuzzleBoard.PLATFORM_MOBILE` through the public seam the unit
  tests use (`set_platform`), before every frame is judged.
- **The cell-paint observation is closed.** The headless run could not tell whether cells painted.
  This run sampled cell interiors in the displayed frames: every sample is a C1–C4 swatch (Paper,
  Rule, Ink, Cross), every clear cell interior is Paper C1, and the 130 filled cells of the marks
  shot are Ink C2. No defect is filed.
- **Viewports were reachable after all.** The headless run reported the 360×640 / 640×360 frames as
  not driveable through Godot's minimum window size. This probe sets the root window size directly
  (`root.size` plus `DisplayServer.window_set_size`), and the window gave both frames exactly; both
  were judged and captured.
