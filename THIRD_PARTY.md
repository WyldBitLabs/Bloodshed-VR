# Credits and third-party notices

Bloodshed VR is a free, unofficial mod for [Bloodshed](https://store.steampowered.com/app/2747550/Bloodshed/) by com8com1 Software and Headup. The game and its artwork belong to their respective owners. The images here show the mod running in the game. Install the original game through Steam.

The **0.3.5 Windows x64** release contains the Bloodshed VR plugin and the components below. The third-party components keep their own terms. See the release ZIP for full license texts, copyright notices and source archives. This page does not grant a blanket license for the bundle.

## VR bridge

Thank you to Astien for `OpenXR.dll` and to King-EJ for making it available through the [Unity VR Mod Kit](https://github.com/King-EJ/UNITY-VR-MOD-KIT/releases/tag/UNITY_VR_MOD_KIT). The bridge is included unchanged. Its license restricts use and redistribution to free, non-commercial purposes and requires the license to accompany redistribution.

The original notice is in `GameRoot/BepInEx/plugins/BloodshedVR/OpenXR_bridge_LICENSE.txt`, alongside `LICENSE-Bepinex.txt`. The relevant part for the bridge is the section headed “License for OpenXR.dll”. The notice also describes other software from the upstream package. This release does not include MousePI_VR, bHaptics, ViGEmBus or Unity game assemblies.

## Loader and runtime

The runtime files come from [BepInEx for Unity IL2CPP, Windows x64, build 794](https://builds.bepinex.dev/projects/bepinex_be/794/BepInEx-Unity.IL2CPP-win-x64-6.0.0-be.794%2B54792c7.zip). The original archive's SHA-256 is `0db23e255f957d8c8e1eb5fa4c3a02487b14b9440eb2864abf30e9ec76ca1f60`.

| Component | Upstream source | Files under `ThirdParty/` |
|---|---|---|
| BepInEx 6.0.0-be.794 | [BepInEx 54792c7](https://github.com/BepInEx/BepInEx/tree/54792c7c5050542a8ae33ff1b4039c49a1fcf99f) | `Licenses/BepInEx.txt`, `Source/BepInEx-source.zip` |
| UnityDoorstop 4.6.0 | [NeighTools v4.6.0](https://github.com/NeighTools/UnityDoorstop/tree/v4.6.0) | `Licenses/UnityDoorstop.txt`, `Source/UnityDoorstop-source.zip` |
| Il2CppInterop 1.6.0-ci.1191 | [Il2CppInterop 0d422e3](https://github.com/BepInEx/Il2CppInterop/tree/0d422e3339dc68af78ed8c34361f551bf91717b7) | `Licenses/Il2CppInterop.txt` including the GPL text, `Source/Il2CppInterop-source.zip` |
| .NET runtime 6.0.7 | [dotnet/runtime v6.0.7](https://github.com/dotnet/runtime/tree/v6.0.7) | `Licenses/dotnet.txt`, `Licenses/dotnet-THIRD-PARTY-NOTICES.txt` |

The three source ZIPs contain upstream source code and build files for the linked revisions. Compiled Unity and IL2CPP reference DLLs are omitted. Use the linked upstream trees for the original build references. The installer files are separate, unmodified libraries. You can replace them independently. Nothing in this guide restricts modification or reverse engineering for debugging changes to the LGPL libraries.

## Additional components

Each entry links to its upstream project. The filenames below are in `ThirdParty/Licenses/` in the release ZIP.

| Project | License and copyright notices |
|---|---|
| [HarmonyX](https://github.com/BepInEx/HarmonyX/tree/v2.10.2) and [Harmony](https://github.com/pardeike/Harmony) | `HarmonyX.txt`, `Harmony.txt` |
| [MonoMod](https://github.com/MonoMod/MonoMod) including RuntimeDetour, Utils, Backports and ILHelpers | `MonoMod.txt`, `MonoMod.Backports.txt`, `MonoMod.ILHelpers.txt` |
| [Mono.Cecil](https://github.com/jbevain/cecil/tree/0.11.4) including Rocks, Mdb and Pdb | `Mono.Cecil.txt` |
| [Dobby](https://github.com/BepInEx/Dobby/tree/v1.0.5) | `Dobby.txt` |
| [Cpp2IL](https://github.com/SamboyCoding/Cpp2IL/tree/e57e5d5f1ccf7e59ee8e6ef90c4d267a2ab84d5b) including LibCpp2IL, StableNameDotNet and WasmDisassembler | `Cpp2IL.txt` |
| [AsmResolver](https://github.com/Washi1337/AsmResolver) including DotNet, PE and PE.File | `AsmResolver.txt` |
| [AssetRipper.CIL](https://github.com/AssetRipper/AssetRipper.CIL) and [AssetRipper.Primitives](https://github.com/AssetRipper/AssetRipper.Primitives) | `AssetRipper.CIL.txt`, `AssetRipper.Primitives.txt` |
| [Disarm](https://github.com/SamboyCoding/Disarm) and [Iced](https://github.com/icedland/iced) | `Disarm.txt`, `Iced.txt` |
| [Capstone.NET](https://github.com/9ee1/Capstone.NET) and [Capstone](https://github.com/capstone-engine/capstone) | `Capstone.txt`, `Capstone-native.txt` |
| [TerraFX.Interop.Windows](https://github.com/terrafx/terrafx.interop.windows) | `TerraFX.txt` |
| [SemanticVersioning](https://github.com/adamreeve/semver.net) | `SemanticVersioning.txt` |

Keep the corresponding license files and notices with any permitted redistribution. `SHA256SUMS.txt` inside the ZIP lists file hashes for the complete package, excluding that manifest itself.
