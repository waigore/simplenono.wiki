# Playtest evidence — issue #610 (acceptance, 17 regenerated pack pairs)

- **Issue:** #610 `K5` pack-look closing review across the 200 approved pairs
- **Run:** `2026-11-05-accept-graphical`
- **Build:** `main` at `006de2c` (deliverable `249aa66`, PR #621; the only later `game/` change is #625's clue-label layout in `game/presentation/puzzle_board.gd` + its test)
- **Session:** `issue-610-accept`, Godot 4.7.2, 900×1200, Xvfb/llvmpipe, fresh `user://`
- **Coverage mode:** `full` · graphical
- **Verdict:** **pass** — `capture: RESULT pass (12 shots, 0 checks failed)`, 178 `capture: PASS` checks

In-repo manifest: [`docs/playtest/evidence/issue-610/2026-11-05-accept-graphical/manifest.md`](https://github.com/waigore/simplenono/blob/main/docs/playtest/evidence/issue-610/2026-11-05-accept-graphical/manifest.md) · notes: [`notes.md`](https://github.com/waigore/simplenono/blob/main/docs/playtest/evidence/issue-610/2026-11-05-accept-graphical/notes.md)

## Results

| Protocol / item | Outcome |
|-----------------|---------|
| `PTU-play-puzzle` S1–S4 on `pack-002` (10×10) | pass — open, ready beat, one fill from solve, result, Back, gallery tile |
| `PTU-mark-input` S2–S5 on `pack-049` (15×15) | pass — fill, clear, complement, drag-paint; `DBG.2` agreed on every touched cell |
| `PTD-ready-and-marks` S1–S4 / P1–P3 on `pack-049` | pass — no marks during the beat, empty-clue lines stay clear, wrong fill stays playable, pause freezes elapsed |
| `PTD-crosses-and-fills` P1–P2 on `pack-184` (20×20) | pass — every non-solution cell crossed first; the win tolerated them |
| `PTD-solve-and-pb` S1 / P1 on all 17 regenerated boards | pass — every board finishes from its committed `solution-fills` and resolves its picture pair |
| AC 5 gallery half — thumbnails for all 17 | pass — provider resolves all 17; every completed tile draws its stored picture, the in-progress tile its placeholder |
| AC 5 result half — result morph for all 17 | pass — both picture ids resolve on every regenerated pair's result screen |

## Media

| Path | Content |
|------|---------|
| [`screenshots/01-gallery-fresh.png`](screenshots/01-gallery-fresh.png) | fresh gallery after `DBG.reset_puzzle` over all 200 ids |
| [`screenshots/02-puzzle-002-open-ready.png`](screenshots/02-puzzle-002-open-ready.png) | regenerated 10×10 board after the get-set-ready beat |
| [`screenshots/03-puzzle-002-one-fill-from-solve.png`](screenshots/03-puzzle-002-one-fill-from-solve.png) | `pack-002` one correct fill from solve |
| [`screenshots/04-result-002-pictures.png`](screenshots/04-result-002-pictures.png) | result screen's two-stage morph, new square + pixel pair |
| [`screenshots/05-gallery-002-done.png`](screenshots/05-gallery-002-done.png) | gallery after the first solve, tile showing the new thumbnail |
| [`screenshots/06-puzzle-049-marks.png`](screenshots/06-puzzle-049-marks.png) | regenerated 15×15 board carrying the mark-run marks |
| [`screenshots/07-gallery-049-in-progress.png`](screenshots/07-gallery-049-in-progress.png) | in-progress tile for `pack-049` |
| [`screenshots/08-puzzle-184-crossed.png`](screenshots/08-puzzle-184-crossed.png) | regenerated 20×20 board with every non-solution cell crossed |
| [`screenshots/09-result-184-pictures.png`](screenshots/09-result-184-pictures.png) | `pack-184` result screen — the win tolerated the crosses |
| [`screenshots/10-result-137-pictures.png`](screenshots/10-result-137-pictures.png) | `pack-137` result frame (the market-awning near-twin's replacement) |
| [`screenshots/11-puzzle-188-last-fill.png`](screenshots/11-puzzle-188-last-fill.png) | `pack-188` deciding fill frame at the morph end |
| [`screenshots/13-gallery-regenerated-thumbs.png`](screenshots/13-gallery-regenerated-thumbs.png) | gallery after 16 completions, regenerated thumbnails drawn |
| [`logs/capture.log`](logs/capture.log) | full capture console (`RESULT pass (12 shots, 0 checks failed)`) |
| [`logs/state-pack-188.json`](logs/state-pack-188.json) | `DBG.2` state dump (last leg) |
