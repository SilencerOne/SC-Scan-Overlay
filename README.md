# SC Scan Overlay: Star Citizen Pilot & RSI Profile HUD

![Star Citizen](https://img.shields.io/badge/Star%20Citizen-Live%204.x%20%2F%205.0-00d2ff?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-Windows%20%26%20Linux-informational?style=flat-square)
![License](https://img.shields.io/badge/License-Freeware-gold?style=flat-square)
![Easy Anti-Cheat](https://img.shields.io/badge/Easy%20Anti--Cheat-100%25%20External-brightgreen?style=flat-square)
[![Latest Release](https://img.shields.io/github/v/release/SilencerOne/SC-Scan-Overlay?style=flat-square)](https://github.com/SilencerOne/SC-Scan-Overlay/releases)

**SC Scan Overlay** is a lightweight desktop HUD for **Star Citizen** on Windows and Linux. Target or ping a ship in the verse and see the pilot's public **Roberts Space Industries (RSI) Citizen Profile** right on your screen without alt tabbing out of the cockpit.

## Pilot Intel in Seconds

Lock a target in **Star Citizen** (Borderless Windowed mode) and press your scan key. A subtle dark glass pilot card fades onto your HUD with the essentials:

- **Pilot Name & Citizen Record `#`**
- **Enlisted Date**
- **Main Organization (`Name (SID)`)**
- **Nation & Languages**

## What Makes It Nice to Fly With

- **Stays Out of Your Way:** Transparent when locked so it never steals your mouse, with smooth fade animations, automatic hiding, corner presets, and an optional compact mini mode.
- **Finds Your Cockpit Layout Automatically:** Aligns itself to your ship HUD and MFDs on both 16:9 and ultrawide 21:9 screens, whether your scan MFD sits on the left, center, or right.
- **Ignores Your Wingmen First:** Prefers white neutral and red hostile targets over green party members, so squadmates flying next to you will not hijack your scan unless they are the only ship in view.
- **Ready for Any Stick Setup:** Works with keyboard, mouse, and HOTAS or HOSAS flight sticks (even dual sticks with 128+ buttons). Includes quick manual handle search (`F10`) and instant pause (`F9`).
- **Session History:** Keeps a clean log of pilots you scanned during your session so you can bring back any card, copy a handle, or open their RSI profile with one click.
- **100% External & EAC Safe:** Runs purely as a desktop overlay with no game hooks, no injection, and no modified game files.

## Privacy & Local Processing

- **100% Local Processing:** Screen capture and name recognition happen entirely on your own PC. Screenshots, scan history, and your settings never leave your machine.
- **Only Uses Official RSI Sources:** During gameplay, the app only reads the public **Roberts Space Industries (`robertsspaceindustries.com`)** citizen profile page (and optionally CIG's own local Star Citizen telemetry API in the future once available).
- **No External Dependencies & No Phone Home:** No third party servers, no accounts, no analytics, and no tracking. On launch, it only runs a quiet read only check on GitHub Releases to see if a newer version is out, without sending any user or gameplay data.

## Download

| Platform | Direct Latest Download | All Versions |
| :--- | :--- | :--- |
| **Windows** | [sc-scan-overlay.exe](https://github.com/SilencerOne/SC-Scan-Overlay/releases/latest/download/sc-scan-overlay.exe) | [All Releases](https://github.com/SilencerOne/SC-Scan-Overlay/releases) |
| **Linux (X11 & Wayland)** | [sc-scan-overlay](https://github.com/SilencerOne/SC-Scan-Overlay/releases/latest/download/sc-scan-overlay) | [All Releases](https://github.com/SilencerOne/SC-Scan-Overlay/releases) |

## Quick Start

1. **Download** `sc-scan-overlay.exe` (Windows) or `sc-scan-overlay` (Linux) from the table above.
2. **Set Star Citizen** to **Borderless Windowed** mode and launch SC Scan Overlay.
3. **Open Settings** from the system tray icon to bind your scan key or flight stick button, then fly and scan:
   - **`F8`**: Trigger scan (or bind your stick / ping button)
   - **`F9`**: Pause or resume scanning
   - **`F10`**: Open quick manual handle search

## Linux Notes (X11 & Wayland)

```bash
chmod +x sc-scan-overlay
./sc-scan-overlay --settings
```

- **X11:** Works right away.
- **Wayland Screen Capture:** Make sure your desktop's screenshot tool is installed (`grim` on Hyprland/Sway, `spectacle` on KDE Plasma, `gnome-screenshot` on GNOME, or XDG Desktop Portal) along with standard Qt/Wayland system libraries if using a minimal install.
- **Hotkeys on Linux:**
  - **HOTAS / HOSAS / Joysticks** work out of the box.
  - **Keyboard Hotkeys on Wayland:** Bind a desktop shortcut directly to `./sc-scan-overlay --trigger-scan` and `./sc-scan-overlay --toggle-ocr` (no extra permissions needed), or add your user to the `input` group (`sudo usermod -aG input $USER` and log back in).

## Future Plans

We are already looking ahead to what is coming next for Star Citizen and plan to expand SC Scan Overlay as soon as the new game interfaces arrive (depending on what CIG exposes in the final API):

- **Star Citizen Telemetry Support:** Deeper cockpit integration once Star Citizen's local telemetry API launches, opening the door to faster target recognition, automatic HUD layout switching whenever you change ships, and smarter flight context without lifting a finger.
- **Position Beacon Mode:** Bookmark custom locations in deep space and get clean directional guidance right inside your overlay so you can effortlessly return to wrecks, mining spots, ambush points, or fleet rendezvous coordinates.
- **Distance & ETA Overlay:** Live remaining distance and estimated time to beacon based on current speed, with an optional "close enough" notification. For Mantis pilots.

## License (Freeware)

**SC Scan Overlay** is **Freeware**, completely free to download and use for your personal Star Citizen sessions.

Closed Source, All Rights Reserved. Commercial use, redistribution without permission, or reverse engineering is not permitted.

---

*Unofficial Star Citizen community tool. Not affiliated with, endorsed by, or sponsored by Cloud Imperium Games (CIG) or Roberts Space Industries (RSI). Star Citizen® and Roberts Space Industries® are registered trademarks of Cloud Imperium Rights LLC.*
