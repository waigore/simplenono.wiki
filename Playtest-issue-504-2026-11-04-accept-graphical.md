# Playtest — issue #504 (graphical acceptance)

- **Issue:** #504 Mobile: locked orientation default portrait with durable toggle (`type:task`)
- **Run id:** `2026-11-04-accept-graphical`
- **Build / session id:** `main@9c322b5` (PR [#514](https://github.com/waigore/simplenono/pull/514) squash `9c322b5`), Godot 4.7.2.stable, session `issue-504-accept`
- **Coverage mode:** `full` ([`coverage.md`](https://github.com/waigore/simplenono/blob/main/specs/playtest/coverage.md)) · graphical (900×1200), Vulkan Forward+ on llvmpipe under Xvfb, Linux x86_64, fresh `user://` (isolated `HOME`)
- **In-repo manifest:** [`docs/playtest/evidence/issue-504/2026-11-04-accept-graphical/manifest.md`](https://github.com/waigore/simplenono/blob/main/docs/playtest/evidence/issue-504/2026-11-04-accept-graphical/manifest.md)

## Scope

#504 locks the mobile screen orientation and stores the choice durably. The running game
has **no** Settings orientation control — that is #511, after the `MC.settings-mobile` mockup
row is re-approved. The judged protocols are therefore the mobile lock alone:
`PTU-settings` S4 (a mobile build's framing), S5 (force-quit, relaunch, tilt), P3 is **not**
judged here because its control (`UI-settings.C4`) is not in this build, and P4 / F3.

## Results

| Story or protocol | Outcome | Note |
|-------------------|---------|------|
| `PTU-settings` S4 (`UI-settings.C4` absent) | **pass** | the mobile build opens Default in portrait; the control is not shipped here by design (#511) |
| `PTU-settings` S5 (force-quit, relaunch, tilt both ways) | **pass** | stored landscape and stored portrait are each restored and locked; a tilt of either way leaves the frame as it was |
| `PTU-settings` P3 | **not judged** | needs `C4`, which is #511's |
| `PTU-settings` P4 | **pass** | the stored orientation survives the relaunch and a tilt does not rotate it |
| `PTU-settings` F3 | **not triggered** | no rotation on a tilt, no lost choice |

Capture: **29 checks `capture: PASS`, 0 failures**, final line
`capture: RESULT pass (6 shots, 29 checks, 0 failed)`, exit 0 — [`logs/capture.log`](logs/capture.log).

## Judged states (all images from this graphical run of this build)

| Path | What it shows |
|------|---------------|
| `screenshots/01-cold-launch-portrait.png` | S4: cold launch with nothing stored — the gallery in the portrait framing, and the lock asked for portrait on that launch |
| `screenshots/02-relaunch-stored-landscape.png` | S5: the same screen on the relaunch that restored and locked the stored landscape |
| `screenshots/03-relaunch-stored-portrait.png` | S5: the relaunch that restored and locked the stored portrait (pixels identical to `01`, as the app draws the same gallery) |
| `screenshots/06-tilt-upright.png` | P4: after a tilt left and a tilt right, the frame is the same upright portrait app |

The two taken while the probe held the viewport turned (`04-tilt-left`, `05-tilt-right`
in `capture.log`) show a rotated viewport, not the display frame the player sees, so they are
not kept as judged states. The byte-identical comparison between the before and after frames
is in the log.

## How a desktop host judges a mobile lock

The lock is a platform call (`android:screenOrientation` /
`UISupportedInterfaceOrientations` from `display/window/handheld/orientation=1`). The probe
reads that setting from this build (`=1`, Portrait) and records the one
`DisplayServer.screen_set_orientation` call through the same seam the unit tests use. A phone
re-run of S5 would confirm the device path; this run proves the app asks for the right fixed
orientation on every launch path.
