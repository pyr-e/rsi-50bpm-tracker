# RSI 50BPM Tracker

A lightweight single-file mobile-first workout timer and training log for 50 BPM wrist extensor and flexor conditioning (1.2s UP / 1.2s DOWN), with local persistence, optional GitHub Gist sync, and JSON backup/restore.
Based on 1HP protocol.

## Features

- **50 BPM Metronome & Rest Engine:** Audio-scheduled 50 BPM beats (`1.2s` UP / `1.2s` DOWN) with optional 3-beat prep, four sound presets (`Wood & Sine`, `Marimba`, `Soft Pulse`, `Drum & Knock`), pause/resume, `+30s` rest buffer, screen wake lock during active/rest states, and clock-anchored (`Date.now()`) rest countdowns.
- **Four Reorderable Blocks:** `R-Ext`, `R-Flex`, `L-Ext`, and `L-Flex` with drag-and-drop reordering, tap-to-jump or toggle completion, and 3 sets per block (`1–10 lb` weight and customizable rep ladder rungs).
- **Three-Tab Interface (`Workout`, `History`, `Settings`):** Swipe or tap between live workouts, expandable weekly training cards (`AM`, `PM`, `Set Rest`, and `Pain` with auto-settle to `Rest` on past unlogged days), and settings.
- **Sequential Week Controls:** Add sequential weeks with `+` (up to `104` extra weeks) and undo with `-` directly in **History**.
- **Volume & Mute Sync:** `0–100` volume slider (step `5`) with a green active fill and gain compression, paired with the header mute toggle (`0` mutes; unmuting from `0` steps to `5%`, while normal unmute restores the prior non-zero volume).
- **Cloud Sync & JSON Backup:** Optional GitHub Gist sync (`rsi-tracker-config.json`) with a 3-minute device lease lock and view-only takeover banner, plus full JSON export and import with overwrite confirmation.

## To-Do

- consistent titling
- gui customizability
- better sounds
- custom icon?

made with gemini
