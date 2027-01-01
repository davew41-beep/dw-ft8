# DW FT8 Changelog

## v0.0.3 BETA (2027-01-01)
- **Built-in Bottom Video Recorder Strip (`● REC VIDEO`)** — zero OBS needed, records **ONLY the `DW FT8` window** straight to YouTube-ready MP4 (auto **RTX NVENC** / `x264`).
- **Dark neon resolution pills:** `Native` | `1080p` | `720p` | `4K` (no standalone audio button — video-only strip keeps the UI clean).
- **`SaveFileDialog` picker:** choose the exact folder & filename every time (remembers your last folder; defaults to `{app}\recordings\`; temp mux files stay in that same folder, never `%TEMP%` or `%LocalAppData%`).
- **Embedded `ffmpeg.exe`** extracts to `{app}\tools\` beside the EXE on first record (never `%TEMP%`).
- **Linux x64 & Raspberry Pi (`arm64`) `● REC VIDEO` bar:** records the `DW FT8` browser tab using built-in `MediaRecorder` + `showSaveFilePicker` (zero `ffmpeg` install needed — you pick where to save).
- **Updated `DW FT8` spotlight on website** + automatic `F9` / startup update check.

## v0.0.2 BETA (2027-01-01)
- **New `HELP ▾` dropdown menu** right in the top bar (custom dark gold-bordered template, zero white gutter) with direct access to:
  - **Quick Start Guide (PDF)** — 6-page illustrated step-by-step guide with real annotated window-only screenshots (`①`–`⑤`).
  - **Connecting & Using Your Radio (PDF)** — 4-page illustrated radio setup guide including **AnyTone AT-6666 Pro + W2IHY iBox** wiring & menu cheat-sheet.
  - **Full User Manual (HTML)**, **Animated Video Wizard (3x)**, and **Live On-Screen Arrow Wizard**.
- Both PDF guides & HTML manual are **embedded directly inside `DW FT8.exe`** and extract to cleaner-proof `{app}\help\` beside the EXE (never `%TEMP%` or `%LocalAppData%`).
- **Top bar layout tightened** so every control (`CALL`, `GRID`, `FT8/FT4`, `DEMO BAND`, theme switcher, `ATC`, UTC clock, `VIDEO WIZ`, `WIZARD`, `LOGBOOK`, `AUDIO / RIG`, **`HELP ▾`**) fits cleanly with zero clipping.
- **New `Dir` (0–360° beam heading)** column next to `km` in `BAND ACTIVITY`.
- **Widened `Message` column (`168 px`)** so full messages like `CQ POTA <N0CALL> EN34` never truncate.
- **DX World Map label polish** — reserved home grid (`FN10`) label below the pin and clamped right-edge labels (`VK3ABC`) cleanly inside the border.
- **Included features from latest `v0.0.1` refresh:** Automatic Time Correction (`ATC`), `Snap 50/90Hz` + `Neon / Turbo / Amber` waterfall palettes, `CQ / CQ DX / CQ POTA / CQ SOTA / CQ IOTA` addendum dropdown, `1 Row/Stn` dedup + `Odds` column, duplicate-safe ADIF logging in `{app}\logbook\`.
- **All 3 platforms updated:** Windows x64 installer (`.zip`), Linux x64 (`.tar.gz`), and Raspberry Pi `arm64` (`.tar.gz`).

## v0.0.1 BETA (2026-12-31)
- Initial public beta release of **DW FT8** standalone Windows FT8/FT4 transceiver cockpit.
- Native x64 FT8/FT4 GFSK encoder & LDPC decoder (`dw_ft8_engine.dll`, MIT `ft8_lib`).
- Adaptive pitch-black waterfall (`200–3000 Hz`) with stacked clickable callsign pins & 1-click `AUTO SLOT`.
- Built-in dark vector DX World Map with great-circle arcs & anti-overlap labels.
- Backlit analog S-Meter with peak marker & glowing needle.
- 4 full-window faceplate themes: `DW Neon`, `Nixie Tube`, `Contest Rack`, `Crimson`.
- 45 radio profiles across Icom (native CI-V binary), Yaesu, Kenwood, Xiegu, Elecraft, FlexRadio, QRP Labs, (tr)uSDX, SunSDR2, VOX, and Rigctld TCP.
- 1-click `AUTO-DETECT RADIO`, friendly USB COM port names, `TEST CAT`, `TEST PTT (1s)`, and per-radio menu cheat-sheets.
- Built-in NTP UTC clock-drift meter + 15s / 7.5s cycle countdown bar.
- Built-in ADIF 3.1.4 Logbook with instant `B4` / `NEW GRID` / `IN QSO` alerts & `.adi` export.
- Self-driving `VIDEO WIZARD`, on-screen arrow `WIZARD`, and `DEMO BAND` simulator.
- Custom metallic `DW FT8` logo & 7-size `.ico`, `@Davew41` Venmo splash screen, and `F9` update check.
- Full standalone embedded HTML User Manual (`USER_MANUAL.html`).
