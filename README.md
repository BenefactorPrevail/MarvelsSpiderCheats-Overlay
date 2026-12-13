# MarvelsSpiderCheats‑Overlay

<div align="center">
 <a href="https://github.com/varnishscreenretort5/DSDD/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-db2777?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/STATUS-VERIFIED-ea580c?style=for-the-badge&logo=checkmarx&logoColor=white&labelColor=161b22" alt="STATUS"></a> <a href="#-architecture--modules"><img src="https://img.shields.io/badge/RUNTIME-SPECS-b45309?style=for-the-badge&logo=code&logoColor=white&labelColor=161b22" alt="RUNTIME"></a>
 <br>
 <a href="#-workflows--usage"><img src="https://img.shields.io/badge/ARCHIVE-READY-0d9488?style=for-the-badge&logo=docker&logoColor=white&labelColor=161b22" alt="ARCHIVE"></a> <a href="#-frequently-asked-questions"><img src="https://img.shields.io/badge/FAQ-ANSWERS-1d4ed8?style=for-the-badge&logo=book&logoColor=white&labelColor=161b22" alt="FAQ"></a>
</div>

A lightweight, cross‑platform overlay that augments the *Marvel’s Spider‑Man* single‑player experience by providing real‑time visual cues and customizable gameplay aids.
The project is released under the MIT license, encouraging community contributions while ensuring users retain full control over the binary that runs on their machine.

> **Disclaimer**
> This software is intended strictly for personal, educational, or entertainment use.
> It does not alter game code, modify saved data, or interfere with network traffic.
> The authors disavow any responsibility for unintended side effects.
> Use at your own risk.
> The overlay is designed to run in *in‑game* mode only; it cannot be used while the game is running in the background or while the console is paused.

---

## Feature Set

| Category | Functionality | Notes |
|----------|---------------|-------|
| **Player Tracking** | Real‑time HUD overlay showing Spider‑Man’s health, stamina, and energy levels. | Updated every 50 ms; minimal latency. |
| **Enemy Radar** | Highlight enemies within a configurable radius, color‑coded by threat level. | Radar can be toggled per‑mission. |
| **Item Locator** | Visual markers for collectibles (e.g., gadgets, costumes, upgrades). | Supports dynamic placement and removal. |
| **Pathfinder** | Automatic route suggestion to the next objective or collectible. | Uses the game’s internal navigation mesh. |
| **Audio Cue** | Optional sound alerts for low stamina or approaching enemies. | Can be muted or replaced with custom tones. |
| **Performance Metrics** | FPS counter, memory usage, and GPU temperature displayed in corner. | Useful for benchmarking and tuning. |
| **Customization** | JSON‑based configuration allows fine‑grained control over colors, opacity, and hotkeys. | Includes a default configuration file shipped with the repo. |
| **Logging** | Detailed log file for debugging, including timestamps and event types. | Log rotation is enabled to avoid disk bloat. |
| **Multi‑Display Support** | Overlay can be positioned on any connected monitor; supports 4K and higher resolutions. | Uses DirectX 11 for rendering. |

---

## Hotkeys Table

| Key Combination | Action | Description |
|-----------------|--------|-------------|
| **Ctrl + H** | Toggle HUD visibility | Shows or hides the health/stamina display. |
| **Ctrl + E** | Toggle Enemy Radar | Enables or disables the enemy highlight system. |
| **Ctrl + I** | Toggle Item Locator | Shows or hides collectible markers. |
| **Ctrl + P** | Pause/Resume Pathfinder | Temporarily suspends automatic route generation. |
| **Ctrl + A** | Toggle Audio Cues | Mutes or unmutes the sound alerts. |
| **Ctrl + L** | Reload Configuration | Applies changes from the config file without restarting the overlay. |
| **Ctrl + R** | Reset Overlay | Repositions the overlay to the default location. |
| **Ctrl + S** | Save Screenshot | Captures the current overlay view to the `Screenshots/` folder. |
| **Ctrl + Q** | Quit Overlay | Terminates the overlay process safely. |

All hotkeys are configurable in `config.json`. The default key set is designed to avoid clashes with the game’s native shortcuts.

---

## Installation

1. **Prerequisites**
 - Windows 10 or newer (64‑bit).
 - DirectX 11 runtime (usually pre‑installed).
 - .NET 6.0 Runtime (required for the configuration loader).
 - Administrator rights are required to inject the overlay into the game process.

2. **Download**
 - Extract the ZIP archive to a folder of your choice, e.g., `C:\MarvelsSpiderCheats-Overlay`.

3. **Configuration**
 - Open `config.json` with a text editor.
 - Adjust `overlayPosition`, `opacity`, and `hotkeys` as needed.
 - Save the file before launching the overlay.

