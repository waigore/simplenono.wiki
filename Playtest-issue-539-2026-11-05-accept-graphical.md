# Playtest run — issue #539 (graphical acceptance, mobile gallery scroll)

- **Issue:** #539 Mobile gallery: puzzle grid does not scroll (`type:defect`, `status:pending-acceptance`, `priority:high`)
- **Run id:** `2026-11-05-accept-graphical`
- **Runner:** `issue-workflow-accept-agent` (parallel id 1), unattended, 2026-11-05
- **Build / session id:** the deliverable tree `main@dd0b141` (`game/` identical to the verified deliverable `8c941af` — `git diff 8c941af dd0b141 -- game/` is empty; the later commits are evidence-only), session `issue-539-accept` ×2 (portrait / landscape), Godot 4.7.2.stable, macOS arm64, fresh `user://` per run
- **Coverage mode:** `full` · graphical, two runs (the `PTU-gallery-layout` test viewports 360×640 and 640×360, seeded `pack-003` for the replay-row stage)
- **In-repo manifest:** `docs/playtest/evidence/issue-539/2026-11-05-accept-graphical/manifest.md`

## Results

| Story or protocol | Outcome | Note |
|-------------------|---------|------|
| `PTU-gallery-layout` P1 (360×640) | **pass** | margin visible on both sides; R1 header, R3, and every row-0 card inside the window |
| `PTU-gallery-layout` P2 (360×640) | **pass** | 2 columns (cards 153 px), page-margin-relative |
| `PTU-gallery-layout` P3 (360×640) | **pass** | 0 labels outside their card or truncated |
| `PTU-gallery-layout` P4 (360×640) | **pass** | thumbnail square (aspect 1.000), full-width, centred |
| `PTU-gallery-layout` P5 (360×640) | **pass** | 229 card touch-drag swipes to the last row, 0 mid-drag opens (scroll settles at 24151 / max 24664); `pack-199` (20×20 · #199) in frame at P (181, 386) size 153×236 and opens through C1 — the defect's AC |
| `PTU-gallery-layout` P6 fresh + replay tiles (360×640) | **pass** | fresh `pack-001`: no reset strip, strip tap open, strip drag scrolled; seeded `pack-003`: row inside C1's floor, row-band drag scrolls, row-band tap raises C1, Reset button raises C2 (`EX.confirm`), Cancel leaves the seeded record unchanged |
| `PTU-gallery-layout` P1–P6 (640×360) | **pass** | 3 columns × 179 px beside the margins, 0 containment misses; 163 drags with no mid-drag open (scroll 17193 / max 17546); `pack-199` in frame at P (227, 85) opens through C1; fresh `pack-002` strip tap/drag and the replay row behave identically |

Capture: final line of each log — portrait `capture: RESULT pass` (293 PASS checks),
landscape `capture: RESULT pass` (224 PASS checks); both exit 0.

## Judged states (screenshots, graphical run of this build)

| Screenshot | Judged state |
|------------|--------------|
| `01-portrait-first` | R2 first viewport at 360×640 (2 columns, gutter, seeding visible on `pack-003`) |
| `02-portrait-scrolled` | final scrolled state after 229 drags: last row #196–#199 inside the window |
| `01-landscape-first` | R2 first viewport at 640×360 (3 columns beside the margins) |
| `02-landscape-scrolled` | final scrolled state after 163 drags: last row #198–#199 inside the window |

## Media

- Screenshots: `playtest/issue-539/2026-11-05-accept-graphical/screenshots/` (4)
- Logs: `playtest/issue-539/2026-11-05-accept-graphical/logs/` (2 capture logs, S5 state dumps `state-portrait.json` / `state-landscape.json` — attempt fields null, no attempt open from a scroll, which P5 asserts)
