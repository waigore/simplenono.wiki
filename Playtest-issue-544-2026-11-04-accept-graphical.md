# Playtest — issue #544 (graphical acceptance, Android emulator)

- **Issue:** #544 Android system navigation chrome: lock whether the OS nav bar stays visible, then set the export presets (`type:task`)
- **Run id:** `2026-11-04-accept-graphical`
- **Build / session id:** `android-debug/401725fd37b6` — CI-built debug APK ([release](https://github.com/waigore/simplenono/releases/tag/android-debug/401725fd37b657b8590e743fc4e9f41e85cded12), PR [#568](https://github.com/waigore/simplenono/pull/568) head `401725f`), tree identical to `main@a8811a3` (`git diff` of the branch merged in favor of `main` leaves the trees equal), Godot 4.7.2.stable on APK (unattended run; `--session-id` could not be passed, `TEL.3` is the engine default)
- **Coverage mode:** `full` ([`coverage.md`](https://github.com/waigore/simplenono/blob/main/specs/playtest/coverage.md)) · graphical (**Android emulator**, AVD `Medium_Phone_API_36.1`, API 36.1, 1080×2400, gesture nav), APK `com.simplenono.debug`, fresh install (`adb install -r`)
- **In-repo manifest:** [`docs/playtest/evidence/issue-544/2026-11-04-accept-graphical/manifest.md`](https://github.com/waigore/simplenono/blob/main/docs/playtest/evidence/issue-544/2026-11-04-accept-graphical/manifest.md)

## Scope

The locked decision under #544: the Android OS status bar and navigation / gesture band stay
visible and outside the game surface, judged through `PTU-leave-resume` `S6` / `P4` on a real
Android platform (device or emulator), which is exactly what the verification record handed to
acceptance (`S6` / `P4` / `F4`).

## Results

| Story or protocol | Outcome |
|------------------|---------|
| `PTU-leave-resume` `S6` leave via the Android system navigation / gesture bar from an in-progress `UI-puzzle` attempt | **pass** — swipe-up gesture left the app to the launcher with the attempt running (`F9`-themed chrome: the app left on the gesture, not via an in-app control) |
| `P4` chrome visible and usable on `UI-puzzle`, `UI-gallery`, `UI-settings`, `UI-result` | **pass** — status bar and gesture pill visible and outside the game surface on all four screens; no screen covers them (`F4` never observed) |
| `P4` attempt still in progress on return | **pass** — cold relaunch shows `10×10 · #000` `In progress`; reopen (`UI-gallery.C1`) restores the filled cell `(3,3)` and elapsed resumes from the committed value (1:59, not 0) |
| `S6` landscape clause ("where the OS allows it, locked landscape") | **N/A** — the app is orientation-locked: `UI-settings` shows `Orientation Locked · no tilt · Portrait`, and forcing system `user_rotation` leaves the portrait frame unchanged |

## Judged states (wiki media)

| Screenshot | Judged state |
|------------|--------------|
| `01-gallery-chrome-visible` | `UI-gallery` with OS status bar and gesture pill, nothing overlapped |
| `02-puzzle-open-chrome` | `UI-puzzle` open (`#000`, elapsed 0:09), chrome visible |
| `03-before-leave-one-mark-chrome` | attempt in progress, cell `(3,3)` filled with the Fill tool, chrome visible |
| `04-home-after-gesture-leave` | launcher shown after the gesture-bar leave |
| `05-warm-restore-puzzle-ticking` | first relaunch restored the warm task into `UI-puzzle`, elapsed still counting (2:15) |
| `06-cold-relaunch-gallery-in-progress` | cold relaunch: gallery reads `In progress` on `#000` |
| `07-reopen-mark-restored` | after `UI-gallery.C1`: mark `(3,3)` restored, elapsed 1:59 resuming |
| `08-result-chrome-visible` | `UI-result` (`#000` solved), chrome visible |
| `09-settings-chrome-orientation-locked` | `UI-settings` shows chrome, and the locked-Portrait row |
| `10-final-gallery-completed` | `Completed 1 / 200`, `#000` `Done · Best 7:02` |

Logs: [`logs/logcat-judged-window.txt`](../2026-11-04-accept-graphical/logs/logcat-judged-window.txt) — Godot app lines plus `ActivityTaskManager` / launcher lines pinning the pause and resume beats of the gesture leave and both relaunches.
