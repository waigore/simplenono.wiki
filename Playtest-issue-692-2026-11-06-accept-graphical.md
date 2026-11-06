# Playtest evidence — issue #692 — 2026-11-06-accept-graphical

- **Issue:** #692 Hint-free gallery star: gold and larger on mobile
- **Build / session id:** `main@2126908` · session `issue-692-accept`
- **Coverage mode:** `full` · graphical, 900×1200 and 1080×900 Xvfb on Linux x86_64, Godot 4.7.2, fresh `user://`
- **In-repo run folder:** `docs/playtest/evidence/issue-692/2026-11-06-accept-graphical/manifest.md`

## Results

| Story or protocol | Outcome | Note |
|-------------------|---------|------|
| `PTU-gallery-layout` P1 | **pass** | the tile fits inside the frame horizontally at both frames |
| `PTU-gallery-layout` P2 | **pass** | 900×1200 lays two columns; 1080×900 lays four |
| `PTU-gallery-layout` P4 | **pass** | the thumb is a square (aspect 1.00) |
| Issue AC / `US1.8` narrow | **pass** | Gold star, 51.0 px on a 404 px thumb (1/8), inset 10.2 px; larger than the old 12 px |
| Issue AC / `US1.8` wide | **pass** | Gold star, 14.9 px on a 237 px thumb (1/16), inset 6.0 px; near today's 14 px |
| Issue AC / flat geometric | **pass** | flat five-point star; no glow, sparkle, or flourish |
| `PER.R7` / non-hint-free tile | **pass** | a tile without hint-free shows no star |
| `PTU-gallery-reset` P2 | **pass** | Confirm cleared ever-completed and hint-free; tile `Not started`, no star |

Capture: `capture: RESULT pass (3 shots, 0 checks failed)`, exit 0 —
[`logs/capture.log`](playtest/issue-692/2026-11-06-accept-graphical/logs/capture.log).

## Judged states (graphical run of this build)

| Screenshot | What it shows |
|------------|---------------|
| [01-narrow-gold-star](playtest/issue-692/2026-11-06-accept-graphical/screenshots/01-narrow-gold-star.png) | 900×1200: Gold star at the thumb's upper-left, 51 px |
| [02-wide-gold-star](playtest/issue-692/2026-11-06-accept-graphical/screenshots/02-wide-gold-star.png) | 1080×900: Gold star, 14.9 px, near today's scale |
| [03-reset-clears-star](playtest/issue-692/2026-11-06-accept-graphical/screenshots/03-reset-clears-star.png) | after Confirm: tile `Not started`, no star |

## Logs

- [`logs/capture.log`](playtest/issue-692/2026-11-06-accept-graphical/logs/capture.log) — the run's console (PASS/FAIL, star pixel readings).
- [`logs/state-attempt.json`](playtest/issue-692/2026-11-06-accept-graphical/logs/state-attempt.json) — `DBG.2` state dump (gallery-only run; no open attempt).
