# Playtest — issue #511 (graphical acceptance)

- **Issue:** #511 Settings: mobile portrait↔landscape orientation control (`type:task`)
- **Run id:** `2026-11-04-accept-graphical`
- **Build / session id:** `main@51dfe86` (carries PR [#518](https://github.com/waigore/simplenono/pull/518) `5868833`), Godot 4.7.2.stable, session `issue-511-accept`
- **Coverage mode:** `full` ([`coverage.md`](https://github.com/waigore/simplenono/blob/main/specs/playtest/coverage.md)) · graphical (900×1200), Vulkan Forward+ on llvmpipe under Xvfb, Linux x86_64, fresh `user://` (isolated `HOME`)
- **In-repo manifest:** [`docs/playtest/evidence/issue-511/2026-11-04-accept-graphical/manifest.md`](https://github.com/waigore/simplenono/blob/main/docs/playtest/evidence/issue-511/2026-11-04-accept-graphical/manifest.md)

## Scope

`PTU-settings` (`specs/playtest/ux/settings.md`) judged against the built mobile
Settings screen: S1–S5, P1–P4, F1–F3. The orientation control (`UI-settings.C4`) is
driven end to end — gallery → settings → toggle → Back → re-open → C4 → force-quit →
relaunch → tilt both ways.

## Results

| Story / protocol | Outcome |
|------------------|---------|
| `PTU-settings` S1 / P1 / F1 | **pass** — gallery → settings → Back → gallery |
| `PTU-settings` S2 / P2 / F2 | **pass** — C1/C2 toggle, the change sticks on re-open |
| `PTU-settings` S4 / P3 / F3 | **pass** — C4 shows Portrait, activating shows Landscape, screen stays locked, stays on Settings |
| `PTU-settings` S5 / P4 / F3 | **pass** — relaunch restores the stored Landscape; a tilt both ways does not rotate it or lose it |

Capture: **40 checks `capture: PASS`, 0 `capture: FAIL`**, final line
`capture: RESULT pass (5 shots, 40 checks, 0 failed)`, exit 0 — [log](playtest/issue-511/2026-11-04-accept-graphical/logs/capture.log).

## Judged states (graphical run of this build)

| File | Protocol item | What it shows |
|------|---------------|---------------|
| [`screenshots/01-settings-mobile-default-portrait.png`](playtest/issue-511/2026-11-04-accept-graphical/screenshots/01-settings-mobile-default-portrait.png) | S1 / AC 2 | mobile Settings `R1`: Haptics **On**, Mute music **Off**, Orientation **Portrait** (hint "Locked · no tilt"), Back last | 
| [`screenshots/02-settings-haptics-toggled.png`](playtest/issue-511/2026-11-04-accept-graphical/screenshots/02-settings-haptics-toggled.png) | S2 / P2 | C1 toggled to **Off**, copy follows |
| [`screenshots/03-settings-c4-landscape.png`](playtest/issue-511/2026-11-04-accept-graphical/screenshots/03-settings-c4-landscape.png) | S4 / P3 / AC 3 | after C4: Orientation **Landscape**, still on Settings, no relaunch |
| [`screenshots/04-relaunch-stored-landscape-settings.png`](playtest/issue-511/2026-11-04-accept-graphical/screenshots/04-relaunch-stored-landscape-settings.png) | S5 / P4 | after force-quit + relaunch: C4 shows the restored **Landscape** |
| [`screenshots/05-relaunch-after-tilts-upright.png`](playtest/issue-511/2026-11-04-accept-graphical/screenshots/05-relaunch-after-tilts-upright.png) | P4 / F3 | after tilt left, tilt right, upright: identical upright frame |

## Notes

- **Display.** No monitor on this host; Xvfb (`xvfb-run`, 1000×1300×24) with Vulkan Forward+ on llvmpipe. The shipped `shell.tscn` ran at 900×1200 as on a phone; every shot is the display's real frame texture.
- **Mobile branch on a desktop host.** `OrientationLock.mobile` is forced on through the same seam the unit tests use, and `DisplayServer.screen_set_orientation` is recorded through `OrientationLock.platform_orientation`, so the probe observes the exact value the iOS/Android build asks for.
- **Device re-run.** A phone re-run of S5 would confirm the platform call end to end; this run proves the request on every path.
