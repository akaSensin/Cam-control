[size=6][b]Cam Control[/b][/size]

[b]Made by Sensin (akaSensin on GitHub)[/b]
Links: [url=https://bio.site/Sensin.mod]https://bio.site/Sensin.mod[/url] | GitHub: [url=https://github.com/akaSensin/Cam-control]akaSensin/Cam-control[/url] | License: GNU GPL v3.0

An open-source ScriptHookV [code].asi[/code] camera control mod for [b]Grand Theft Auto V (Single Player / Offline)[/b].
Cam Control drives the game's [b]own[/b] camera through public natives and verified camera metadata — nothing is replaced or hooked on the gameplay camera, so walking, aiming, cover, driving, camera collision, and mouse look all behave naturally.

Unlike other camera mods that inject themselves into GTA V's pause-menu Settings (forcing you to open the pause menu, adjust blindly, and unpause to check), [b]Cam Control[/b] opens as a clean live overlay right in front of you so you can tweak every slider and [b]see the camera change in real time[/b].

[line]

[size=5][b]Cam Control vs. Extended Camera Settings[/b][/size]

Both mods unlock Rockstar's default camera limits using ScriptHookV, but they take very different approaches and cover different features:

[list]
[*][b]Interface & Live Preview[/b]:
  - [b]Cam Control[/b]: Live in-game overlay ([code]-[/code] or [code]F8[/code]) with [b]11[/b] pages and [b]42+[/b] real-time sliders/toggles — every change is visible immediately without pausing.
  - [b]Extended Camera Settings[/b]: Configured via [code].ini[/code] / [code].xml[/code] files and hotkeys ([code]Ctrl+B[/code] to save, [code]F11[/code] to reload), without a live multi-page overlay.
[*][b]Camera & Weapon Coverage (by the numbers)[/b]:
  - [b]Cam Control[/b]: Tunes [b]18[/b] on-foot follow states, [b]87[/b] third-person aiming cameras, [b]11[/b] weapon-class aiming FOV sliders (covering [b]31[/b] weapon/scope cameras), [b]36[/b] vehicle drive-by aim cameras, and [b]2[/b] parachute cameras.
  - [b]Extended Camera Settings[/b]: Unlocks on-foot, aiming, and vehicle camera FOV, height, and offset limits via config presets.
[*][b]Vehicle Speed-Zoom[/b]:
  - [b]Cam Control[/b]: Not included (no speed-zoom toggle yet; uses native follow zoom [b]1-3[/b] + metadata follow distance [b]0.0-4.0[/b]).
  - [b]Extended Camera Settings[/b]: [b]Has a Speed-Zoom toggle[/b] to disable or alter automatic camera pull-back at high vehicle speeds.
[*][b]Tilt Limits & Default Pitch[/b]:
  - [b]Cam Control[/b]: Independent Up/Down tilt limits ([b]0-89 deg[/b]) across all [b]4[/b] camera modes (on-foot TP/FP, vehicle TP/FP) plus Override Default Pitch ([b]-45 to +45 deg[/b]).
  - [b]Extended Camera Settings[/b]: Standard config-based pitch/offset tweaks without per-direction [b]0-89 deg[/b] native tilt clamps.
[*][b]Extra Gameplay Controls[/b]:
  - [b]Cam Control[/b]: Camera Shake ([b]0-300%[/b]), Unarmed Reticle ([b]3[/b] modes: Default / Always / Never), Keep First Person In Water & When Wrecked ([b]2[/b] hazard guards), and Force View Mode ([b]3[/b] modes each for on-foot & vehicle).
  - [b]Extended Camera Settings[/b]: Focuses on FOV, distance, offsets, and vehicle speed-zoom.
[*][b]Languages, Themes & Sharing[/b]:
  - [b]Cam Control[/b]: [b]10[/b] built-in languages (including DirectWrite RTL Arabic & CJK), [b]8[/b] theme presets + custom RGB ([b]0-255[/b]), [b]9[/b] rebindable keys, and [b]1-click[/b] clipboard preset codes ([code]CC3:[/code], compatible with [code]CC1:[/code] / [code]CC2:[/code]).
  - [b]Extended Camera Settings[/b]: English-only config files; settings shared by sending [code].ini[/code] / [code].xml[/code] files.
[*][b]Dependencies[/b]:
  - [b]Cam Control[/b]: Only [b]ScriptHookV[/b] (compiled with static [code]/MT[/code] runtime).
  - [b]Extended Camera Settings[/b]: Requires [b]ScriptHookV[/b] + Microsoft Visual C++ Redistributable (2015+).
[/list]

[b]Which one should you choose?[/b]
- Choose [b]Cam Control[/b] if you want real-time sliders without pausing, per-weapon aiming FOVs, independent up/down tilt limits, shake/reticle/hazard toggles, multi-language support, or shareable preset codes.
- Choose [b]Extended Camera Settings[/b] if you specifically need a vehicle [b]Speed-Zoom toggle[/b] or prefer editing [code].ini[/code] / [code].xml[/code] presets with [code]F11[/code] reload.

[line]

[size=5][b]What's New in v0.5[/b][/size]

[list]
[*][b]Smooth Aim-to-Hipfire Pitch Transition[/b]: Fixed a bug where enabling [code]Override Default Pitch[/code] caused the camera to snap in one frame when releasing aim with any weapon.
[*][b]Fixed On-Foot Default Pitch[/b]: Resolved custom view-mode pitch arrays and [code]PullAroundSettings[/code] on [code]camFollowPedCameraMetadata[/code], enabled pitch pull-around when [code]Override Default Pitch[/code] is active, and applied relative pitch immediately in real time.
[*][b]Fixed Third-Person Aiming FOV[/b]: Anchored [code]ShouldApplyWeaponFov[/code] resolution across all [b]87[/b] third-person ped aiming cameras ([code]PedAim[/code], cover, melee, assisted aim / run & gun), auto-enables [code]Override Default Pitch[/code] when adjusting the pitch slider, and prevents stale [code]WeaponFovDefault[/code] settings from blocking [code]Aiming Field Of View[/code].
[*][b]Fixed Reset, Keybind & Share-Code Bugs[/b]: Resetting/reloading settings no longer re-enables [code]Override Default Pitch[/code], binding the [code]0[/code] key ([code]KEY_0[/code]) persists across restarts, key-capture ignores open-key conflicts and self-capture, [code]CC3:[/code] share codes now include Default Pitch & offsets, and cutscenes no longer trigger false view-mode releases.
[*][b]Fixed Camera Shake After Reset[/b]: Reset actions immediately stop any active mod-started camera shake instead of leaving [code]HAND_SHAKE[/code] running.
[*][b]Memory & Thread-Safety Hardening[/b]: Added bounds and readability validation across metadata pool/hash-list/vehicle/dump readers, synchronized D3D11 overlay teardown and logging, and made language state atomic across threads.
[/list]

[line]

[size=5][b]Features & Numbers[/b][/size]

[list]
[*][b]On-Foot Third Person[/b]: Field of View ([b]20-110 deg[/b] across [b]18[/b] ped follow states: walk, sprint, stealth, cover, swim), Follow Distance ([b]0.0-4.0[/b]), Pivot Offset ([b]-1.0 to +1.0[/b]), Tilt Limits Up/Down ([b]0-89 deg[/b]), Override Default Pitch / Default Pitch ([b]-45 to +45 deg[/b]), Keep FOV While Aiming, plus separate While Aiming FOV ([b]0-110 deg[/b]), Horizontal Origin ([b]-1.0 to +1.0[/b]), and Follow Distance ([b]0.0-4.0[/b]).
[*][b]On-Foot First Person[/b]: Field of View ([b]20-110 deg[/b]), View Offset X ([b]-0.5 to +0.5 m[/b]), Tilt Limits Up/Down ([b]0-89 deg[/b]), Unarmed Reticle ([b]3[/b] states: [code]Default[/code] / [code]Always[/code] / [code]Never[/code]), Camera Shake ([b]0-300%[/b]).
[*][b]Vehicle Third Person[/b]: Field of View ([b]20-110 deg[/b]), Follow Distance ([b]0.0-4.0[/b]), Pivot Offset ([b]-2.0 to +2.0[/b]), Pivot Scale ([b]0.0-2.0[/b]), Follow Zoom ([b]0-3[/b]: Off / Near / Med / Far), Tilt Limits Up/Down ([b]0-89 deg[/b]), Camera Shake ([b]0-300%[/b]).
[*][b]Vehicle First Person[/b]: Field of View ([b]20-110 deg[/b]), View Offset X ([b]-0.5 to +0.5 m[/b]), View Offset Z ([b]-0.5 to +0.5 m[/b]), Tilt Limits Up/Down ([b]0-89 deg[/b]), Keep First Person In Water, Keep First Person When Wrecked.
[*][b]Weapons (Aiming FOV)[/b]: [b]11[/b] per-class sliders ([b]0-110 deg[/b]) across [b]31[/b] aiming/scope cameras: Default (pistols/SMG/rifles/MG), Hip Fire, RPG / Launchers, Shotgun, Thrown, Melee / Animals, Digiscanner, Jerry Can, Sniper, Sniper (Low Zoom), and Other Scopes / Aim.
[*][b]Extra Cameras[/b]: Parachute FOV ([b]0-110 deg[/b]) & Follow Distance ([b]0.0-4.0[/b]) across [b]2[/b] parachute cameras, plus Drive-By / Vehicle Weapon Aiming FOV ([b]0-110 deg[/b]) across [b]36[/b] vehicle aim cameras.
[*][b]Share Preset Code (No File Needed)[/b]: Export settings as a compact [code]CC3:...[/code] clipboard code and import [code]CC1:[/code] / [code]CC2:[/code] / [code]CC3:[/code] codes without overwriting your keybinds or language.
[*][b]10 Languages[/b]: English, Turkish, Spanish, Russian, Arabic (Egyptian), Chinese, Japanese, German, Portuguese, and Indonesian (with DirectWrite rendering for Arabic, CJK, and accented Latin).
[*][b]Customizable UI[/b]: [b]8[/b] theme presets, custom RGB ([b]0-255[/b]), and [b]9[/b] rebindable keys (no numpad required; default open keys [code]-[/code] and [code]F8[/code]).
[/list]

[line]

[size=5][b]Supported Languages[/b][/size]

All [b]10[/b] languages are built directly into the mod ([code]Settings > Language[/code]):

[list]
[*][b]English[/b]: This mod supports English.
[*][b]Türkçe (Turkish)[/b]: Bu mod Türkçe dilini destekler.
[*][b]Español (Spanish)[/b]: Este mod está disponible en español.
[*][b]Русский (Russian)[/b]: Этот мод поддерживает русский язык.
[*][b]العربية المصرية (Egyptian Arabic)[/b]: المود ده بيدعم اللغة العربية المصرية.
[*][b]中文 (Chinese)[/b]: 此模组支持简体中文。
[*][b]日本語 (Japanese)[/b]: このMODは日本語に対応しています。
[*][b]Deutsch (German)[/b]: Diese Mod unterstützt Deutsch.
[*][b]Português (Portuguese)[/b]: Este mod tem suporte para português.
[*][b]Bahasa Indonesia (Indonesian)[/b]: Mod ini mendukung Bahasa Indonesia.
[/list]

[line]

[size=5][b]Screenshots[/b][/size]

[list]
[*][b]Mod UI[/b]: [url=Docs/Screenshots/1_Mod%20ui.webp]1_Mod ui.webp[/url]
[*][b]On-Foot Third Person[/b]: [url=Docs/Screenshots/1_3rdprsn.webp]1_3rdprsn.webp[/url]
[*][b]UI Colour Options[/b]: [url=Docs/Screenshots/3_ui%20color%20option.webp]3_ui color option.webp[/url]
[*][b]After Colour Change[/b]: [url=Docs/Screenshots/4_ui%20color%20option-after%20change.webp]4_ui color option-after change.webp[/url]
[*][b]Key Bindings[/b]: [url=Docs/Screenshots/5_key%20bind%20options.webp]5_key bind options.webp[/url]
[*][b]Mod Settings[/b]: [url=Docs/Screenshots/6_modsettings.webp]6_modsettings.webp[/url]
[*][b]Turkish / Russian / Egyptian Arabic[/b]: [url=Docs/Screenshots/7_lang_turkey.webp]7_lang_turkey.webp[/url] | [url=Docs/Screenshots/8_lang_ru.webp]8_lang_ru.webp[/url] | [url=Docs/Screenshots/9_lang_egyptian%20arabic.webp]9_lang_egyptian arabic.webp[/url]
[/list]

[line]

[size=5][b]Installation[/b][/size]

[olist]
[*]Install [b]ScriptHookV[/b] matching your GTA V Legacy version.
[*]Place [code]CamControl.asi[/code] in your [b]GTA V root folder[/b] (next to [code]GTA5.exe[/code]).
[*]Launch the game. All mod data files ([code]CamControl.ini[/code], [code]CamControl.log[/code], and optional [code]lang_<code>.txt[/code] overrides) are automatically stored inside [code]GTA V\scripts\Cam Control\[/code].
[*]Press [b][code]-[/code][/b] or [b][code]F8[/code][/b] in game to open the menu.
[/olist]

[line]

[size=5][b]Game Version Support[/b][/size]

[list]
[*][b]Works on the latest GTA V Legacy version.[/b]
[*]Also works starting from [b]v1.0.3717.0 ("A Safehouse in the Hills" Update)[/b] or older — at least [b]v1.0.3717.0[/b] is recommended.
[*][b]GTA V Enhanced Edition[/b]: No Enhanced Edition build is provided because the author does not own Enhanced Edition on PC.
[*]If the mod does not work on your game version or setup, please report it in the comments or open an issue on GitHub ([url=https://github.com/akaSensin/Cam-control]akaSensin/Cam-control[/url]) and attach your [code]CamControl.log[/code] along with your game store/platform and exact game version.
[/list]

[line]

[size=5][b]Antivirus / VirusTotal & Open Source[/b][/size]

[list]
[*]Unsigned C++ [code].asi[/code] mods that read and write game memory can sometimes trigger [b]2 to 5 false-positive flags out of ~70 vendors[/b] on VirusTotal. This is normal for ScriptHookV [code].asi[/code] plugins.
[*]This project is [b]100% open source[/b] under GPL v3: you can inspect the source code yourself and compile it with Visual Studio / MSBuild ([code]CamControl.sln[/code], [code]Release | x64[/code]).
[/list]

[line]

[size=5][b]Rockstar Terms of Service[/b][/size]

No original Rockstar game files (such as [code]cameras.ymt[/code] or extracted game XMLs) are shipped or shared in this repository or in any release, in respect of Rockstar Terms of Service.

[line]

[size=5][b]License[/b][/size]

Licensed under the [b]GNU General Public License v3.0[/b] — see [url=LICENSE]LICENSE[/url].
