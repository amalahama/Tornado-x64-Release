<p align="center">
  <img src="logo.png" alt="Tornado x64 Logo" width="180" />
</p>

# Tornado x64 Release

[![Release](https://img.shields.io/badge/Release-v0.1%20BETA-brightgreen.svg?style=for-the-badge)](https://github.com/amalahama/Tornado-x64-Release/releases)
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
* **Unlimited FPS & Jitter-Free Floating-Point Physics**:
  The simulation, attitude integration, cockpit instruments, and 3D world rendering run smoothly at your monitor's refresh rate with zero integer jitter while preserving original Tornado ballistics and gameplay parity.
* **Multi-Device HOTAS & Rudder Pedals Support**:
  Real DirectInput8 / SDL2 axis names across all connected controllers, sticks, throttles, and rudder pedals, configurable directly from the AMP Preferences menu.
* **Dual-Theater Support**:
  Supports both **Tornado (European Theater)** and **Operation Desert Storm**.
* **Authentic Audio**:
  Built-in Roland MT-32 MIDI music and SoundBlaster digital SFX support.

---

## Installation Instructions

> **Prerequisite**: You must own an original copy of **Tornado** / **Operation Desert Storm** (`TORNADO.CD` data directory).

1. Download **`Tornado-x64-v0.1-BETA.zip`** from the [Releases](https://github.com/amalahama/Tornado-x64-Release/releases) page (or via the **Releases** panel on the right).
2. Extract **`TORNADOx64.exe`**, **`SDL2.dll`**, **`libc++.dll`**, and **`libunwind.dll`** into the root folder of your Tornado installation (the folder containing `TORNADO.CD`, or alongside `FLIGHT` / `DESERT` / `AMP`).
3. Launch **`TORNADOx64.exe`**.
4. Open **Preferences** in the AMP menu to select your Control Device (`JOYSTICK` / `KEYBOARD`), Throttle Axis, Rudder Axis, and aspect ratio.

---

## Hi-Res Cockpit Panels Installation

This release also includes the **Hi-Res Cockpit Panels** (`EXTRAPAN.BT2`, `NAVIGPAN.BT2`, `PILOTPAN.BT2`) inside the `HIRES PANELS` folder of the `.zip` archive.

To install them:

1. Open the **`HIRES PANELS`** folder from the extracted `Tornado-x64-v0.1-BETA.zip` archive.
2. Copy **`EXTRAPAN.BT2`**, **`NAVIGPAN.BT2`**, and **`PILOTPAN.BT2`** into your **`TORNADO.CD\FLIGHT\`** folder, overwriting the existing files when prompted (make a backup of the originals first if desired).

### Credits
* **Hi-Res Cockpit Panels**: Created by **[Hiuuz](https://github.com/Hiuuz)** — thank you for your awesome work!

---

## Support & Donations

If you enjoy **Tornado x64** and would like to support ongoing development, bug fixes, and future releases, donations are greatly appreciated:

[![Donate with PayPal](https://img.shields.io/badge/Donate-PayPal-00457C.svg?style=for-the-badge&logo=paypal&logoColor=white)](https://paypal.me/amalahama)
