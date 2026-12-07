<!-- Replace placeholder images and links before publishing. -->

# Anniversary UI — Garry’s Mod

![Anniversary UI](docs/images/banner.png)

![Version](https://img.shields.io/badge/version-1.0%20Beta-0078D4?style=flat-square)
![Platform](https://img.shields.io/badge/platform-Windows%20x64-0078D4?style=flat-square)
![Game](https://img.shields.io/badge/game-Garry's%20Mod-009CDE?style=flat-square)
![Status](https://img.shields.io/badge/status-Beta-orange?style=flat-square)

**New interface. Familiar game. 20 years of Garry’s Mod.**

Anniversary UI is a comprehensive redesign of the Garry’s Mod interface, celebrating the game's 20th anniversary (2006–2026). The project combines modern visuals, smooth animations, intuitive navigation, and additional management features while preserving the familiar gameplay experience.

[**Download the latest version**](https://github.com/OWNER/REPOSITORY/releases/latest) · [Report an issue](https://github.com/OWNER/REPOSITORY/issues)

## 🎬 Video Showcase

[![Anniversary UI showcase](docs/images/video-preview.png)](https://www.youtube.com/watch?v=VIDEO_ID)

*Click the image to watch the interface showcase.*

## 📸 Screenshots

| Main Menu | New Game |
| --- | --- |
| ![Main Menu](docs/images/main-menu.png) | ![New Game](docs/images/new-game.png) |
| **Server Browser** | **Addons** |
| ![Server Browser](docs/images/servers.png) | ![Addons](docs/images/addons.png) |
| **Saves** | **Settings** |
| ![Saves](docs/images/saves.png) | ![Settings](docs/images/settings.png) |

## ✨ Key Features

- Completely redesigned main menu and transparent pause menu.
- Three visual themes: Fusion, Classic, and Midnight.
- A choice between the anniversary background and the original game slideshow.
- Five transition effects, randomized transitions, adjustable duration, and an option to disable animations.
- Responsive interface with a compact catalog mode.
- Redesigned dockbar with colorful icons.
- English and Russian localization for the mod interface.
- Customizable interface sounds.
- Automatic saving of preferences to a dedicated JSON file.
- Support for the standard 64-bit Garry’s Mod branch without requiring Codec Fix.
- Graphical installer and uninstaller.

## 🕹️ Functionality

| Section | Features |
| --- | --- |
| New Game | Map categories, search, favorites, gallery and list views, fullscreen previews, and game session settings. |
| Server Browser | Game mode selection, search, filters, sorting, favorites, and server connection. |
| Addons | Catalog, search, filters, bulk enabling and disabling, unsubscribing from selected addons, and presets. |
| Dupes | Browse, search, and load duplications. |
| Saves | Browse, search, and load saved games. |
| Demos | Browse and play recorded demos. |
| Anniversary UI Settings | Themes, backgrounds, animations, sounds, compact catalogs, and other appearance options. |

## 📦 Installation

**Requirements:** 64-bit Windows and the standard Steam version of Garry’s Mod.

1. Download the archive from the [Releases](https://github.com/OWNER/REPOSITORY/releases) page.
2. Close Garry’s Mod completely.
3. Extract the archive to a separate folder.
4. Run `Install.exe`.
5. Verify the game installation path. Select the folder manually if necessary.
6. Click **Install / Update** and wait for the operation to finish.
7. Launch Garry’s Mod normally through Steam.

> [!IMPORTANT]
> Anniversary UI does not require Codec Fix (GModPatchTool), a separate game beta branch, or special launch options. The mod must be installed manually rather than through a Steam Workshop subscription.

### Updating

Close the game, extract the new version, and run `Install.exe`. You do not need to uninstall the previous version first. User preferences are preserved.

### Uninstalling

Close the game, run `Uninstall.exe`, and confirm the removal. The uninstaller is designed to restore the original game interface while preserving user preferences and backups.

## ⚙️ Settings Storage

Anniversary UI settings are stored independently of the browser's local storage:

```text
garrysmod/data/anniversary_ui/settings.json
```

Installer logs are located in `%LOCALAPPDATA%\AnniversaryUI\InstallerLogs` (or in the TEMP directory if LOCALAPPDATA is unavailable).

## ⚠️ Development Status

The project is currently in **1.0 Beta**. Bugs may occur, including compatibility issues following Garry’s Mod updates. The executable files are not digitally signed, so Windows SmartScreen may display a warning. Compilation and resource integrity have been checked; full testing of the current build on Windows and in-game is still required.

If you encounter a problem, open an [Issue](https://github.com/OWNER/REPOSITORY/issues) and include the mod version, a description of the issue, steps to reproduce it, and screenshots or logs if available.

---

**💙Happy 20th anniversary, Garry’s Mod!**  
**2006 — 2026**

*Made by the community, for the community. An unofficial project not affiliated with Facepunch Studios or Valve.*
