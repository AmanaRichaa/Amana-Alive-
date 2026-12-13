# Amana Alive!! (アマナアライブ!!) — English Translation

Complete English translation for **Amana Alive!!** (`アマナアライブ!!`) **v1.4** (RakuRai / Unity 2021.3.9f1), delivered as a **BepInEx 5** plugin. Your game files stay untouched: the translation is applied in memory every time the game starts.

## Scope
- **Text:** 3,265 translated and reviewed units (story/intro dialogue, bonus event scenes, nameplates, UI labels, gallery titles/descriptions, tips, viewer count formatting, and window caption).
- **Images:** 106 translated and visually reviewed textures (title logo, credits, intermission/break art, danger/preview banners, stage thumbnails, UI badges, and 96 comic frames).
- **Fixes:** Plural-aware viewer counter (`1 viewer` / `N viewers`), English window title (`Amana Alive!!!`), TextMeshPro wrapping/auto-sizing adjustments, and clean DOTween teardown on scene transitions.
- **Saves:** Untouched and fully compatible with the Japanese game in both directions (`%USERPROFILE%\AppData\LocalLow\RakuRai\アマナアライブ\SaveFile.es3`).

## Installation
1. Copy **everything** from this package into your `アマナアライブ` game folder (the folder that contains `アマナアライブ.exe`). You should end up with `winhttp.dll` and a `BepInEx` folder next to the exe.
2. Launch `アマナアライブ.exe` normally.

Linux / Steam Deck (Proton or Wine): add the launch option `WINEDLLOVERRIDES="winhttp=n,b" %command%`.

## Uninstall
Delete `winhttp.dll`, `doorstop_config.ini`, `.doorstop_version`, `changelog.txt` and the `BepInEx` folder. The game is Japanese again; nothing else was changed.

## Troubleshooting
- **Still in Japanese:** make sure `winhttp.dll` sits next to `アマナアライブ.exe` and that your game is v1.4. To see what happened, set `Enabled = true` under `[Logging.Disk]` in `BepInEx/config/BepInEx.cfg`, start the game once and read `BepInEx/LogOutput.log`.
- Scenario scripts are only replaced when the original Japanese script matches v1.4 exactly, so a different game version keeps any changed script in Japanese instead of showing a mismatched translation.

## Package contents
| Path | What it is |
|---|---|
| `winhttp.dll`, `doorstop_config.ini`, `.doorstop_version`, `changelog.txt`, `BepInEx/core/` | Official BepInEx 5.4.23.6 (Windows x64), unmodified |
| `BepInEx/config/BepInEx.cfg` | BepInEx settings with the console window and log file turned off |
| `BepInEx/plugins/AmanaAliveEnglish/AmanaAliveEnglish.dll` | The translation plugin |
| `BepInEx/plugins/AmanaAliveEnglish/translations/scripts/*.txt` | Translated scenario scripts (game format: `<>` = line break, `@Name:` = speaker) |
| `BepInEx/plugins/AmanaAliveEnglish/translations/strings.json` | UI, gallery, tip and menu strings (exact Japanese → English) |
| `BepInEx/plugins/AmanaAliveEnglish/translations/layout.json` | UI size, position and auto-size adjustments for English text |
| `BepInEx/plugins/AmanaAliveEnglish/translations/textures/*.dds` | Translated textures (DXT1/DXT5, no mipmaps, same size as the originals) |

## Credits
BepInEx is developed by the BepInEx team and distributed under the LGPL-2.1 license: https://github.com/BepInEx/BepInEx
