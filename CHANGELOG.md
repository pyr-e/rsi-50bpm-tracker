# Changelog

## [2.1.0] - 2026-12-13

### Added
- **History Day-Order Toggle:** Added a `Sun → Sat` / `Sat → Sun` display-order pill in the Training Log toolbar (placed between `-` and `Export JSON`) to flip top-to-bottom daily row ordering inside week cards without altering the underlying `YYYY-MM-DD` history schema. Persisted in `localStorage` and GitHub Gist sync (`historyDayOrder`).
- **Metronome Sound Preset:** Added a fifth synthesized Web Audio preset (`Metronome`) in Settings featuring a crisp mechanical tick pitched higher on `UP` and lower on `DOWN`.

### Changed
- **Consistent Titling:** Standardized the app title across the header, browser `<title>`, and PWA web manifest metadata to `RSI 50BPM Tracker`.
- **Standardized GUI Coloring:** Unified styling across utility buttons (`Export JSON`, `Import JSON`, `Pull from Cloud`, modal controls) and replaced unnecessary green/sky accents on logged History rep counts and exercise muscle badges with consistent neutral zinc styling.

### Fixed & Optimized
- Simplified redundant `soundEnabled` schema normalization logic and removed duplicate startup zero-volume checks.
- Guarded GitHub Gist credential inputs against overwriting active user input during background sync re-renders.

## [2.0.0] - 2026-12-12

### Major Features
- **Three-Tab Layout:** Split the app into dedicated **Workout**, **History**, and **Settings** tabs with tap and horizontal swipe navigation.
- **In-App Weekly Training Log:** Replaced the `#rsi-check-in` Discord webhook/formatter workflow with expandable weekly cards tracking `AM`, `PM`, `Set Rest`, and `Pain` (`/10`), including automatic `Rest` settling for past unlogged days and inline week editing.
- **Sequential Week Controls (`0–104` Extra Weeks):** Added `+` to add the next sequential week and `-` to undo added weeks (capped at `104` extra weeks), removing the manual week modal and offset/collision logic.
- **Two-Device Lease Locking & Coalesced Gist Sync:** Added a 3-minute device lease lock with a view-only banner and **Take Over** button, automatic lease renewal, and coalesced GitHub Gist requests.
- **JSON Export & Import:** Added full backup export and JSON import with a confirmation modal and an **Export Backup First** option.

### Minor Features & Improvements
- **Volume Slider & Mute Sync:** Added a `0–100` (step `5`) volume slider with a green left-of-thumb fill, Web Audio dynamics compression, and mute/unmute restoration (`5%` when unmuting from `0`, or previous non-zero volume after a manual mute).
- **Drift-Proof Rest Timer:** Anchored rest countdowns to a target timestamp (`Date.now()`) and snapshotted exact remaining seconds on pause.
- **Delegated History Events:** Moved history week toggle, edit, rest-step, and select handlers onto a single delegated container listener.

## [1.0.0]
- Initial single-file 50 BPM wrist curl tracker with 4 exercise blocks, Web Audio metronome presets, editable rep ladder rungs, `#rsi-check-in` formatter/Discord webhook support, and `localStorage` settings persistence.
