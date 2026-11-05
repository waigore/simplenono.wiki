# Playtest evidence — issue #623 (acceptance, main menu entry, gallery back, exit, stamp)

- **Issue:** #623 Main menu screen UI: entry, gallery back, exit, version stamp
- **Run:** `2026-11-05-accept-graphical`
- **Build:** `main` at `7d69040` (deliverable, PR #636; `game/` unchanged after it)
- **Session:** `issue-623-accept`, Godot 4.7.2, desktop 1280×800 and mobile 390×844, Xvfb/llvmpipe, fresh `user://`
- **Coverage mode:** `full` · graphical
- **Verdict:** **pass** — `capture: RESULT pass (10 shots, 0 checks failed)`, 55 `capture: PASS` checks

In-repo manifest: [`docs/playtest/evidence/issue-623/2026-11-05-accept-graphical/manifest.md`](https://github.com/waigore/simplenono/blob/main/docs/playtest/evidence/issue-623/2026-11-05-accept-graphical/manifest.md) · notes: [`notes.md`](https://github.com/waigore/simplenono/blob/main/docs/playtest/evidence/issue-623/2026-11-05-accept-graphical/notes.md)

## Results

| Protocol / item | Outcome |
|-----------------|---------|
| `PTU-menu` S1 / P1 — cold launch on desktop | pass — `UI-menu` is the first screen, not the gallery |
| `PTU-menu` S1 / P6 — stamp | pass — `v0.1.0 · 7d69040` bottom-left, muted `DIM`, both values non-empty |
| `PTU-menu` S2 / P2 — Puzzles then gallery Back | pass — C1 opens `UI-gallery`; C4 reads Back to main menu and returns to `UI-menu` |
| `PTU-menu` S3 / P3 — Settings then Back | pass — C2 opens `UI-settings`; Back returns to the menu that opened it |
| `PTU-menu` S4 / P4 — Exit | pass — C3 is drawn on desktop and quits the app |
| `PTU-menu` S5 / P5 — mobile framing | pass — Puzzles and Settings drawn, no Exit, C3 cannot activate |
| `PTU-menu` S6 / P3 — mobile Settings then Back | pass — Back returns to `UI-menu` |
| AC — gallery Settings still works | pass — gallery Settings opens settings; Back returns to the gallery |
| AC / `NAV.N2` — interrupted resume | pass — a seeded in-progress record boots on the gallery |

The mobile leg uses the screen's own `mobile` seam on this desktop host; the same
desktop-only Exit branch is covered by GUT `test_exit_is_desktop_only`.

## Media

| Path | Content |
|------|---------|
| [`screenshots/01-menu-desktop.png`](screenshots/01-menu-desktop.png) | cold launch: title, Puzzles, Settings, Exit, bottom-left stamp |
| [`screenshots/02-gallery-back-to-menu.png`](screenshots/02-gallery-back-to-menu.png) | gallery header with Back to main menu |
| [`screenshots/03-menu-after-gallery-back.png`](screenshots/03-menu-after-gallery-back.png) | menu after C4 |
| [`screenshots/04-settings-from-menu.png`](screenshots/04-settings-from-menu.png) | settings opened from the menu |
| [`screenshots/05-menu-after-settings-back.png`](screenshots/05-menu-after-settings-back.png) | menu after settings Back |
| [`screenshots/06-gallery-settings-back.png`](screenshots/06-gallery-settings-back.png) | gallery after its own settings Back |
| [`screenshots/07-menu-mobile.png`](screenshots/07-menu-mobile.png) | mobile framing: Puzzles and Settings, no Exit, stamp |
| [`screenshots/08-settings-mobile-from-menu.png`](screenshots/08-settings-mobile-from-menu.png) | mobile settings opened from the menu |
| [`screenshots/09-menu-mobile-after-back.png`](screenshots/09-menu-mobile-after-back.png) | mobile menu after settings Back |
| [`screenshots/10-resume-gallery.png`](screenshots/10-resume-gallery.png) | interrupted session resumes on the gallery |
| [`logs/capture.log`](logs/capture.log) | capture console, `RESULT pass` |
