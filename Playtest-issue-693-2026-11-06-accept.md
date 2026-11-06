# Playtest evidence — issue #693 — 2026-11-06-accept

- **Issue:** #693 Gallery persisted incomplete-only filter toggle
- **Build / session id:** `main@23e1856` · session `issue-693-accept`
- **Coverage mode:** `full` · headless acceptance judgement; screenshots from the graphical run linked below
- **In-repo run folder:** `docs/playtest/evidence/issue-693/2026-11-06-accept/manifest.md`

## Results

| Story or protocol | Outcome | Note |
|-------------------|---------|------|
| AC 2 / default, missing value → off | **pass** | no document on first launch reads off |
| AC 2 / durable, survives relaunch | **pass** | child process reads `stored=true shown=true` |
| AC 3 / off lists all pack puzzles | **pass** | `tiles=200` |
| AC 4 / on hides ever-completed | **pass** | `200 -> 199`; in-progress puzzle stays |
| AC 5 / toggle updates in place | **pass** | `view=gallery` throughout |
| `PTU-gallery-reset` P2 / reset reappears | **pass** | reset tile returns while C5 is on |
| `US1.14` / `EX.confirm` disabled chrome | **pass** | C5 `disabled=true`, released on Cancel |
| `PTU-gallery-layout` P1 / P2 | **pass** | R1/R3 inside 360×640 and 640×360; 2 and 3 columns |

## Graphical screenshots

See [issue #693 graphical run](Playtest-issue-693-2026-11-06-accept-graphical) for the
screenshots and the capture log from the same build.

In this repository: `docs/playtest/evidence/issue-693/2026-11-06-accept/`.
