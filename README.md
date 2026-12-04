# Jazz Guitar Practice Studio

A native Windows desktop practice studio (`WebView2` + Web Audio + real-time WASAPI DSP) built around the **Berklee / Jody Fisher / Randy Vincent Guide-Tone (`b7 → 3`)** jazz guitar methodology.

Designed for serious daily jazz guitar workouts across all **12 keys**, combining **Drop-3 & Pure Drop-2 voicings**, **in-position voice-led 7th arpeggios**, **Dorian / Mixolydian / Lydian `#4` modal phrasing**, **live trio improvisation**, a **Real-Time Guitar Audio Judge**, and a **Context-Aware AI Jazz Coach**.

---

## ⬇️ Download for Windows (No Python Required — v1.3.0)

Download and run directly on **Windows 10 / Windows 11 (64-bit)** from [**GitHub Releases (v1.3.0)**](https://github.com/antmen71/jazz-guitar-practice-studio/releases/tag/v1.3.0):

- 💿 **[JazzGuitarPracticeStudio_Setup_v1.3.0.exe](https://github.com/antmen71/jazz-guitar-practice-studio/releases/download/v1.3.0/JazzGuitarPracticeStudio_Setup_v1.3.0.exe)** — **Recommended Windows Installer** (creates Start Menu & optional Desktop shortcuts, English & Turkish setup wizard, clean uninstaller; stores user progress safely in `%LOCALAPPDATA%\JazzGuitarPracticeStudio`).
- 🚀 **[JazzGuitarPracticeStudio_Portable_v1.3.0_win64.exe](https://github.com/antmen71/jazz-guitar-practice-studio/releases/download/v1.3.0/JazzGuitarPracticeStudio_Portable_v1.3.0_win64.exe)** — **Single-File Portable `.exe`** (no installation, zero external `_internal` DLL folder, immune to Windows 10 `.zip` Mark-of-the-Web blocking; also available wrapped as **[JazzGuitarPracticeStudio_Portable_v1.3.0_win64.zip](https://github.com/antmen71/jazz-guitar-practice-studio/releases/download/v1.3.0/JazzGuitarPracticeStudio_Portable_v1.3.0_win64.zip)**).

### What's New in v1.3.0
- **Integrated Chromatic Guitar Tuner (`🎸 TUNER`):** Real-time YIN-FFT pitch & cents meter built directly inside the Auto-Judge panel.
- **Collapsible & Reorderable `9:16` Rack Panels:** All 7 main panels start collapsed by default with crisp borders and `▲`/`▼` reordering in `9:16` portrait mode.
- **1-Column `9:16` Roadmap Modal & Single-Line `NEXT BAR` Pill:** Clean vertical readability for OBS Reels/Shorts and portrait practice.
- **Deterministic Auto-Judge Key Advance:** Fixes late-reply boundary race conditions when modulating through the 12-Key Circle.

### What's New in v1.2.1
- **Dynamic Per-Chord Voicing & Inversion Readout:** Displays exact Drop structure (`Drop-2`, `Drop-3`, `5th-Str Dom9`, `6th-Str Dom13`), inversion (`Root Pos`, `2nd Inv`), low-to-high voice formula, and string set per bar on both the Fretboard badge and `BAR 1–4` cards.
- **Distinct Fretboard Maps Across All 4 Blocks & Gap-Free Scale Boxes:** Dedicated 4-note chord grips (`Block 1`), pure 4-note 7th arpeggios (`Block 2`), full 7-note contiguous modal boxes (`Block 3`), and enlarged Gold `3rd & 7th` Guide-Tone solo target rings (`Block 4`).
- **Auto-Judge Pro Upgrades:** **8-tick Latency Calibration** (`🔴 4-beat red prep countdown → 🟢 4-beat green muted strum`), **DAW / Cubase ASIO lock detection + `🔄 Reconnect`**, **Multi-Chorus Circle progress**, and **Strict Auto-Judge-Verified Graduation (`🏆`)**.
- **Built-In User Guide (`❓ Help (H)` & [HELP.md](HELP.md)):** Full in-app reference for `Neck:` zones (`Slide`, `Central Zone`, `Lower Comping Zone`), Drop-2 / Drop-3 rules, and DAW / ASIO audio setup.

---

## Key Features

- **8-Module Master Curriculum & 4 Daily Practice Blocks:**
  - **Block 1 (45m) — Jazz Voicings & Comping:** 6th-String Root Drop-3 (`6-4-3-2`), Middle 4-String Pure Drop-2 (`5-4-3-2`), Top 4-String Pure Drop-2 (`4-3-2-1`), and Single-Zone Cross-String Comping (`Four-to-the-Bar` & `Charleston` feels).
  - **Block 2 (60m) — Voice-Led 7th Arpeggios:** Continuous in-box `ii7 → V7 → IMaj7` arpeggio stitching via half-step `b7 → 3` Guide-Tone resolutions.
  - **Block 3 (45m) — Modes & Lydian (`#4`):** Flowing jazz eighth-note lines pairing Dorian, Mixolydian, and Lydian `#4` without position jumping.
  - **Block 4 (60m) — Jazz Trio Improvisation:** Real-time soloing over Walking Bass + Jazz Comping with highlighted `3rd` & `7th` Guide-Tone landing targets.
- **🎙️ Live Guitar Listener & Auto-Advance Judge (`WASAPI` Shared Mode):**
  - Listens to your real guitar input via your audio interface without exclusive driver locks.
  - Grades each 4-bar chorus using compressed-magnitude 12-bin harmonic chroma (polyphonic chords) and FFT-accelerated YIN pitch + pocket detection (arpeggios, modes, soloing).
  - **Hands-Free Progression:** Automatically logs Clean Reps (`1/3 → 2/3 → 3/3 → +5 BPM` up to graduation) and gates key changes (`Hold Key Until Clean`) around the Circle of 4ths/5ths.
  - Includes 4-beat muted-strum **Latency Calibration (`🎯 Calibrate`)**, **Zero-Penalty Rest Detection**, and instant **Last-Take Playback (`🔊 Replay Take`)**.
- **🔄 Continuous 12-Key Circle Engine:**
  - Practice in **Single Key Loop** or modulate seamlessly through the **Circle of 4ths**, **Circle of 5ths**, or **Random 12-Key Quiz** by choruses or minutes, with optional 1-bar transition breath & upcoming fret-box preview.
- **🤖 Context-Aware In-App AI Jazz Coach & Help Assistant:**
  - **Works Offline (No API Key Needed):** Answers questions about using every UI panel (`Auto-Judge`, `Calibrate`, `12-Key Circle`, `Shortcuts`, `Blocks`) as well as your live voicings, `b7 → 3` Guide Tones, and modal concepts.
  - **Strict Domain Scope (With API Key / Ollama):** When connected to **Google Gemini**, **OpenAI**, or **Local Ollama**, responses are strictly scoped to this application, guitar/audio setup, music theory, and jazz improvisation (politely declining off-topic requests).

---

## Hands-Free Keyboard Shortcuts

| Key | Action |
| :--- | :--- |
| `Space` | Start / Stop Backing & Drill |
| `J` | Toggle Live Guitar Auto-Judge (`ON / OFF`) |
| `C` | Switch Single Key Loop ↔ 12-Key Circle Loop |
| `N` | Skip to Next Key |
| `M` | Metronome Only (`2 & 4` Hi-Hat Jazz Feel) |
| `Enter` / `Backspace` | Log Clean Rep (`+1`) / Stumbled |
| `↑` / `↓` | Adjust Tempo `±5 BPM` |
| `Z` | Toggle Focus Box Zoom on Fretboard |
| `1` – `4` | Select Practice Block `1` – `4` |
| `R` | Open 8-Module Master Roadmap |
| `A` | Open AI Jazz Guitar Coach Drawer |
| `F11` | Toggle Fullscreen |

---

## Run or Build from Source (Developers)

```powershell
# Run from Python source
pip install -r requirements.txt
python app.py

# Build standalone EXE + Windows Setup.exe + Portable ZIP
powershell -ExecutionPolicy Bypass -File .\build_installer.ps1
```

---

## Privacy & Local Data
All personal practice progress (`progress.json`) and optional AI provider credentials (`ai_config.json`) are stored strictly on your local disk (`%LOCALAPPDATA%\JazzGuitarPracticeStudio\data` when installed) and excluded via `.gitignore`.
