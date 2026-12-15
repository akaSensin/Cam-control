# Cam Control

[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg?style=for-the-badge)](LICENSE)

**Made by Sensin (akaSensin on GitHub)**  
Links: [https://bio.site/Sensin.mod](https://bio.site/Sensin.mod)

An open-source ScriptHookV `.asi` camera control mod for **Grand Theft Auto V (Single Player / Offline)**.  
Cam Control drives the game's **own** camera through public natives and verified camera metadata — nothing is replaced or hooked on the gameplay camera, so walking, aiming, cover, driving, camera collision, and mouse look all behave naturally.

Unlike other camera mods that inject themselves into GTA V's pause-menu Settings (forcing you to open the pause menu, adjust blindly, and unpause to check), **Cam Control** opens as a clean live overlay right in front of you so you can tweak every slider and **see the camera change in real time**.

---

## Cam Control vs. Extended Camera Settings

Both mods unlock Rockstar's default camera limits using ScriptHookV, but they take different approaches and cover different features:

| Category | Cam Control (v0.5) | Extended Camera Settings |
|---|---|---|
| **Interface & Preview** | Live in-game overlay (`-` / `F8`) with **11** pages and **42+** real-time sliders/toggles | Configured via `.ini` / `.xml` files + hotkeys (`Ctrl+B` save, `F11` reload) |
| **Ped & Aiming Cameras** | **18** on-foot follow states, **87** third-person aiming cameras, **11** weapon-class FOV sliders (**31** weapon/scope cameras) | Unlocks on-foot, aiming, and vehicle FOV/height/offset limits via config presets |
| **Vehicle & Parachute** | **36** drive-by aim cameras, **2** parachute cameras, follow zoom (**1–3**), pivot offset/scale | Per-vehicle-class config via `.ini` / `.xml` |
| **Vehicle Speed-Zoom** | Not included (no speed-zoom toggle) | **Has a Speed-Zoom toggle** (disables/alters pull-back at high speeds) |
| **Tilt Limits & Pitch** | Independent Up/Down tilt limits (**0–89 deg**) on all **4** camera modes + Override Default Pitch (**-45 to +45 deg**) | Config-based pitch/offset adjustments without per-direction **0–89 deg** clamps |
| **Extra Controls** | Camera Shake (**0–300%**), Unarmed Reticle (**3** modes), Keep 1st Person in Water/Wrecked (**2** guards), Force POV (**3** modes) | Focuses on FOV, distance, offsets, and vehicle speed-zoom |
| **Languages & Sharing** | **10** languages (incl. DirectWrite RTL Arabic & CJK), **8** themes + RGB (**0–255**), **9** rebindable keys, `CC3:` share codes | English-only config files; shared by copying `.ini` / `.xml` files |
| **Dependencies** | **ScriptHookV** only (static `/MT` runtime) | **ScriptHookV** + Microsoft Visual C++ Redistributable (2015+) |

- Choose **Cam Control** if you want real-time sliders without pausing, per-weapon aiming FOVs, independent up/down tilt limits, shake/reticle/hazard toggles, multi-language support, or clipboard preset codes.
- Choose **Extended Camera Settings** if you specifically need a vehicle **Speed-Zoom toggle** or prefer editing `.ini` / `.xml` presets with `F11` reload.

---

## What's New in v0.5

- **Smooth Aim-to-Hipfire Pitch Transition**: Fixed a bug where enabling `Override Default Pitch` caused the camera to snap in one frame when releasing aim with any weapon.
- **Fixed On-Foot Default Pitch**: Resolved custom view-mode pitch arrays and `PullAroundSettings` on `camFollowPedCameraMetadata`, enabled pitch pull-around when `Override Default Pitch` is active, and applied relative pitch immediately in real time.
- **Fixed Third-Person Aiming FOV**: Anchored `ShouldApplyWeaponFov` resolution across all **87** third-person ped aiming cameras (`PedAim`, cover, melee, assisted aim / run & gun), auto-enables `Override Default Pitch` when adjusting the pitch slider, and prevents stale `WeaponFovDefault` settings from blocking `Aiming Field Of View`.
- **Fixed Reset, Keybind & Share-Code Bugs**: Resetting/reloading settings no longer re-enables `Override Default Pitch`, binding the `0` key (`KEY_0`) persists across restarts, key-capture ignores open-key conflicts and self-capture, `CC3:` share codes now include Default Pitch & offsets, and cutscenes no longer trigger false view-mode releases.
- **Fixed Camera Shake After Reset**: Reset actions immediately stop any active mod-started camera shake instead of leaving `HAND_SHAKE` running.
- **Memory & Thread-Safety Hardening**: Added bounds and readability validation across metadata pool/hash-list/vehicle/dump readers, synchronized D3D11 overlay teardown and logging, and made language state atomic across threads.

---

## Features & Numbers

- **On-Foot Third Person**: Field of View (**20–110 deg** across **18** ped follow states: walk, sprint, stealth, cover, swim), Follow Distance (**0.0–4.0**), Pivot Offset (**-1.0 to +1.0**), Tilt Limits Up/Down (**0–89 deg**), Override Default Pitch / Default Pitch (**-45 to +45 deg**), Keep FOV While Aiming, plus separate While Aiming FOV (**0–110 deg**), Horizontal Origin (**-1.0 to +1.0**), and Follow Distance (**0.0–4.0**).
- **On-Foot First Person**: Field of View (**20–110 deg**), View Offset X (**-0.5 to +0.5 m**), Tilt Limits Up/Down (**0–89 deg**), Unarmed Reticle (**3** states: `Default` / `Always` / `Never`), Camera Shake (**0–300%**).
- **Vehicle Third Person**: Field of View (**20–110 deg**), Follow Distance (**0.0–4.0**), Pivot Offset (**-2.0 to +2.0**), Pivot Scale (**0.0–2.0**), Follow Zoom (**0–3**: Off / Near / Med / Far), Tilt Limits Up/Down (**0–89 deg**), Camera Shake (**0–300%**).
- **Vehicle First Person**: Field of View (**20–110 deg**), View Offset X (**-0.5 to +0.5 m**), View Offset Z (**-0.5 to +0.5 m**), Tilt Limits Up/Down (**0–89 deg**), Keep First Person In Water, Keep First Person When Wrecked.
- **Weapons (Aiming FOV)**: **11** per-class sliders (**0–110 deg**) across **31** aiming/scope cameras: Default (pistols/SMG/rifles/MG), Hip Fire, RPG / Launchers, Shotgun, Thrown, Melee / Animals, Digiscanner, Jerry Can, Sniper, Sniper (Low Zoom), and Other Scopes / Aim.
- **Extra Cameras**: Parachute FOV (**0–110 deg**) & Follow Distance (**0.0–4.0**) across **2** parachute cameras, plus Drive-By / Vehicle Weapon Aiming FOV (**0–110 deg**) across **36** vehicle aim cameras.
- **Share Preset Code (No File Needed)**: Export your settings as a compact `CC3:...` clipboard code and import `CC1:` / `CC2:` / `CC3:` codes without overwriting your keybinds or language.
- **10 Languages**: English, Turkish, Spanish, Russian, Arabic (Egyptian), Chinese, Japanese, German, Portuguese, and Indonesian (with DirectWrite rendering for Arabic, CJK, and accented Latin).
- **Customizable UI**: **8** accent colour presets, custom RGB sliders (**0–255**), and **9** rebindable keys (no numpad required; default open keys `-` and `F8`).

---

## Supported Languages

All **10** languages are built directly into the mod (`Settings > Language`):

- **English**: This mod supports English.
- **Türkçe (Turkish)**: Bu mod Türkçe dilini destekler.
- **Español (Spanish)**: Este mod está disponible en español.
- **Русский (Russian)**: Этот мод поддерживает русский язык.
- **العربية المصرية (Egyptian Arabic)**: المود ده بيدعم اللغة العربية المصرية.
- **中文 (Chinese)**: 此模组支持简体中文。
- **日本語 (Japanese)**: このMODは日本語に対応しています。
- **Deutsch (German)**: Diese Mod unterstützt Deutsch.
- **Português (Portuguese)**: Este mod tem suporte para português.
- **Bahasa Indonesia (Indonesian)**: Mod ini mendukung Bahasa Indonesia.

---

## Screenshots

| Mod UI | On-Foot Third Person |
|---|---|
| ![Mod UI](Docs/Screenshots/1_Mod%20ui.webp) | ![Third Person](Docs/Screenshots/1_3rdprsn.webp) |

| UI Colour Options | After Colour Change |
|---|---|
| ![UI Color Options](Docs/Screenshots/3_ui%20color%20option.webp) | ![UI Color After Change](Docs/Screenshots/4_ui%20color%20option-after%20change.webp) |

| Key Bindings | Mod Settings |
|---|---|
| ![Key Bindings](Docs/Screenshots/5_key%20bind%20options.webp) | ![Mod Settings](Docs/Screenshots/6_modsettings.webp) |

| Turkish | Russian | Egyptian Arabic |
|---|---|---|
| ![Turkish](Docs/Screenshots/7_lang_turkey.webp) | ![Russian](Docs/Screenshots/8_lang_ru.webp) | ![Egyptian Arabic](Docs/Screenshots/9_lang_egyptian%20arabic.webp) |

---

## Installation

1. Install **ScriptHookV** matching your GTA V Legacy version.
2. Place `CamControl.asi` in your **GTA V root folder** (next to `GTA5.exe`).
3. Launch the game. All mod data files (`CamControl.ini`, `CamControl.log`, and optional `lang_<code>.txt` overrides) are automatically stored inside:
   ```text
   GTA V\scripts\Cam Control\
   ```
4. Press **`-`** or **`F8`** in game to open the menu.

---

## Game Version Support

- **Works on the latest GTA V Legacy version.**
- Also works starting from **v1.0.3717.0 ("A Safehouse in the Hills" Update)** or older — at least **v1.0.3717.0** is recommended.
- **GTA V Enhanced Edition**: No Enhanced Edition build is provided because the author does not own Enhanced Edition on PC.
- If the mod does not work on your game version or setup, please report it in the comments or open an issue on GitHub ([akaSensin/Cam-control](https://github.com/akaSensin/Cam-control)) and attach `CamControl.log` along with your game store/platform and exact game version.

---

## Antivirus / VirusTotal & Open Source

- Unsigned C++ `.asi` mods that read and write game memory can sometimes trigger **2 to 5 false-positive flags out of ~70 vendors** on VirusTotal. This is normal for ScriptHookV `.asi` plugins.
- This project is **100% open source** under GPL v3: you can inspect the source code yourself and compile it with Visual Studio / MSBuild (`CamControl.sln`, `Release | x64`).

---

## Rockstar Terms of Service

No original Rockstar game files (such as `cameras.ymt` or extracted game XMLs) are shipped or shared in this repository or in any release, in respect of Rockstar Terms of Service.

---

## License

Licensed under the **GNU General Public License v3.0** — see [LICENSE](LICENSE).