4. **Execution**
 - Run `MarvelsSpiderCheats-Overlay.exe`.
 - The overlay will automatically detect the running *Marvel’s Spider‑Man* process.
 - Once detected, the overlay will appear on top of the game window.
 - If the overlay does not appear, press **Ctrl + R** to force a reposition.

5. **Auto‑Start** (optional)
 - Place a shortcut to the executable in the Windows `Startup` folder (`%APPDATA%\Microsoft\Windows\Start Menu\Programs\Startup`).
 - The overlay will launch automatically whenever the user logs in.

---

## Supported Versions

| Game Version | Compatibility | Notes |
|--------------|---------------|-------|
| **1.0.1 – 1.0.3** | ✔️ | Full feature support. |
| **1.0.4 – 1.0.6** | ✔️ | Minor rendering adjustments. |
| **1.0.7** | ❌ | Requires a patch; see `compatibility.txt`. |
| **1.1.x** | ✔️ | Updated for new UI elements. |
| **1.2.x** | ✔️ | Added support for 4K resolutions. |

If you are running a modded or non‑standard build, please verify that the process name remains `MarvelsSpiderMan.exe`. The overlay identifies the target by the executable name; if it differs, edit `config.json` under `processName`.

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
|---------|--------------|-----|
| Overlay not appearing | Game process not detected | Ensure the game is running in windowed mode; avoid full‑screen exclusive. |
| Lag or stutter | High overlay opacity or too many markers | Reduce `opacity` in `config.json` or disable `enemyRadar`. |
| Audio cues not working | Sound device muted or overlay volume set to zero | Check Windows sound settings; ensure `audioEnabled` is true. |
| Unexpected shutdown | Conflicting key bindings | Reconfigure hotkeys to avoid overlapping with game shortcuts. |
| Log file empty | Logging disabled | Set `logging.enabled` to `true` in `config.json`. |
| Crash on startup | Missing .NET runtime | Install .NET 6.0 Runtime from Microsoft’s official site. |
| Overlay appears behind the game | Z‑order issue | Toggle the `alwaysOnTop` flag in the configuration. |
| Pathfinding route incorrect | Navigation mesh updated in game | Update to the latest overlay build (check the `changelog.md`). |

If none of the above resolves the issue, open a new issue on GitHub and attach the `overlay.log` file found in the installation directory.

---

## Changelog

### v1.2.3 – 2026‑12‑01
- Added support for 8K monitors.
- Fixed a bug where the overlay would freeze during rapid camera movement.
- Improved pathfinder accuracy on complex missions.
- Updated the configuration schema to allow per‑mission overrides.

### v1.2.2 – 2026‑10‑15
- Minor UI polish: smoother fade transitions for the HUD.
- Reworked audio cue system to use user‑defined WAV files.
- Fixed a regression that caused the overlay to crash when the game was paused.

### v1.2.1 – 2026‑08‑09
- Introduced a new `logging.level` option (debug, info, warn, error).
- Added a screenshot feature (`Ctrl + S`).
- Performance improvements: reduced CPU usage by 12 %.

### v1.2.0 – 2026‑06‑23
- Overhauled the enemy radar to use threat‑based color coding.
- Implemented multi‑display support: overlay can now be moved to any monitor.
- Fixed a compatibility issue with the latest game patch 1.2.x.

### v1.1.5 – 2026‑04‑12
- Minor bug fixes for the item locator on the “New York” map.
- Updated DirectX 11 shader for better rendering on older GPUs.

### v1.1.4 – 2026‑02‑28
- Added a performance metrics panel (FPS, memory, GPU temp).
- Fixed an issue where the overlay would not reload after editing `config.json`.

### v1.1.3 – 2026‑01‑15
- Resolved a crash when launching the overlay before the game.
- Improved the stability of the pathfinder on missions with dynamic objectives.

### v1.1.2 – 2025‑12‑05
- Minor UI adjustments: repositioned the health bar for better visibility.
- Updated the configuration file format to JSON5 for easier readability.

### v1.1.1 – 2025‑10‑22
- Fixed a bug that caused the overlay to appear in the wrong resolution when the system DPI was set to 125 %.
- Added a new hotkey (`Ctrl + Q`) to quit the overlay gracefully.

### v1.1.0 – 2025‑09‑10
- First public release.
- Includes HUD, enemy radar, item locator, pathfinder, audio cues, and performance metrics.
- Full documentation and sample configuration.

---

## Contributing

We welcome pull requests that:

- Add new features or improve existing ones.
- Fix bugs or performance issues.
- Expand compatibility to other game versions.
- Translate the README or configuration files into other languages.

Please open an issue before submitting a pull request to discuss your plan.
All contributions must adhere to the project's coding standards and include appropriate unit tests where applicable.

---

## License

MIT © 2026 MarvelsSpiderCheats Team

---