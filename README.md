# SC Scan Overlay — Star Citizen Pilot & RSI Profile HUD

![Star Citizen](https://img.shields.io/badge/Star%20Citizen-Live%204.x%20%2F%205.0-00d2ff?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux%20(X11%20%2F%20Wayland)-informational?style=flat-square)
![Easy Anti-Cheat](https://img.shields.io/badge/Easy%20Anti--Cheat-100%25%20External%20%2F%20No%20Hooks-brightgreen?style=flat-square)
[![Latest Release](https://img.shields.io/github/v/release/SilencerOne/SC-Scan-Overlay?style=flat-square)](https://github.com/SilencerOne/SC-Scan-Overlay/releases)

**SC Scan Overlay** is a lightweight, external, click-through desktop HUD overlay for **Star Citizen** (Borderless Windowed Mode) targeting **Windows** and **Linux (X11 & Wayland)**. It reads targeted pilot handles straight from your Star Citizen ship HUD and cockpit MFDs using local OCR and displays their public **Roberts Space Industries (RSI) Citizen Profile** directly on screen without alt-tabbing.

## How It Works in Star Citizen

1. **Target or ping a ship** in Star Citizen (Borderless Windowed Mode) and press your scan trigger (keyboard, mouse, or HOTAS/HOSAS button — you can even share your in-game target/ping key with a configurable delay).
2. **Capture HUD zones:** Grabs small crops from up to **3 configurable screen zones** (*Target / Center*, *Top-Right HUD*, and *MFD*).
3. **Star Citizen OCR:** Runs local **RapidOCR** (ONNX Runtime) tuned for Star Citizen's cyan ship HUD, typewriter target animations, and MFD readouts (with fast confusion recovery and automatic MFD fallback on RSI `404`s).
4. **Live RSI Profile Card:** Queries the public **RSI Citizen Profile** (`https://robertsspaceindustries.com/en/citizens/<handle>`) in the background (with a 15-minute TTL cache) and displays a clean Obsidian-Glass pilot card on your click-through HUD while logging it in **Session History**.

> [!NOTE]
> **Easy Anti-Cheat (EAC) Safe:** SC Scan Overlay operates 100% **externally** (desktop screen capture + local OCR + public RSI web lookup). There is **no DLL injection, no DirectX/Vulkan hook, no memory reading, and no modification of Star Citizen game files**. On Windows, `WDA_EXCLUDEFROMCAPTURE` excludes the overlay from its own screenshots.

## Features

- **Obsidian-Glass Click-Through HUD:** Frameless, always-on-top, click-through when locked (`WS_EX_TRANSPARENT` / `WindowTransparentForInput`), 75% default opacity, optional **Compact Mini-Mode**, quick screen position presets, smooth auto-fit height & card fade animations, configurable auto-hide (`45 s` default), and a 20-second startup hotkey/tray hint with live countdown.
- **Three Star Citizen HUD Capture Zones + Auto-Align:** Draggable/resizable calibration frames for *Target / Center*, *Top-Right Target HUD*, and *MFD* (left, center, or right cockpit MFD; resolution- and 21:9-aware defaults with per-zone reset). Includes **Auto-Detect Zone 2 & 3** (in Settings, Tray, on `OCR ON` toggle, and a gentle re-check after 5+ min idle) with a 2-second click-through confirmation flash.
- **Star Citizen OCR Pipeline:** Cyan-suppression & adaptive MFD preprocessing, multi-frame typewriter animation stabilization, center-weighted & MFD-anchored handle extraction, fast confusion variant recovery (`0/O`, `1/l/I`, `5/S`, `8/B`, `2/Z`), and extensive Star Citizen 4.x/5.0 HUD, telemetry, ship, station, and `UNKNOWN` filtering.
- **Live RSI Citizen Profile Lookup:** Displays Display Name, Citizen Record `#ID`, `Enlisted` date, Main Organization (`Name (SID)` or `REDACTED`), and explicit **`Nation:` / `Lang:`** pills (with optional conservative language fallback), backed by in-memory TTL caching and `404`/missing-record filtering.
- **Keyboard, Mouse & HOTAS / HOSAS Triggers + Manual Lookup:**
  - OCR starts enabled automatically on launch; pause/resume anytime with **`F9`** (`OCR ON` / `OCR OFF`).
  - Up to 3 scan triggers (default **`F8`**) with configurable scan delay (`1500 ms` default) and per-trigger `Use delay` checkboxes, plus **`F10`** for an inline **Manual Handle Lookup** search bar right inside the overlay.
  - Vendor-agnostic USB HID support for **HOTAS / HOSAS / Joysticks / Gamepads**, including high-button **128+ button** flight sticks, dual-stick setups, and throttles (VKB, Virpil, Thrustmaster, WinWing, Logitech, etc.).
- **Session History:** Deduplicated log of scanned Star Citizen pilots with live search, quick HUD replay, clipboard copy, and direct RSI profile links.
- **Hybrid Config Storage:** Portable (`config.yaml` or `portable.txt` next to the executable) or OS standard directories (`%APPDATA%\SC-Scan-Overlay` on Windows, `~/.config/sc-scan-overlay` on Linux).

## Quick Start

Download the latest release from the [GitHub Releases page](https://github.com/SilencerOne/SC-Scan-Overlay/releases):
- **Windows:** `sc-scan-overlay.exe`
- **Linux (`glibc 2.35+`):** `sc-scan-overlay`

### Windows

1. Set **Star Citizen** Display Mode to **Borderless Windowed**.
2. Run `sc-scan-overlay.exe` (or open **Settings** anytime from the system tray icon, or launch with `--settings`).
3. Use **Auto-Detect Zone 2 & 3 (HUD / MFD)** (or toggle calibration frame previews) to align *Target / Center*, *Top-Right HUD*, and *MFD*, and move the overlay to your preferred corner via drag or preset.
4. Bind your scan key or HOTAS/HOSAS button, press **`F8`** (or your trigger) when targeting a ship, **`F9`** to toggle OCR, and **`F10`** for manual handle lookup.

### Linux (X11 / Wayland / Arch Linux)

The prebuilt Linux binary targets `glibc 2.35+` (Ubuntu 22.04+) and works across modern distributions including Arch Linux (Hyprland, Sway, KDE Plasma, GNOME, CachyOS, EndeavourOS):

```bash
# Arch Linux example: Qt/Wayland runtime & compositor capture tool (pick grim / spectacle / gnome-screenshot / portal)
sudo pacman -S --needed libglvnd fontconfig libxkbcommon wayland xcb-util-cursor grim xdg-desktop-portal glib2

chmod +x sc-scan-overlay
./sc-scan-overlay --settings
```

### CLI Flags

| Flag | Description |
| :--- | :--- |
| `--settings` | Open the Settings dialog on launch |
| `--demo` | Populate the HUD with a sample citizen card |
| `--check-startup` | Verify Qt, overlay widgets, and RapidOCR initialization cleanly |
| `--trigger-scan` | Trigger a scan in a running instance via local IPC |
| `--toggle-ocr` | Pause/resume OCR in a running instance via local IPC |

## Linux Wayland Notes

- **Screen Capture:** Wayland sessions automatically use `grim` (wlroots: Sway/Hyprland), `spectacle` (KDE Plasma), `gnome-screenshot` (GNOME), or XDG Desktop Portal (`gdbus`). Install the tool matching your desktop environment. You can override the backend via `SC_SCAN_CAPTURE_BACKEND`.
- **Global Hotkeys:**
  - **HOTAS / HOSAS / Joysticks / Gamepads** work out-of-the-box via `/dev/input/js*`.
  - **Keyboard (`evdev`):** Works natively on Wayland and X11 when your user has read access to `/dev/input/event*` (typically via the `input` group: `sudo usermod -aG input $USER`, then re-login).
  - **Compositor Shortcuts (no extra permissions needed):** Bind any desktop shortcut directly to `sc-scan-overlay --trigger-scan` and `sc-scan-overlay --toggle-ocr`.

---

*Unofficial Star Citizen community tool. Not affiliated with, endorsed by, or sponsored by Cloud Imperium Games (CIG) or Roberts Space Industries (RSI). Star Citizen® and Roberts Space Industries® are registered trademarks of Cloud Imperium Rights LLC.*
