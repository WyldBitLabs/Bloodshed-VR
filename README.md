# Bloodshed VR

**Public Beta 0.3.5** · Windows x64 · Steam · OpenXR · Free, unofficial mod

Face the next wave, glance over your shoulder and keep firing where your right hand points. Bloodshed VR brings stereoscopic 3D, head tracking and motion-controlled aiming to [Bloodshed](https://store.steampowered.com/app/2747550/Bloodshed/). You can change how you turn, adjust weapon alignment and tune the image without taking off your headset.

**[Get the Windows beta](https://github.com/WyldBitLabs/Bloodshed-VR/releases/tag/v0.3.5)** · [Controls and VR settings](CONTROLS.md) · [Report a problem](https://github.com/WyldBitLabs/Bloodshed-VR/issues/new)

| In the game | In the headset menu |
|:---:|:---:|
| [<img src="gameplay.png" alt="One eye looking across a courtyard with a pistol and the game HUD" width="300">](gameplay.png) | [<img src="vr-settings.png" alt="English VR settings with turning, weapon and graphics options" width="535">](vr-settings.png) |

*Captured in Bloodshed during local testing with simulated poses. The left image shows a single eye. The game's own menus and HUD use your game language. VR Settings is in English.*

## Before you start

You need the Steam version of Bloodshed, a 64-bit Windows PC, an active OpenXR runtime and two tracked controllers. The mod uses Direct3D 11 and a right-handed layout. The ZIP includes the loader and OpenXR bridge. The game is sold separately.

## Install

1. Close Bloodshed. In Steam, right-click **Bloodshed → Manage → Browse local files**. Find `Bloodshed.exe`.
2. Download **`BloodshedVR-0.3.5-Windows-x64.zip`** from [Releases](https://github.com/WyldBitLabs/Bloodshed-VR/releases/tag/v0.3.5). GitHub's automatic *Source code* downloads contain the project page and guides.
3. Extract the ZIP to a temporary folder. For a clean installation, copy **the contents of `GameRoot`** into the folder containing `Bloodshed.exe`. Check that `winhttp.dll` is next to the game executable.
4. Connect your headset and wake both controllers. If you use Virtual Desktop, connect to the PC first. Press **Play** in Steam. **Properties → General → Launch Options** can stay empty. Keep any existing options you need.
5. Give the loader time to prepare its files on the first launch. You may need an internet connection. At the warning and title screens, press **A** or the **right trigger** once per prompt. Release the button between prompts.

**Already using mods?** Back up your plugins and configuration first. If you have the matching BepInEx 6 IL2CPP loader (build 794), copy just `GameRoot/BepInEx/plugins/BloodshedVR` to `BepInEx/plugins/`. For a previous working Bloodshed VR installation, replace only `BloodshedVR.dll` in that plugin folder. If a different loader or an unfamiliar `winhttp.dll` is present, check compatibility before overwriting anything.

## Your first run

Menus appear on a virtual screen. Point with your right hand and click with the trigger, or select with the left stick and press **A**. When you take control of your character, the world switches to stereoscopic 3D.

| Action | Controller |
|---|---|
| Move and aim | Move with the left stick. Aim with your right hand and fire with the right trigger. |
| Turn and change weapons | Push the right stick sideways to turn or up and down to switch weapons. |
| Pause or resume | Tap the left grip. |
| Recenter | Look ahead, briefly click both sticks together and release. |
| Open **VR Settings** | Hold both sticks down for **1.2 seconds** or press **F1**. |

**Aiming too high?** Raise **Weapon Pitch** with **+** to lower your aim. If a weapon feels too close, increase **Weapon Distance**. Press **X** to reset one setting or **B** to close the panel. [See all 13 settings and controls](CONTROLS.md).

## Beta coverage and known limitations

- The reference setup uses Steam build `20252490`, Direct3D 11 and a Quest headset with Virtual Desktop. Other controllers, runtimes and game builds need feedback.
- The previous gameplay build ran on a headset. The English 0.3.5 panel passed an in-game check with simulated input. A fresh installation on another PC and the new menu in a headset still need testing.
- Weapons are aimed with the right hand. Some long weapons can feel different near walls. A mirrored left-handed layout is unavailable.
- The game uses pixel art. Texture filtering and render scale can improve clarity, but individual sprites and weapons still show pixels.
- Game updates or other plugins may affect compatibility. Back up your save before trying the beta.

## Troubleshooting and removal

| Symptom | What to try |
|---|---|
| Only the monitor shows the game | Check your active OpenXR runtime, connect the headset and press **F9** to retry. Check the location of `winhttp.dll` and `BepInEx/plugins/BloodshedVR/OpenXR.dll`. |
| The view is flat | Menus use a screen. Resume gameplay and release the right stick button and **F4**. |
| The image is upside down | **F2** flips the game menu. **F3** flips both eye images. |
| Movement stutters | Lower **Render Scale** to 90%, close the panel and check again. |

**Desktop mode.** Press **F9** to toggle VR. To start on the monitor by default, close Bloodshed and set `Enabled = false` under `[Start]` in `BepInEx/config/at.local.bloodshedvr.cfg`.

**Uninstall.** With the game closed, move `BepInEx/plugins/BloodshedVR` outside the game folder. Keep shared loader files if you run other mods. For a previously clean installation, you can also move the loader files added by `GameRoot` out of the game folder. Preserve your settings, backups and any files that were already there.

**[Send feedback](https://github.com/WyldBitLabs/Bloodshed-VR/issues/new)** with the game build, mod version, headset, runtime, controller and steps to reproduce the issue. For alignment issues, include the weapon name. Share only relevant lines from `BepInEx/LogOutput.log` after removing personal details and paths.

## Credits

[Bloodshed](https://store.steampowered.com/app/2747550/Bloodshed/) is developed by com8com1 Software and published by Headup. This independent fan project is unaffiliated with the developers and publisher.

Thanks to [King-EJ](https://github.com/King-EJ/UNITY-VR-MOD-KIT) for the Unity VR Mod Kit, Astien for the OpenXR bridge, and the [BepInEx](https://github.com/BepInEx/BepInEx), [UnityDoorstop](https://github.com/NeighTools/UnityDoorstop), [Il2CppInterop](https://github.com/BepInEx/Il2CppInterop) and [HarmonyX](https://github.com/BepInEx/HarmonyX) contributors.

The bundled OpenXR bridge carries free, non-commercial terms. See [Third-party notices](THIRD_PARTY.md) and the original licenses in the release ZIP.
