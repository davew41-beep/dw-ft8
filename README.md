# DW FT8 v0.0.3 BETA — Standalone FT8 / FT4 Transceiver Cockpit

By **W3VAD** · Free Ham Radio Software · [dwvoiceboard.com](https://dwvoiceboard.com)

> **Binary Release Only** — download `DW_FT8_Setup_0.0.3.zip` (Windows), `DW-FT8-0.0.3-linux-x64.tar.gz` (Linux x64), or `DW-FT8-0.0.3-raspberry-pi-arm64.tar.gz` (Raspberry Pi) from [Releases](https://github.com/davew41-beep/dw-ft8/releases/latest). Everything is self-contained — zero external installs, zero Python, zero WSJT-X/GridTracker/Flrig required.

![DW FT8 Splash](screenshots/splash-v001.png)
![DW FT8 Main Cockpit — DW Neon](screenshots/main-neon-v001.png)
![DW FT8 Main Cockpit — Nixie Tube](screenshots/main-nixie-v001.png)
![DW FT8 Video Wizard](screenshots/video-wizard-v001.png)
![DW FT8 Interactive Wizard](screenshots/wizard-v001.png)
![DW FT8 Audio & Rig Setup](screenshots/rig-setup-v001.png)

## Features
- **Native FT8 & FT4 LDPC Encoder/Decoder** (`dw_ft8_engine.dll` built on MIT `ft8_lib`)
- **Live Adaptive Waterfall (200–3000 Hz)** with stacked clickable callsign pins & 1-click **`AUTO SLOT`**
- **Built-in Live DX World Map** with great-circle arcs & anti-overlap pins
- **Backlit Analog S-Meter** sweeping live with incoming RX signal level
- **4 Full-Window Faceplate Themes:** `DW Neon` · `Nixie Tube` · `Contest Rack` · `Crimson`
- **45 Built-in Radio Profiles + Native Icom CI-V Binary** (`IC-7300`, `IC-7610`, `IC-705`, `IC-9700`, `FT-DX10`, `FT-710`, `FT-991A`, `TS-590`, `Xiegu G90/X6100`, `Elecraft K3/K4`, `FlexRadio`, `QMX/QDX`, `VOX`, `Rigctld TCP`)
- **1-Click `AUTO-DETECT RADIO`**, **`TEST CAT`**, **`TEST PTT (1s)`**, and **Front-Panel Menu Cheat-Sheets**
- **Built-in NTP UTC Clock-Drift Meter** (green `< ±500 ms` / amber / red)
- **Built-in ADIF 3.1.4 Logbook** with `B4` / `NEW GRID` / `IN QSO` tracking & 1-click `.adi` export
- **Self-Driving `VIDEO WIZARD` + On-Screen Arrow `WIZARD` + Built-in `DEMO BAND`** (works with zero antenna!)
- **Auto-Update Check:** silent check on startup + press **`F9`** anytime
- **Built-in Window-Only `● REC VIDEO` Bar** (`Native` / `1080p` / `720p` / `4K`, auto RTX NVENC / `x264`, pick where to save via Save dialog — zero OBS needed; Linux/Pi uses browser `MediaRecorder`)
- **Built-in `HELP ▾` Menu with 2 Illustrated PDF Guides** (`Quick Start Guide.pdf` + `Connecting & Using Your Radio.pdf`) embedded inside the EXE (`{app}\help\`, never `%TEMP%`)
- **Full Embedded HTML User Manual** included inside the installer (`USER_MANUAL.html`)

## Support
Free ham radio software by **W3VAD**. Tip the shack on Venmo: **[@Davew41](https://account.venmo.com/u/Davew41)**
