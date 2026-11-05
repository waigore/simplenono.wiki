# Playtest — issue #640 — 2026-11-05-accept-graphical

- **Issue:** [#640](https://github.com/waigore/simplenono/issues/640)
- **Build:** `main@cfed28ea` (PR #656)
- **Coverage:** `full` · graphical · `PTU-gallery-layout` + R2 fling coast
- **In-repo:** `docs/playtest/evidence/issue-640/2026-11-05-accept-graphical/` (`manifest.md`, `notes.md`)

## Results

Portrait and landscape both `capture: RESULT pass`. R2 fling coasted ~905 px past the engine-default ceiling of 405 px (friction 400). `PTU-gallery-layout` P1–P6 pass at both viewports; P5 drag-from-tile scrolls without opening.

## Screenshots

- [01-portrait-first](playtest/issue-640/2026-11-05-accept-graphical/screenshots/01-portrait-first.png)
- [02-portrait-scrolled](playtest/issue-640/2026-11-05-accept-graphical/screenshots/02-portrait-scrolled.png)
- [01-landscape-first](playtest/issue-640/2026-11-05-accept-graphical/screenshots/01-landscape-first.png)
- [02-landscape-scrolled](playtest/issue-640/2026-11-05-accept-graphical/screenshots/02-landscape-scrolled.png)

## Logs

- [capture-portrait.log](playtest/issue-640/2026-11-05-accept-graphical/logs/capture-portrait.log)
- [capture-landscape.log](playtest/issue-640/2026-11-05-accept-graphical/logs/capture-landscape.log)
- [state-attempt.json](playtest/issue-640/2026-11-05-accept-graphical/logs/state-attempt.json)
