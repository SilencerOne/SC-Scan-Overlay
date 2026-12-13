# SC Scan Overlay — Star Citizen Pilot & RSI Profile HUD

![Star Citizen](https://img.shields.io/badge/Star%20Citizen-Live%204.x%20%2F%205.0-00d2ff?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-Windows%20%26%20Linux-informational?style=flat-square)
![License](https://img.shields.io/badge/License-Freeware-gold?style=flat-square)
![Easy Anti-Cheat](https://img.shields.io/badge/Easy%20Anti--Cheat-100%25%20External-brightgreen?style=flat-square)
[![Latest Release](https://img.shields.io/github/v/release/SilencerOne/SC-Scan-Overlay?style=flat-square)](https://github.com/SilencerOne/SC-Scan-Overlay/releases)

**SC Scan Overlay** is a sleek, external, click-through HUD overlay for **Star Citizen** (Windows & Linux). Keep your eyes on the verse — target a ship and instantly see the pilot's public **Roberts Space Industries (RSI) Citizen Profile** right over your cockpit without ever alt-tabbing out of the action.

## Instant Pilot Intel — Zero Alt-Tabbing

Just lock or ping a target in **Star Citizen** (Borderless Windowed mode) and press your scan button. Within moments, a clean Obsidian-Glass pilot card fades onto your HUD showing:

- **Pilot Name & Citizen Record `#`**
- **Enlisted Date**
- **Main Organization (`Name (SID)`)**
- **Nation & Languages**

## Highlights

- **Sleek Obsidian-Glass HUD:** Click-through when locked so it never steals mouse focus, featuring smooth fade and auto-fit animations, configurable auto-hide, quick corner presets, and an optional **Compact Mini-Mode**.
- **Smart Auto-Alignment:** Automatically detects and aligns to your ship's HUD and cockpit MFDs (supporting both 16:9 and ultrawide 21:9 screens as well as left, center, or right MFD layouts) — zero tedious setup.
- **Smart Friend / Foe Prioritization:** Automatically prioritizes white neutral and red hostile targets over green party members (only scanning a party member if no other ship is in view) so wingmen never steal your scan.
- **Built for Flight Sticks & Setups:** Works seamlessly with keyboard, mouse, and **HOTAS / HOSAS / dual-stick** setups (including high-button flight sticks), plus an instant inline **Manual Handle Lookup (`F10`)** and one-key pause/resume (`F9`).
- **Session History:** Keeps a clean list of pilots you scanned during your session so you can quickly replay a card, copy a handle, or open their full RSI profile in one click.
- **100% External & EAC-Friendly:** Runs completely outside Star Citizen as a desktop overlay — no game hooks, no injection, and no modified game files.

## Download

| Platform | Direct Latest Download | All Versions |
| :--- | :--- | :--- |
| **Windows** | [sc-scan-overlay.exe](https://github.com/SilencerOne/SC-Scan-Overlay/releases/latest/download/sc-scan-overlay.exe) | [All Releases](https://github.com/SilencerOne/SC-Scan-Overlay/releases) |
| **Linux (X11 & Wayland)** | [sc-scan-overlay](https://github.com/SilencerOne/SC-Scan-Overlay/releases/latest/download/sc-scan-overlay) | [All Releases](https://github.com/SilencerOne/SC-Scan-Overlay/releases) |

## Quick Start

1. **Download:** Grab `sc-scan-overlay.exe` (Windows) or `sc-scan-overlay` (Linux) above.
2. **Launch:** Set **Star Citizen** to **Borderless Windowed** mode and start SC Scan Overlay.
3. **Fly & Scan:** Open **Settings** from the system tray icon to customize your scan key or flight stick button — then simply fly and scan:
   - **`F8`** — Trigger scan (or bind your stick/ping key)
   - **`F9`** — Pause / resume scanning
   - **`F10`** — Open inline manual handle search

## Linux Notes (X11 & Wayland)

```bash
chmod +x sc-scan-overlay
./sc-scan-overlay --settings
```

- **X11:** Screen capture works out of the box.
- **Wayland Screen Capture:** Make sure your desktop's screenshot utility is installed:
  - **Hyprland / Sway:** `grim`
  - **KDE Plasma:** `spectacle`
  - **GNOME:** `gnome-screenshot` *(or XDG Desktop Portal)*
  - *(Example for Arch Linux: `sudo pacman -S --needed libglvnd fontconfig libxkbcommon wayland xcb-util-cursor grim xdg-desktop-portal`)*
- **Hotkeys on Linux:**
  - **HOTAS / HOSAS / Joysticks** work out of the box.
  - **Keyboard Hotkeys on Wayland:** Either add your user to the `input` group (`sudo usermod -aG input $USER` and re-login) or bind a desktop shortcut to `./sc-scan-overlay --trigger-scan` and `./sc-scan-overlay --toggle-ocr`.

## License (Freeware)

**SC Scan Overlay** is **Freeware** — completely free to download and use for personal Star Citizen gameplay.

Closed Source — All Rights Reserved. Commercial use, redistribution without permission, or reverse engineering is not permitted.

---

*Unofficial Star Citizen community tool. Not affiliated with, endorsed by, or sponsored by Cloud Imperium Games (CIG) or Roberts Space Industries (RSI). Star Citizen® and Roberts Space Industries® are registered trademarks of Cloud Imperium Rights LLC.*
