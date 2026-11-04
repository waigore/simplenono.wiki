# Playtest — issue #565 (30 replaced pack rows, three bands)

- **Issue:** #565 Regenerate 30 pack pictures (10×10 / 15×15 / 20×20) (`type:task`, `status:pending-acceptance`)
- **Build / session id:** `main@78e9766` / `issue-565-accept` (Godot 4.7.2 stable; `game/` equals the delivered tree `e8a03ea`)
- **Coverage mode:** `full` ([coverage.md](https://github.com/waigore/simplenono/blob/main/specs/playtest/coverage.md))
- **Run:** 2026-11-05, graphical (`godot --path game`, not `--headless`), `--debug-seams`, 900×1200, fresh `HOME`
- **Detailed record:** [docs/playtest/evidence/issue-565/2026-11-05-accept/manifest.md](https://github.com/waigore/simplenono/blob/main/docs/playtest/evidence/issue-565/2026-11-05-accept/manifest.md)
- **Deterministic quality record:** [issue-565/2026-11-05-verify/manifest.md](https://github.com/waigore/simplenono/blob/main/docs/quality/evidence/issue-565/2026-11-05-verify/manifest.md) (cited, not re-run; `game/` identical)

## Results

| Protocol | Level | Result |
|----------|-------|--------|
| `PTU-play-puzzle` (`pack-000`) | UX | pass |
| `PTU-mark-input` (`pack-018`) | UX | pass |
| `PTD-ready-and-marks` (`pack-018`) | Design | pass |
| `PTD-crosses-and-fills` (`pack-180`, then all rows) | Design | pass |
| `PTD-solve-and-pb` (all 30 delivered boards) | Design | pass |
| `PTD-pack-finished`, `PTU-leave-resume`, `PTU-settings`, `PTU-gallery-reset`, `PTU-gallery-layout` | — | N/A — not reached by a picture/pack-data deliverable that changes no runtime code |

Final line: `capture: RESULT pass (12 shots, 0 checks failed)`, 293 `capture: PASS` checks, 200 puzzles accepted and 0 rejected, and after the run `Completed 29 / 200` in the gallery (every delivered board but the mark one).

## Screenshots

All images come from this graphical run of this build.

| File | Protocol / pass item | What it shows |
|------|----------------------|---------------|
| [01-gallery-fresh.png](playtest/issue-565/2026-11-05-accept/screenshots/01-gallery-fresh.png) | `PTU-play-puzzle` S1 | Gallery, 200 puzzles load, none completed |
| [02-puzzle-000-open-ready.png](playtest/issue-565/2026-11-05-accept/screenshots/02-puzzle-000-open-ready.png) | `PTU-play-puzzle` P1, `PTD-ready-and-marks` | pack-000 opened via `DBG.3`, Ready beat, delivered 10×10 clue widths |
| [03-puzzle-000-one-fill-from-solve.png](playtest/issue-565/2026-11-05-accept/screenshots/03-puzzle-000-one-fill-from-solve.png) | `PTD-crosses-and-fills` P2, `PTD-solve-and-pb` P1 | pack-000 board one fill from solve |
| [04-result-000-pictures.png](playtest/issue-565/2026-11-05-accept/screenshots/04-result-000-pictures.png) | `PTU-play-puzzle` P1–P2 | pack-000 solved → result screen; both picture ids resolve |
| [05-gallery-000-done.png](playtest/issue-565/2026-11-05-accept/screenshots/05-gallery-000-done.png) | `PTU-play-puzzle` P2 | Back → gallery, #000 Done with its delivered picture tile |
| [06-puzzle-018-marks.png](playtest/issue-565/2026-11-05-accept/screenshots/06-puzzle-018-marks.png) | `PTU-mark-input` P1–P5, `PTD-ready-and-marks` P2/P3 | pack-018: fill/clear/complement/drag run over the delivered 15×15 cells, wrong fill playable, pause froze elapsed |
| [07-gallery-018-in-progress.png](playtest/issue-565/2026-11-05-accept/screenshots/07-gallery-018-in-progress.png) | `PTU-mark-input` | pack-018 In progress after unsolved marks; #000 still Done |
| [08-puzzle-180-crossed.png](playtest/issue-565/2026-11-05-accept/screenshots/08-puzzle-180-crossed.png) | `PTD-crosses-and-fills` P1 | pack-180 with all 239 non-solution cells crossed |
| [09-result-180-pictures.png](playtest/issue-565/2026-11-05-accept/screenshots/09-result-180-pictures.png) | `PTD-crosses-and-fills` P2 | pack-180 solved with every cross still held → result screen |
| [10-result-035-pictures.png](playtest/issue-565/2026-11-05-accept/screenshots/10-result-035-pictures.png) | `PTD-solve-and-pb` P1 | the 15×15 band's judged result frame |
| [11-puzzle-198-last-fill.png](playtest/issue-565/2026-11-05-accept/screenshots/11-puzzle-198-last-fill.png) | `PTD-solve-and-pb` P1 | pack-198 solved on its last fill → result frame |
| [12-gallery-final.png](playtest/issue-565/2026-11-05-accept/screenshots/12-gallery-final.png) | `PTD-solve-and-pb` P1, `PTU-play-puzzle` P2 | the gallery after the run: `Completed 29 / 200`, delivered thumbnails on the done tiles |

## Logs

| File | Content |
|------|---------|
| [capture.log](playtest/issue-565/2026-11-05-accept/logs/capture.log) | The graphical run, every check and shot, `TEL` session lines (`session=issue-565-accept build=main@78e9766`) |
| [expectations.log](playtest/issue-565/2026-11-05-accept/logs/expectations.log) | Independent derivation of all 30 rows (`tools/expectations_565.py`, own fill rule + own line solver at 10/15/20) |
| [derive-judge.log](playtest/issue-565/2026-11-05-accept/logs/derive-judge.log) | Repo `puzzle_derive.py` derive (30× byte-identical) and judge (30× `verdict: pass`) |
| [acceptance-checks.log](playtest/issue-565/2026-11-05-accept/logs/acceptance-checks.log) | `generate_pack --check`, `asset_manifest --check`, `asset_catalog`, `spec_lint` |
| [state-pack-198.json](playtest/issue-565/2026-11-05-accept/logs/state-pack-198.json) | `DBG.1` state dump of the final judged board |
| [expect.json](playtest/issue-565/2026-11-05-accept/logs/expect.json) | The independent grids the probe judged against |
