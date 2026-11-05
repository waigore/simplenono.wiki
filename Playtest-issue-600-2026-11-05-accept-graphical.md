# Playtest run — issue #600 (graphical acceptance, mobile gallery drag vs tap)

- **Issue:** #600 Mobile gallery: scroll drag still opens a puzzle (`type:defect`, `status:pending-acceptance`, `priority:high`)
- **Run id:** `2026-11-05-accept-graphical`
- **Runner:** `issue-workflow-accept-agent` (parallel id 1), unattended, 2026-11-05
- **Build / session id:** `main@3aeedaf` (`game/` carries PR #606, merged as `6ec4077`; the only later `game/` change is #607, puzzle chrome focus colours, not the gallery path), session `issue-600-accept` ×2 (portrait / landscape), Godot 4.7.2.stable, Linux x86_64 (Mesa llvmpipe under Xvfb), fresh `user://` per run
- **Coverage mode:** `full` · graphical, two runs (the `PTU-gallery-layout` test viewports 360×640 and 640×360, seeded `pack-003` for the replay-row stage)
- **In-repo manifest:** `docs/playtest/evidence/issue-600/2026-11-05-accept-graphical/manifest.md`

## Results

| Story or protocol | Outcome | Note |
|-------------------|---------|------|
| `PTU-gallery-layout` P1 (360×640) | **pass** | page margin 18.5 per side; R1 header, R3, and every row-0 card inside the window (cards 153×236 at P (18, 147)) |
| `PTU-gallery-layout` P2 (360×640) | **pass** | 2 columns, 153 px cards, 10 px gap |
| `PTU-gallery-layout` P3 (360×640) | **pass** | every label inside its card, untruncated |
| `PTU-gallery-layout` P4 (360×640) | **pass** | thumbnail square (aspect 1.000), full card width, centred |
| `PTU-gallery-layout` P5 (360×640) | **pass** | finger tap opens C1 once; a drag from C1 scrolls R2 and opens nothing; the next tap opens the tile under the finger; a device-0 mouse click still opens C1; 229 drags to the last row, 0 mid-drag opens (scroll 24151 / max 24626); `pack-199` P (181, 386) opens through C1 — the defect's criterion |
| `PTU-gallery-layout` P6 fresh + replay tiles (360×640) | **pass** | fresh `pack-001`: no reset strip, C1 spans the card, strip tap (205, 379) opens, strip drag scrolls; seeded `pack-003`: row inside C1's floor (537 ≤ 545), row-band drag scrolls, row-band tap raises C1, Reset raises C2, Cancel leaves the record unchanged |
| `PTU-gallery-layout` P1–P6 (640×360) | **pass** | 3 columns × 179 px beside a 32 px margin, 0 containment misses; same tap/drag/mouse legs; 163 drags, 0 mid-drag opens (scroll 17193 / max 17377); `pack-199` P (227, 85) opens through C1; fresh `pack-002` strip tap (446, 322) and drag, seeded `pack-003` row inside C1's floor (308 ≤ 320) |

Capture: final line of each log — portrait `capture: RESULT pass` (300 PASS checks),
landscape `capture: RESULT pass` (231 PASS checks); both exit 0. Every press, drag, and
release goes through `Input.parse_input_event`, so Godot's emulated mouse partner arrives
with it — the exact pair the defect came from.

**Control (pre-fix tree `8fd1436`, portrait):** the same probe fails twice with the reported
symptom — a drag from C1 opens a puzzle, and the first tap after the drag does not open. On
the deliverable both pass. `logs/control-prefix-portrait.log`.

## Judged states (screenshots, graphical run of this build)

| Screenshot | Judged state |
|------------|--------------|
| `01-portrait-first` | R2 first viewport at 360×640 (2 columns, gutter, `pack-003` replay row seeded) |
| `02-portrait-scrolled` | final scrolled state after 229 drags: last row #198–#199 fully in frame, #196/#197 clipped at the band's top |
| `01-landscape-first` | R2 first viewport at 640×360 (3 columns beside the margins) |
| `02-landscape-scrolled` | final scrolled state after 163 drags: last row #198–#199 in frame |

## Media

- Screenshots: [`screenshots/`](screenshots) (4)
- Logs: [`logs/`](logs) — 2 capture logs (S5 state dumps `state-portrait.json` /
  `state-landscape.json`; both `attempt: null`, no attempt opened by a scroll, which P5
  asserts) and the pre-fix control log
