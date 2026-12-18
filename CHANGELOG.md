# Changelog
## [2.3.0] - 2026-12-17
### Added
* **Local-First Sync & `Last Synced:` Timestamp:** Tracked unsynced edits and last sync time in `localStorage` with a time-first `Last Synced:` display (`3:25 PM`, `3:25 PM, Yesterday`, or `3:25 PM, MM/DD/YYYY`).
* **Header `Not Synced` Indicator:** Added a glowing red dot + `Not Synced` badge to the left of the mute button on Workout and History tabs when local changes are unpushed (hidden on Settings).
* **Unsynced Tab-Close Warning:** Added a `beforeunload` leave prompt when unsynced local changes exist.

### Changed
* **Manual Push/Pull & Clean Auto-Pull:** Removed background auto-pushes so edits save immediately to `localStorage` and only upload on **Push to Cloud**, while opening the app auto-pulls only when no unsynced local edits are present.
* **Unified Status Dots, Neutral Buttons & History Note Triangle:**
* Replaced checkmarks and X's with glowing left-side dots and consistent Title Case labels (`Synced`, `Syncing...`, `Not Synced`, and `Local Only`).
* Removed green accent styling from **Push to Cloud** so both **Pull from Cloud** and **Push to Cloud** share identical neutral button styling.
* Separated mobile (stacked **Day + Triangle** over **Date**) and desktop (`Day Date Triangle` inline) history note triangle layouts.

### Fixed & Optimized
* **Removed Lease Lock System:** Deleted the 3-minute lease lock, view-only banner, takeover controls, renewal timers, and `lock` field from the Gist JSON payload.
* **Sync Timeout & Queue Cleanup:** Added a 10-second `AbortController` timeout to Gist requests and guaranteed `gistInFlight` / `isSyncing` resets in `finally`.
* **Workout Block Hover Flicker:** Switched the 4 exercise blocks (`R-Ext`, `R-Flex`, `L-Ext`, `L-Flex`) to targeted DOM updates instead of re-rendering `innerHTML` every timer tick.

## [2.2.1] - 2026-12-16
### Added
- **Stacked `50` / `BPM` Brand Mark:** Replaced the geometric `"50"` emblem in the PWA/home-screen icon and top-left header badge with a stacked `50` over smaller `BPM` mark independent of the UI accent theme.

### Changed
- **Full-Color `UI Accent` Swatches:** Replaced the labeled color-dot buttons in Settings with 5 solid, full-tile color swatches (`grid-cols-5`) featuring an active ring indicator across both desktop and mobile.
- **Mobile Layout & History Decluttering:**
  - Sized the History `+` and `-` week buttons as equal squares (`w-8 h-8`) on mobile so `Sun → Sat` / `Sat → Sun` fits cleanly beside them without clipping.
  - Stacked the date beneath the weekday on narrow screens and placed the `▸` / `▾` note indicator directly beside the weekday label (`Sun ▸` / `Sun ▾`).
  - Centered the `Set` label and `1/3` counter inside the top-right Workout box and tightened mobile card and table padding below `640px` while leaving desktop unchanged.
- **Exponential `0–10` Pain Color Scale:** Ramped colors rapidly across `0–5` (emerald through red for practical rehab tracking) and locked `6–10` into deepening crimson shades.
- **Functional vs. Accent Color Separation:** Locked active `UP` cues (`emerald`), `DOWN` cues (`blue`), `SESSION COMPLETE` indicators, and `Synced ✓` Gist status to fixed semantic colors independent of the selected UI accent preset.

### Fixed & Optimized
- **History `+` Week Button Hover Parity:** Matched `#btn-add-seq-week` to `#btn-undo-seq-week` with a dark neutral default surface and emerald tint/border on hover only.
- **Unified Workout Badge Shading:** Matched `#badge-muscle` (`EXTENSORS` / `FLEXORS`) text color (`text-zinc-200`) to `#badge-hand` (`RIGHT HAND`).
- **CSS Cleanup:** Removed unused `--accent-glow` and `--accent-glow-inner` custom properties after decoupling workout phase glows from the UI accent selector.

## [2.2.0] - 2026-12-15
### Added
- **Per-Day Notes:** Added an `"Add a note..."` auto-expanding field in History edit mode and a collapsible note toggle (`▸` / `▾`) after the date on days with notes, rendering a wrapped inset note block when expanded.
- **Pain Stepper Controls:** Replaced History pain dropdowns with up/down stepper arrows for morning/base pain and peak pain spikes, keeping `start → peak` display only when pain rises later in the day.
- **UI Accent Presets:** Added a `UI Accent` swatch selector in Settings (`Emerald`, `Cyan`, `Blue`, `Violet`, `Amber`) backed by CSS custom properties while keeping pain scores and the History `+` week button on fixed colors.
- **Gist Credential Lock:** Locked GitHub Gist ID and token inputs by default behind **Edit**, **Confirm**, and **Cancel** controls.

### Changed
- **Pain Buffer (`+15s`):** Updated the rest pain buffer button from `+30s` to `+15s`.
- **Workout Card & Icon Polish:** Unified Workout badge styling, refined card spacing, and replaced the PWA icon and header badge with a centered geometric `"50"` mark independent of the UI accent theme.
- **Always-On `Space` Shortcut:** Ensured `Space` on the Workout tab triggers the primary action button regardless of button or tab focus (excluding form inputs and selects).

### Fixed & Optimized
- **Color & Muted Consistency:** Assigned distinct colors across `0–10` pain scores (including each side of `start → peak`) and standardized muted text, placeholders, and `—` dashes.
- **Data & Sync Hardening:** Tightened schema, pain-pair, note, rest, and device-lease sanitization, prevented uncommitted Gist credential edits from leaking, and cleaned up redundant state/render paths.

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
