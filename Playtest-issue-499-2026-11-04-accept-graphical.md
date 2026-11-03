# Playtest — issue #499 (graphical acceptance)

- **Issue:** #499 Release export presets and asset manifest packaging for the five supported platforms (`type:task`)
- **Run id:** `2026-11-04-accept-graphical`
- **Build / session id:** `main@eb6627f` (PR #500 squash), Godot 4.7.2.stable, session `issue-499-accept`
- **Coverage mode:** `full` ([`coverage.md`](https://github.com/waigore/simplenono/blob/main/specs/playtest/coverage.md)) · graphical (900×1200), Metal Forward+, macOS arm64
- **In-repo manifest:** [`docs/playtest/evidence/issue-499/2026-11-04-accept-graphical/manifest.md`](https://github.com/waigore/simplenono/blob/main/docs/playtest/evidence/issue-499/2026-11-04-accept-graphical/manifest.md)

## Scope

The deliverable adds release presets, the export script, the static release-asset check,
and the resolver's release read ([ADR-0008](https://github.com/waigore/simplenono/blob/main/specs/adr/decisions/0008-release-asset-manifest.md)).
It changes no screen, rule, or asset. The playable reach is the asset read the shipped UI
performs, judged as `ACC.G3` with `ACC.A1`–`A3`.

## Results

| Story or protocol | Outcome | Note |
|-------------------|---------|------|
| `ACC.A1` one reader, one of the two shipped paths | **pass** | `manifest_path=res://../assets/manifest.json` (dev read) |
| `ACC.G3` every picture ID the pack names resolves | **pass** | 400 / 400 picture IDs resolved through the resolver |
| `ACC.A3` unknown ID fails loudly | **pass** | `unresolved asset id …` logged, returns null |
| `ACC.G3` gallery lists the pack | **pass** | 200 entries, 200 tiles |
| `PTU-play-puzzle` P1 (open, mark, solve, result, back) | **pass** | real tap filled a cell; solve reached the result |
| `PTU-leave-resume` S1–S3 (open, mark, Leave, reopen) | **pass** | tile reads In progress; C1 reopens |
| `ACC.G3` completed tile and result draw the stored picture | **pass** | see `04` and `05` |

Capture: **25 `capture: PASS`, 0 failures**, final line `capture: RESULT pass (5 shots, 0 checks failed)`, exit 0 —
[`logs/capture.log`](logs/capture.log).

## Judged states (all images from this graphical run of this build)

| Path | What it shows |
|------|---------------|
| `screenshots/01-gallery-app-start.png` | Gallery at app start, 200 tiles, clean save |
| `screenshots/02-puzzle-open-picture.png` | `pack-004` open, one real tap filled a clear cell |
| `screenshots/03-gallery-after-leave.png` | Back on the gallery, `#004` In progress |
| `screenshots/04-result-picture.png` | `pack-003` solved: the stored picture resolved from the manifest |
| `screenshots/05-gallery-after-back.png` | Gallery after Back: `#003` Done, tile draws its catalogued picture |

## Release-build evidence (same tree, same session)

| Log | What it proves |
|-----|----------------|
| [`logs/release-read.log`](logs/release-read.log) | With the dev manifest absent, the resolver reads `res://release/asset_manifest.json`; 406/406 manifest entries resolve; unknown ID is loud |
| [`logs/export.log`](logs/export.log) | One `export_release.sh` run wrote `Linux/`, `Windows/`, `macOS/`; the macOS PCK holds `release/asset_manifest.json`; the exported release runs and exits clean; `game/release/` removed on exit |
| [`logs/checks.log`](logs/checks.log) | `check_release_assets.py` 0 errors, then exit 1 with a missing picture and 0 again after restore; 16 unit tests pass; spec lint 0 errors; `build/release/` ignored |
| [`logs/h2-no-seams.log`](logs/h2-no-seams.log) | `paint` without `--debug-seams` exits 2 and writes no run folder |
| [`logs/gut.log`](logs/gut.log) | GUT 328/328 with the override tests unmodified |
| [`logs/state-pack-003.json`](logs/state-pack-003.json) | `DBG.2` state dump after the run |

## Notes

- **No Android package was built.** AC6's Android leg needs the PO release keystore
  (`GODOT_ANDROID_KEYSTORE_RELEASE_*`) and the Android SDK; the preset's
  `permissions/internet=false` and `package/unique_name=com.simplenono.game` are static facts only.
- **No iOS package** — out of scope per the issue (Apple identity is PO-blocked).
- Run from a fresh save (`HOME` isolated), so the run is reproducible and touches no local dev save.
