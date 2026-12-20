# How to Control 3D Models with ArkGraphics 3D

HarmonyOS smart watch codelab that loads an animated glTF model (a blooming lotus flower) with ArkGraphics 3D, renders it in a `Component3D`, and controls it from buttons: enable/disable the model's animation, start, pause, rotate the scene root 45 degrees on X, and move it up or down by 2 units. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model |
| SDK | Compatible HarmonyOS 5.1.0(18); no `targetSdkVersion` set (`build-profile.json5`) |
| Kits | ArkGraphics 3D (`Scene`, `Camera`, `Animation`, `SceneResourceFactory`, `EnvironmentBackgroundType`), ArkUI (`AnimatorResult`, `AnimatorOptions`), Performance Analysis Kit |
| Permissions | None |
| Third-party packages | None |
| Assets | glTF model in `rawfile/gltf/flower/` (about 23 MB with textures), CC-BY-4.0 |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Entry page; hosts `ArkGraphics` in a `RelativeContainer` |
| `entry/src/main/ets/pages/ArkGraphics.ets` | Loads the scene, creates the camera, `Component3D` and the control buttons |
| `entry/src/main/ets/utils/Constant.ets` | `Constants`: sizes, `ANIMATION_OPTION`, strings; many entries (helmet, cube paths, colors) are unused leftovers |
| `entry/src/main/ets/utils/Logger.ets` | hilog wrapper, domain `0xFF00`, prefix `[Sample_Graphics3d]` |
| `entry/src/main/resources/rawfile/gltf/flower/` | `scene.gltf`, `scene.bin`, `textures/`, `license.txt` |

## How the scene is driven

- `Scene.load($rawfile('gltf/flower/scene.gltf'))` runs in `aboutToAppear`; the camera is created with `createCamera({ name: 'Camera' })` and a white `clearColor`, and the environment background is `BACKGROUND_NONE`.
- Animation controls use `scene.animations[0]`; buttons return early when the scene has no animation.
- Rotate and move act on the node at `Sketchfab_Scene/Sketchfab_model/root/GLTF_SceneRootNode`. A different model needs a different node path. Rotate sets an absolute quaternion, so repeated taps do not add up.
- `onPageHide` destroys the scene and drops the camera.

## Build and run

1. Open the repository root in DevEco Studio 5.1.0 or later.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- Keep `rawfile/gltf/flower/license.txt` with the model: CC-BY-4.0 requires crediting the author (theruletik on Sketchfab). Any new model needs its own license file.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS` (the 3D model keeps its CC-BY-4.0 license).
