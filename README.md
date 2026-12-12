<p align="center">
  <img src="logo.png" alt="Tornado x64 Logo" width="180" />
</p>

# Tornado x64 Release

[![Release](https://img.shields.io/badge/Release-v0.4%20BETA-brightgreen.svg?style=for-the-badge)](https://github.com/amalahama/Tornado-x64-Release/releases)
[![Platform](https://img.shields.io/badge/Platform-Windows%20x64%20Native-blue.svg?style=for-the-badge)](https://github.com/amalahama/Tornado-x64-Release)
[![Frame Rate](https://img.shields.io/badge/Frame%20Rate-Unlimited%20FPS-green.svg?style=for-the-badge)](https://github.com/amalahama/Tornado-x64-Release)
[![Donate with PayPal](https://img.shields.io/badge/Donate-PayPal-00457C.svg?style=for-the-badge&logo=paypal&logoColor=white)](https://paypal.me/amalahama)

Welcome to the official public release repository for **Tornado x64**, a native 64-bit Windows port of **Digital Integration's Tornado & Operation Desert Storm** (SVGA Tornado).

**Tornado x64** runs natively on modern 64-bit Windows via SDL2—no DOSBox required—featuring a continuous floating-point flight model with **unlimited FPS** rendering, full **HOTAS / Rudder Pedals** multi-device support with real hardware axis names, Roland MT-32 / SoundBlaster audio emulation, and full compatibility with both the **European** and **Operation Desert Storm** theaters.

---

## Screenshots

<p align="center">
  <img src="SCREENSHOTS/Screenshot1.png" alt="Tornado x64 Screenshot 1" width="49%" />
  <img src="SCREENSHOTS/Screenshot2.jpg" alt="Tornado x64 Screenshot 2" width="49%" />
</p>
<p align="center">
  <img src="SCREENSHOTS/Screenshot3.jpg" alt="Tornado x64 Screenshot 3" width="49%" />
  <img src="SCREENSHOTS/Screenshot4.jpg" alt="Tornado x64 Screenshot 4" width="49%" />
</p>
<p align="center">
  <img src="SCREENSHOTS/Screenshot5.png" alt="Tornado x64 Screenshot 5" width="98%" />
</p>

---

## Key Features

* **Native 64-bit Windows Executable (`TORNADOx64.exe`)**:
  Runs directly on modern Windows systems using SDL2 without requiring DOSBox.
* **Dual Flight Models — Legacy & 6-DoF AFM (`afm_config.json`)**:
  Switch directly in AMP **Preferences** between Tornado's original **Legacy** flight model and the new **AFM** (6-DoF rigid-body aerodynamics with dynamic stores/fuel mass & inertia, wing sweep & flaps, PID autopilots, atmospheric wind/turbulence, and a true HUD Flight Path Marker), fully tunable via external `afm_config.json`.
* **Unlimited FPS & Jitter-Free Floating-Point Physics**:
  The simulation, attitude integration, cockpit instruments, and 3D world rendering run smoothly at your monitor's refresh rate with zero integer jitter while preserving original Tornado ballistics and gameplay parity.
* **Multi-Device HOTAS, Buttons, POV Hat & Rudder Pedals Support**:
  Real DirectInput8 / SDL2 axis names across all connected controllers, sticks, throttles, and rudder pedals, with automatic SDL2 support for primary/secondary buttons (fire, A2A weapons, airbrakes/reversers, maneuver flaps) and 4-way POV coolie hat view switching.
* **Universal Cockpit `.BT2` Compatibility**:
  Automatically scales cockpit panel sprites whether using original Tornado Gold (320×200), SVGA Tornado (800×600), or Hiuuz's Hi-Res Cockpit Panels.
* **Dual-Theater Support**:
  Supports both **Tornado (European Theater)** and **Operation Desert Storm**.
* **Authentic SoundBlaster & Roland MT-32 Audio**:
  Locked SoundBlaster digital SFX + loop-smoothed engine audio, pre-recorded real OPL2/AdLib WAV effects, and clean lossless CM-32L/MT-32 music tracks unpacked automatically on first launch.

---

## What's New in v0.4 BETA

* **AFM Rudder Polarity Parity (Ground & Air)**:
  * Fixed the inverted rudder deflection polarity in AFM airborne flight laws so pressing right rudder yaws right consistently both on the runway (nosewheel steering) and in the air, matching Legacy `MODEL.ASM`.
* **Pilot Cockpit Top View (`Home` / Coolie Hat Up)**:
  * Restored the Pilot cockpit overhead look-up view (`VIEW_LOOKUP` / `PANEL_LOOKUP` with `ROTATE_VIEW_UP` and `FRAMEPAN.BT2` canopy framing).
  * Matches lateral glance views (`End` / `PgDn`): holding `Home` (or Coolie Hat Up) while in Pilot view displays the overhead view for as long as held and snaps cleanly back to Pilot view on release, including full widescreen Landscape bottom-strip support.
* **ILS Approach Middle Marker Audio (`MorseDashSound` / `MorseDotSound`)**:
  * Fixed `UpdateAppProg()` so crossing the ILS middle marker (`3,000–4,000 ft` before touchdown) plays the authentic dash-dot Morse tone in sync with the flashing cockpit approach progress indicator lamp.
* **AMP Preferences `Panel Lighting` (`Red` / `Green`) Persistence**:
  * Fixed `NormalizeAndSyncTornadoCfg()` and `DosMachine::SyncAmpPrefsToRam()` overwriting `TORNADO.CFG` byte offset `+0x16` (AMP's `Panel Lighting` Red/Green setting) when saving joystick/rudder preferences, so `Red` / `Green` saved via `Save Preferences` persists properly across restarts.

## Previously in v0.3 BETA

* **Encapsulated 6-DoF Advanced Flight Model (AFM) & Preferences Switch**:
  * Added a **Flight Model** selector row in the AMP **Preferences** screen (`Legacy` / `AFM`, stored as `FLIGHT_MODEL=` in `CONTROLS.INI`, plus CLI flags `--afm`, `--legacy-fm`, `--flight-model`).
  * Externalized all aerodynamic tables, sweep/flaps coefficients, stores/hardpoints, autopilot PID gains, ILS guidance, and wind parameters in **`afm_config.json`**.
* **Dynamic Stores, Fuel Gauge, Wing Sweep & Flaps**:
  * Reads mission weapons/stores and fuel load across Tornado's 16 hardpoint slots, dynamically updating mass, inertias, and zero-lift drag (`CD0`) on weapon release, jettison, and fuel burn, while driving the cockpit fuel gauge indicator.
  * Models wing sweep (`0°`, `45°`, `67°`) and flaps across the full speed and altitude envelope.
* **Realistic HUD Flight Path Marker (FPM) & Boresight**:
  * Displays true aerodynamic angle of attack (`alpha`) and sideslip/crosswind drift (`beta`) on the HUD FPM in AFM mode, plus a fixed aircraft boresight cross at the HUD datum.
* **Full PID Autopilot Suite & ALT Readout Alignment**:
  * Implements PID-controlled `ALT_ACQUIRE`, `ALT_TF` (Terrain Following), `HDG_ACQUIRE`, `AUTO_TRACK`, `AUTO_THROT`, and coupled `AUTO_APPROACH` (ILS glideslope + localizer), tuned to prevent altitude/TF pitch overshoot oscillations.
* **Full-Envelope Atmospheric Wind, Turbulence & Crosswind ILS**:
  * Active atmospheric wind across `0 .. Mach 2` (without Legacy's 227 kt fade-out cutoff), including gusts, directional veer, boundary-layer shear below 300 ft AGL, vertical gust turbulence, and ILS localizer crosswind crab integration.

## Previously in v0.2 BETA

* **Audio & Music Overhaul**:
  * Locked SoundBlaster + Roland MT-32 audio path across all installations (independent of prior `TORNADO.CFG` / `SOUND.INF` state).
  * Restored digitized SoundBlaster cockpit/cannon/engine WAV effects with crossfaded seamless jet engine loops (eliminating periodic loop clicks/pops).
  * Replaced synthesized AdLib effects with digitized real OPL2 (`ADLIB.BIN`) WAV recordings, and replaced distorted MIDI synth playback with clean lossless CM-32L/MT-32 hardware-ROM tracks (`mt32_trk_01..19.dpcm`).
* **External `assets_bundle.zlib`**:
  * Removed the embedded bundle from `TORNADOx64.exe` and shipped `assets_bundle.zlib` externally alongside the executable.
  * On first launch, `TORNADOx64.exe` searches for `assets_bundle.zlib` in the installation folder; if missing, it displays an error and exits cleanly, and if present, decompresses scenery and all audio assets into `RESOURCES\audio\` / `TORNADO.CD\ASSETSx64\`.
* **Joystick Buttons, POV Hat & Autopilot Parity**:
  * Full SDL2 support for joystick buttons 1–4 (trigger/fire, air-to-air weapon cycle, airbrakes/thrust reversers, maneuver flaps) and POV/coolie hat view switching (fixed edge-latch wiping when rudder pedals axis is mapped, and forced full SDL joystick capability flags).
  * Verified SVGA Tornado (`MODEL.ASM`) autopilot keyboard-vs-joystick behavior (`ALT_ACQUIRE`, `ALT_TF`, `HDG_ACQUIRE`, `AUTO_THROT`).
* **Graphics, Views & Controls Fixes**:
  * Robust `.BT2` cockpit panel scaling across Tornado Gold, SVGA Tornado, and Hiuuz Hi-Res cockpit sets.
  * Fixed cannon tracer rendering parity with SVGA Tornado.
  * Fixed side/interior cockpit camera views (`End` / `PgDn` / `Shift+End` / `Shift+PgDn` / POV Hat) so `RotateView()` rotates the 3D view matrix and horizon pitch/roll instead of facing forward.
  * Fixed `P` pause toggle so pressing `P` again cleanly unpauses.

---

## Installation Instructions

> **Prerequisite**: You must own an original copy of **Tornado** / **Operation Desert Storm** (`GO.BAT` + `TORNADO.CD` data directory).
>
> **IMPORTANT**: **All extracted files must be placed in the exact same folder where `GO.BAT` is located.**

1. Download **`Tornado-x64-v0.4-BETA.zip`** from the [Releases](https://github.com/amalahama/Tornado-x64-Release/releases) page (or via the **Releases** panel on the right).
2. Extract **`TORNADOx64.exe`**, **`afm_config.json`**, **`assets_bundle.zlib`**, **`SDL2.dll`**, **`libc++.dll`**, and **`libunwind.dll`** directly into the **same folder where `GO.BAT` is located** (the root folder of your Tornado installation containing `GO.BAT` and `TORNADO.CD`).
   * *Note:* **`assets_bundle.zlib`** must sit right next to **`TORNADOx64.exe`** (in the `GO.BAT` folder). On first execution, `TORNADOx64.exe` unpacks it and extracts all decompressed scenery and audio files into `RESOURCES\audio\` (under `TORNADO.CD\ASSETSx64\`). If `assets_bundle.zlib` is missing on first launch, the game will show an error and close.
   * *Note:* **`afm_config.json`** provides external aerodynamic, stores, PID autopilot, and wind tables for the **AFM** flight model.
3. Launch **`TORNADOx64.exe`** from that folder.
4. Open **Preferences** in the AMP menu to select your **Flight Model** (`Legacy` / `AFM`), Control Device (`JOYSTICK` / `KEYBOARD`), Throttle Axis, Rudder Axis, and aspect ratio (`4:3` / `LANDSCAPE`). Joystick buttons and POV hat are handled automatically through SDL2.

---

## Hi-Res Cockpit Panels Installation

This release also includes the **Hi-Res Cockpit Panels** (`EXTRAPAN.BT2`, `NAVIGPAN.BT2`, `PILOTPAN.BT2`) inside the `HIRES PANELS` folder of the `.zip` archive.

To install them:

1. Open the **`HIRES PANELS`** folder from the extracted `Tornado-x64-v0.4-BETA.zip` archive.
2. Copy **`EXTRAPAN.BT2`**, **`NAVIGPAN.BT2`**, and **`PILOTPAN.BT2`** into your **`TORNADO.CD\FLIGHT\`** folder (inside the same Tornado root folder as `GO.BAT`), overwriting the existing files when prompted (make a backup of the originals first if desired).

### Credits
* **Hi-Res Cockpit Panels**: Created by **[Hiuuz](https://github.com/Hiuuz)** — thank you for your awesome work!

---

## Support & Donations

If you enjoy **Tornado x64** and would like to support ongoing development, bug fixes, and future releases, donations are greatly appreciated:

[![Donate with PayPal](https://img.shields.io/badge/Donate-PayPal-00457C.svg?style=for-the-badge&logo=paypal&logoColor=white)](https://paypal.me/amalahama)
