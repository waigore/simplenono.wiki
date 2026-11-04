# Playtest — issue #563 (graphical acceptance)

- **Issue:** #563 Colourful asymmetrical puzzle pictures (30 regen) (`type:epic`, `priority:high`)
- **Run id:** `2026-11-05-accept-graphical`
- **Build / build id:** acceptance tree `00c2ee1` (`task/564-colourful-picture-specs` head;
  `game/` equals deliverable commit `89263b6` — [`git diff 89263b6 00c2ee1 -- game/`](https://github.com/waigore/simplenono/compare/89263b6...00c2ee1) is
  empty; the deterministic record [`issue-563/2026-11-05-verify/manifest.md`](https://github.com/waigore/simplenono/blob/task/564-colourful-puzzle-picture-specs/docs/quality/evidence/issue-563/2026-11-05-verify/manifest.md)
  covers this `game/` tree), sessions `issue-563-accept` (390×844 portrait) and
  `issue-563-accept-landscape` (844×390 landscape), Godot 4.7.2.stable, Metal
  Forward+ (macOS, Apple M5), fresh `user://` (`HOME`) per session
- **Coverage mode:** `full`
- **Results:** see in-repo [`manifest.md`](https://github.com/waigore/simplenono/blob/task/564-colourful-puzzle-picture-specs/docs/playtest/evidence/issue-563/2026-11-05-accept-graphical/manifest.md)
  and [`notes.md`](https://github.com/waigore/simplenono/blob/task/564-colourful-puzzle-picture-specs/docs/playtest/evidence/issue-563/2026-11-05-accept-graphical/notes.md)
- **Result:** `capture: RESULT pass` ×2 (portrait, landscape)

## Screenshots (portrait / landscape)

| Shot | What it shows |
|------|---------------|
| [01-portrait-gallery.png](playtest/issue-563/2026-11-05-accept-graphical/screenshots/01-portrait-gallery.png) | Fresh gallery: all tiles at the placeholder glyph (`PS1.5` — stored pictures show only on solved tiles) |
| [02-portrait-puzzle-10x10.png](playtest/issue-563/2026-11-05-accept-graphical/screenshots/02-portrait-puzzle-10x10.png) | 10×10 regen `pack-000` in portrait: one framing, no scroll affordance |
| [02-portrait-puzzle-15x15.png](playtest/issue-563/2026-11-05-accept-graphical/screenshots/02-portrait-puzzle-15x15.png) | 15×15 regen `pack-010` in portrait |
| [02-portrait-puzzle-20x20.png](playtest/issue-563/2026-11-05-accept-graphical/screenshots/02-portrait-puzzle-20x20.png) | 20×20 regen `pack-180` in portrait (largest portrait shot) |
| [02-landscape-puzzle-10x10.png](playtest/issue-563/2026-11-05-accept-graphical/screenshots/02-landscape-puzzle-10x10.png) | 10×10 `pack-000` in landscape |
| [02-landscape-puzzle-15x15.png](playtest/issue-563/2026-11-05-accept-graphical/screenshots/02-landscape-puzzle-15x15.png) | 15×15 `pack-010` in landscape |
| [02-landscape-puzzle-20x20.png](playtest/issue-563/2026-11-05-accept-graphical/screenshots/02-landscape-puzzle-20x20.png) | 20×20 `pack-180` in landscape (largest landscape shot) |
| [03-portrait-crosses.png](playtest/issue-563/2026-11-05-accept-graphical/screenshots/03-portrait-crosses.png) | Two sample crosses on non-solution cells of `pack-180` at Ready |
| [021-portrait-filling.png](playtest/issue-563/2026-11-05-accept-graphical/screenshots/021-portrait-filling.png) | Mid-fill state: fills landing, crosses kept, board unsolved |
| [04-portrait-result-stage-S2.png](playtest/issue-563/2026-11-05-accept-graphical/screenshots/04-portrait-result-stage-S2.png) | Result morph S2 (fill layer) |
| [04-portrait-result-stage-S3.png](playtest/issue-563/2026-11-05-accept-graphical/screenshots/04-portrait-result-stage-S3.png) | Result morph S3 — the shipped colourful `pack-180` picture (balloon festival) fading in |
| [04-portrait-result-stage-S1.png](playtest/issue-563/2026-11-05-accept-graphical/screenshots/04-portrait-result-stage-S1.png) | Result at Default with C1 Back available |
| [05-portrait-gallery-after.png](playtest/issue-563/2026-11-05-accept-graphical/screenshots/05-portrait-gallery-after.png) | Gallery after Back: `20×20 · #180` reads Done with the stored colourful thumbnail, Best 0:01, Reset strip |

## Logs

- [capture-portrait-console.log](playtest/issue-563/2026-11-05-accept-graphical/logs/capture-portrait-console.log) — session `issue-563-accept`, `capture: PASS/FAIL` lines, step timings, state-dump line
- [capture-landscape-console.log](playtest/issue-563/2026-11-05-accept-graphical/logs/capture-landscape-console.log) — session `issue-563-accept-landscape`
- [state-pack-180.json](playtest/issue-563/2026-11-05-accept-graphical/logs/state-pack-180.json) — `DBG.4` dump at the solve-stage judgement
