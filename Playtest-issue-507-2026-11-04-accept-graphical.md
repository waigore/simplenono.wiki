# Playtest — issue #507 (graphical acceptance)

- **Issue:** #507 Result screen: Back to gallery label invisible until clicked (`type:defect`)
- **Run id:** `2026-11-04-accept-graphical`
- **Build / session id:** `main@4953c48` (PR #510 squash `b104b65` plus evidence PR #512), Godot 4.7.2.stable, session `issue-507-accept`
- **Coverage mode:** `full` ([`coverage.md`](https://github.com/waigore/simplenono/blob/main/specs/playtest/coverage.md)) · graphical (900×1200), Vulkan Forward+ on llvmpipe under Xvfb, Linux x86_64, fresh `user://` (isolated `HOME`)
- **In-repo manifest:** [`docs/playtest/evidence/issue-507/2026-11-04-accept-graphical/manifest.md`](https://github.com/waigore/simplenono/blob/main/docs/playtest/evidence/issue-507/2026-11-04-accept-graphical/manifest.md)

## Scope

PR #510 changes two theme color overrides on `ResultScreen._style_back_button()`:
`font_focus_color` and `font_hover_pressed_color` become Ink (`PAL.K1`). The playable reach is
`UI-result.C1`'s `copy.back`, plus the flows that build it.

## Results

| Story or protocol | Outcome | Note |
|-------------------|---------|------|
| `PTU-play-puzzle` S3 (fills solve `pack-003`, app leaves for `UI-result`) | **pass** | solve reached the result |
| `PTU-play-puzzle` S4 (morph Default, C1 Back) | **pass** | C1 drawn and readable before any interaction; a real tap returns to the gallery |
| `PTU-play-puzzle` P2 (ever-completed) | **pass** | tile `#003` reads Done |
| `PTU-mark-input` P1–P3 (tap fills, second tap clears, complement crosses) | **pass** | `pack-004`; replacement code untouched and working |

Capture: **all 20 checks `capture: PASS`, 0 failures**, final line `capture: RESULT pass (5 shots, 0 checks failed)`, exit 0 —
[`logs/capture.log`](logs/capture.log).

## Judged states (all images from this graphical run of this build)

| Path | What it shows |
|------|---------------|
| `screenshots/01-result-back-label-focused.png` | The defect state: C1 right after both morph stages, focused, never touched — "Back to gallery" drawn Ink on Paper |
| `screenshots/03-gallery-after-back.png` | Gallery after a real tap on C1: `#003` Done |
| `screenshots/04-puzzle-mark-fill.png` | `pack-004`: a real tap filled a clear cell |
| `screenshots/05-puzzle-mark-cleared.png` | The same cell after a second tap: cleared |
| `screenshots/06-puzzle-mark-cross.png` | Complement on a clear cell: crossed |

The images are kept in the wiki git tree at
[`playtest/issue-507/2026-11-04-accept-graphical/screenshots/`](playtest/issue-507/2026-11-04-accept-graphical/screenshots/)
(340 KB, five PNGs) because this mirror does not render image embeds. Logs:
[`logs/capture.log`](playtest/issue-507/2026-11-04-accept-graphical/logs/capture.log) (checks,
label pixels), [`logs/state-pack-003.json`](playtest/issue-507/2026-11-04-accept-graphical/logs/state-pack-003.json)
(`DBG.2` state dump).

## The defect check

`01` is the state the player sees on a touch device: the shell focuses C1 when the morph
ends, so C1 draws with `font_focus_color` without any interaction. The probe samples every
pixel of C1's label box: darkest drawn pixel `(0.1059, 0.1569, 0.2)` = `PAL.K1` Ink, fill
`(0.9569, 0.9686, 0.9725)` = Paper. Before PR #510 that focus color was the engine's
near-white default and the label was invisible on Paper.
