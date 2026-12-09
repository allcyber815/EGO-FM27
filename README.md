# Extended Graphics Options (EGO) — FM27

[English](README.md) · [한국어](README.ko.md) · [简体中文](README.zh-CN.md) · [Español](README.es.md)

**More control over how Football Manager 27 looks and plays.**

EGO adds advanced graphics, performance, camera and playback options directly to FM27's existing preferences. Tune the match visuals to your liking, compare graphics settings while keeping the pitch visible, and extend the game's camera and speed controls.

[**Download the latest release**](https://github.com/allcyber815/EGO-FM27/releases/latest) · [Release history](https://github.com/allcyber815/EGO-FM27/releases)

Windows x64 · Steam and PC Game Pass · BepInEx IL2CPP required

![EGO live preview with graphics settings open beside the 3D match](assets/screenshots/live-preview.webp)

*Live preview — keep the match in view while adjusting graphics options.*

## Graphics and performance

The dedicated EGO window groups settings into nine categories, with help for advanced options and readbacks of active settings where available.

- **Frame rate and rendering:** independent match and outside-match FPS limits, custom caps from 1–1000 FPS, VSync, render scale, FSR 1, anti-aliasing, texture filtering and LOD.
- **Lighting and shadows:** additional-light controls, shadow-map resolution, shadow distance and cascades, soft shadows, Umbra and global illumination (GI) adjustments.
- **Stadium and grass:** crowd density, crowd detail and shadows, detailed 3D grass, grass visibility, pitch textures, surrounding city, environment props, video advertising and weather effects.
- **Post-processing and colour:** exposure, contrast, saturation, colour temperature, sharpening, bloom, depth of field and more.

![Expanded EGO window with Stadium options and their current values](assets/screenshots/graphics-options.webp)

*Expanded view — browse categories and see the game's current values alongside mod overrides.*

**Two ways to work:** use the expanded window to browse settings, or switch to Live preview to keep the pitch visible. Remember your extended graphics settings and switch between them and the modified settings for an A/B comparison. Reset individual categories or all extended graphics options without resetting native graphics preferences. Base game, stadium and mod settings are excluded from A/B comparison.

**Performance note:** the FPS cap is a limit, not a promised frame rate. Results depend on hardware, scene and settings. Stadium changes depend on the available native resources. EGO also provides a restart-only Crash reporting option, off by default for new installs and upgrades without a saved choice. Disabling automatic Backtrace reporting may reduce match-resumption stutter; normal logs and existing reports are retained.

## Match camera and playback

![Native match preferences with Free Camera, expanded height and zoom, 300x between-highlights speed, and replay-speed slider](assets/screenshots/match-preferences.webp)

*Native match preferences — EGO extends the original controls rather than replacing the whole match menu.*

- **Extended camera limits:** height up to 45 and zoom up to 60 in supported original camera modes.
- **Free Camera:** explore the stadium with free movement, rotation and zoom.
- **Between-highlights speed:** extend the native speed slider up to 300×, retaining the original steps.
- **Replay controls:** 0.5×–10× ordinary replay speed relative to the original rate, plus individual replay-reason controls for goals, goal-line technology and disallowed goals.

Enable the optional camera limits, Free Camera and between-highlights extension in **EGO → Match camera and playback**, then restart FM. Use the game's own camera selector and speed sliders afterwards. Free Camera is intended for focused live single-player matches. Before disabling extensions, return to an original camera, restore height/zoom to the original 0–10 range and select a between-highlights speed of 40× or less, as applicable.

## Installation

1. Close Football Manager 27 completely.
2. Install a compatible **BepInEx IL2CPP** loader separately if you have not already done so. BepInEx is not included in EGO.
3. Download the ZIP from the [latest release](https://github.com/allcyber815/EGO-FM27/releases/latest) and extract it into the game installation folder containing `fm.exe`. Merge the existing `BepInEx` directories; do not put the ZIP itself in `plugins`.
4. Start FM normally. Open **EGO Graphics Options** from the game's graphics preferences or from **Miscellaneous** in the in-match preferences.

The ZIP contains the main plugin and its updater:

```text
BepInEx/
  plugins/EGO/EGO.dll
  patchers/EGO.Updater.dll
```

Select the game's **Custom** graphics quality preset to edit individual native graphics options. Most extended graphics options follow the game's defaults until changed; options requiring a restart are marked in the UI.

Existing EGO users can normally update automatically. If an older updater rejects your game build or updates are disabled, close FM and replace both DLLs using the latest ZIP; keep your configuration. See the included `INSTALL.txt` for migration from the older FM27 In-Match Graphics mod and detailed rollback instructions.

## Compatibility

- **Platform:** Windows x64; Steam and Windows Game Pass have been tested.
- **Reference environment:** FM 27.2.0+2531741 (Steam build 27154886), BepInEx 6.0.0-be.793; PC Game Pass package 0.9.2667.0. Offline compatibility verified on both; Game Pass startup verified with EGO and updater. The earlier Game Pass startup issue was resolved by an ASO compatibility update, as confirmed by the project maintainer. Full match validation of v0.9.5 remains pending.
- **Other builds:** compatibility is checked per feature. Unsupported native features may be unavailable without disabling the entire mod.
- **Mod UI languages (v0.9.0):** English and Korean. The introduction pages are also available in Chinese and Spanish.

EGO does not replace original game assets. Feature availability depends on the game build, loader and match context.

## Updates, rollback and support

EGO checks once during BepInEx startup, before the main plugin loads. It verifies the ECDSA P-256 signature of the update manifest, DLL size and SHA-256, and game/loader compatibility. A failed or offline check leaves the installed DLL unchanged; there are no periodic update requests during gameplay.

In **EGO → Mod settings**, choose Automatic, Notify or Off, request installation on the next launch, read the installed release notes, or restore the previous compatible version. Rollback disables automatic updates. If EGO cannot open, close FM, set `RollbackNextLaunch = true` under `[ModSettings]` in `BepInEx/config/fm27.ego.cfg`, then relaunch.

To uninstall, close FM and remove only `BepInEx/plugins/EGO` and `BepInEx/patchers/EGO.Updater.dll`. Configuration and rollback files are retained unless you explicitly remove them.

If a feature is unavailable, check the in-game help and the relevant EGO entries in `BepInEx/LogOutput.log` before reporting the issue. Include your game build, store and BepInEx version.

[Download releases](https://github.com/allcyber815/EGO-FM27/releases) · [Signed update manifest](https://github.com/allcyber815/EGO-FM27/releases/latest/download/update.json)

---

EGO is an unofficial mod and is not affiliated with Sports Interactive or SEGA. This repository distributes release binaries and documentation, not source code, game files or the BepInEx loader.
