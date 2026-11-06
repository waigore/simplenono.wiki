# Playtest evidence — issue #651 — 2026-11-06-accept-graphical

- **Issue:** #651 Hint settings: persisted toggles for all hint types
- **Build / session id:** `main@6a47af8` · session `issue-651-accept`
- **Coverage mode:** `full` · graphical, 390×844 and 1280×800 Xvfb on Linux x86_64, Godot 4.7.2, fresh `user://`
- **In-repo run folder:** `docs/playtest/evidence/issue-651/2026-11-06-accept-graphical/manifest.md`

## Results

| Story or protocol | Outcome | Note |
|-------------------|---------|------|
| `PTU-settings` S1 / P1 | **pass** | cold start on `UI-menu`; C1 reaches `UI-gallery`; gallery C3 opens `UI-settings`; C3 Back returns to the gallery |
| `PTU-settings` S2 / P2 | **pass** | C1 flips haptics Off; C5 flips the single-line assist On and the store holds it |
| `PTU-settings` S3 / P2 | **pass** | Back → reopen shows the values stuck; a fresh process on the same `user://` still shows single-line On |
| `PTU-settings` S6 / P5 | **pass** | a fresh attempt is hint-free eligible; enabling C6 while paused into settings voids it, and the void survives Back to the puzzle |
| `US1.8` | **pass** | the three hint-assist toggles persist and prove C5–C7 |
| `MC.settings-mobile` / `MC.settings-desktop` | **pass** | labels, hint lines, default-off values, and row order C1, C2, C5–C7, C3 match; C4 is absent on this desktop build |

Capture: `capture: RESULT pass` on every phase, exit 0 —
[`logs/probe-first.log`](playtest/issue-651/2026-11-06-accept-graphical/logs/probe-first.log),
[`logs/probe-relaunch.log`](playtest/issue-651/2026-11-06-accept-graphical/logs/probe-relaunch.log),
[`logs/probe-void.log`](playtest/issue-651/2026-11-06-accept-graphical/logs/probe-void.log),
[`logs/probe-desktop.log`](playtest/issue-651/2026-11-06-accept-graphical/logs/probe-desktop.log).

`PTU-settings` S4–S5 / P3–P4 are mobile-device steps (situational tool: a phone or
tablet). This run is a desktop build, where C4 is absent by spec, so those steps are
out of scope here — the same treatment as the #95 settings acceptance run.

## Judged states (graphical run of this build)

| Screenshot | What it shows |
|------------|---------------|
| [01-settings-default](playtest/issue-651/2026-11-06-accept-graphical/screenshots/01-settings-default.png) | 390×844: C1 On, C2 Off, C5–C7 Off, C3 Back; C4 absent (desktop build) |
| [02-settings-after-toggle](playtest/issue-651/2026-11-06-accept-graphical/screenshots/02-settings-after-toggle.png) | 390×844: haptics Off, single-line hint On |
| [03-settings-reopened](playtest/issue-651/2026-11-06-accept-graphical/screenshots/03-settings-reopened.png) | 390×844: after Back and reopen, the values stuck |
| [04-settings-after-relaunch](playtest/issue-651/2026-11-06-accept-graphical/screenshots/04-settings-after-relaunch.png) | 390×844: fresh process, single-line still On (durable) |
| [05-settings-paused-with-enable](playtest/issue-651/2026-11-06-accept-graphical/screenshots/05-settings-paused-with-enable.png) | 390×844: puzzle paused into settings, multi-line turned On |
| [06-puzzle-after-enable](playtest/issue-651/2026-11-06-accept-graphical/screenshots/06-puzzle-after-enable.png) | 390×844: Back resumes the puzzle with the attempt voided for hint-free |
| [desktop-01-settings-default](playtest/issue-651/2026-11-06-accept-graphical/screenshots/desktop-01-settings-default.png) | 1280×800: the desktop control set, C4 absent |
| [desktop-02-settings-after-toggle](playtest/issue-651/2026-11-06-accept-graphical/screenshots/desktop-02-settings-after-toggle.png) | 1280×800: line-fillable hint On |

## Logs

- [`logs/probe-first.log`](playtest/issue-651/2026-11-06-accept-graphical/logs/probe-first.log) — S1–S3 console (PASS/FAIL).
- [`logs/probe-relaunch.log`](playtest/issue-651/2026-11-06-accept-graphical/logs/probe-relaunch.log) — the relaunch persistence check.
- [`logs/probe-void.log`](playtest/issue-651/2026-11-06-accept-graphical/logs/probe-void.log) — S6 / P5 void path.
- [`logs/probe-desktop.log`](playtest/issue-651/2026-11-06-accept-graphical/logs/probe-desktop.log) — 1280×800 console.
- [`logs/state-pack-000.json`](playtest/issue-651/2026-11-06-accept-graphical/logs/state-pack-000.json) — `DBG.2` state dump (S6).
- [`logs/state-attempt.json`](playtest/issue-651/2026-11-06-accept-graphical/logs/state-attempt.json) — `DBG.2` attempt dump.
