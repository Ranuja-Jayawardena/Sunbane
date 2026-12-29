# 03 — Technologies & Stack

All versions below are verified directly from `CRMW-game/Packages/manifest.json`, `CRMW-game/ProjectSettings/`, and the shipped build metadata in `SunBane/`.

## Engine & Runtime

| Technology | Version / Value | Source / Evidence |
|---|---|---|
| **Unity Engine** | `6000.1.13f1` (Unity 6.1, rev `418bd0acaa6b`) | `CRMW-game/ProjectSettings/ProjectVersion.txt` |
| **Scripting Backend** | C# on MonoBleedingEdge (`mono-2.0-bdwgc.dll`) | `SunBane/MonoBleedingEdge/EmbedRuntime/` |
| **Graphics API** | Direct3D 12 (`D3D12Core.dll`), multi-threaded gfx jobs (`gfx-enable-gfx-jobs=1`, `gfx-threading-mode=6`) | `SunBane/D3D12/`, `SunBane/CRMW game_Data/boot.config` |
| **Target Platform** | Windows x64 (`CRMW game.exe`) | `SunBane/` |
| **Color Space** | Linear (`m_ActiveColorSpace: 1`) | `CRMW-game/ProjectSettings/ProjectSettings.asset` |
| **Default Resolution** | `1024 × 768` (windowed default configured in PlayerSettings) | `CRMW-game/ProjectSettings/ProjectSettings.asset` |

## Unity Packages (`manifest.json`)

| Package | Version | Role in Sunbane |
|---|---|---|
| `com.unity.render-pipelines.universal` | `17.1.0` | URP rendering pipeline, RenderGraph, custom post-processing |
| `com.unity.inputsystem` | `1.14.0` | Modern action-based keyboard & mouse input (`StarterAssets.inputactions`, `InputSystem_Actions.inputactions`) |
| `com.unity.ai.navigation` | `2.0.8` | `NavMeshSurface` baking and `NavMeshAgent` patrol pathfinding |
| `com.unity.postprocessing` | `3.5.0` | Post-processing stack support alongside URP volumes |
| `com.unity.timeline` | `1.8.7` | Timeline sequencing support |
| `com.unity.ugui` | `2.0.0` | Canvas UI and TextMesh Pro (`TMPro`) HUD/menus |
| `com.unity.visualscripting` | `1.9.7` | Installed Unity package |
| `com.unity.test-framework` | `1.5.1` | Unity Test Framework |
| `com.unity.ide.visualstudio` | `2.0.23` | Visual Studio integration (`.vsconfig`) |
| `com.unity.ide.rider` | `3.0.36` | JetBrains Rider integration |
| `com.unity.collab-proxy` | `2.8.2` | Unity Version Control proxy package |
| `com.unity.modules.video` | `1.0.0` | `VideoPlayer` component for `OpeningVideo.unity` |

## Rendering Pipeline & Root CommandBuffers

- **Universal Render Pipeline (URP 17.1.0):** Configured via `Assets/New Universal Render Pipeline Asset.asset` and `Assets/New Universal Render Pipeline Asset_Renderer.asset`.
- **Custom Post-Processing:** Implemented with `NewPostProcessEffectRendererFeature.cs` (`ScriptableRendererFeature` executing at `RenderPassEvent.AfterRenderingPostProcessing` with RenderGraph & Compatibility Mode paths) and `NewPostProcessEffectVolumeComponent.cs` (`VolumeComponent`, `IPostProcessComponent`).
- **Auto-Generated SRP Wrapper Files:** The six `*CommandBuffer.cs` files inside `CRMW-game/` (`ComputeCommandBuffer.cs`, `IBaseCommandBuffer.cs`, `IComputeCommandBuffer.cs`, `IRasterCommandBuffer.cs`, `IUnsafeCommandBuffer.cs`, `RasterCommandBuffer.cs`, `UnsafeCommandBuffer.cs`) are Unity-generated RenderGraph CommandBuffer reflection wrappers.

## Input & Character Controller

- Built on **Unity Starter Assets (First Person Controller) 1.3** adapted with custom footstep audio, step offset (`1f`), slope limit (`45f`), and Cinemachine camera target pitch clamping (`-70°` to `+70°`).
- Input assets live under `CRMW-game/Assets/Texuters/` (`InputSystem_Actions.inputactions`, `StarterAssets.inputactions`, `StarterAssets.inputsettings.asset`).
- Several gameplay interaction scripts (`RotateMirror`, `SlidingMirror`, `BarrelPush`, `BoxPush`, `PauseMenu`, `VideoSceneLoader`) poll `Keyboard.current` directly from `UnityEngine.InputSystem`.

## 3D Authoring & Media Pipeline

- **Blender:** Authors castle architecture (`Enviroment.blend`, `Original_Game_Palace.blend`, `Vlad-Game/Original_Game_Palace.blend`) and medieval props (`.blend` files imported directly into Unity `Assets/Prefabs/`).
- **FBX Exchange:** Exports palace environments (`Enviroment.fbx`, `Original_Game_Palace.fbx`) for Unity scene layout.
- **Mixamo:** Character meshes and skeletal animations for the patrolling enemy (`Paladin J Nordstrom`) and vampire (`Vampire A Lusth`).
- **4K PBR Textures:** Diffuse (`diff`), OpenGL Normal (`nor_gl`), Roughness (`rough`/`roughness`), Ambient Occlusion (`ao`), Displacement (`disp`), Metallic (`metal`/`metallic`), and Alpha/Opacity maps in `.png`, `.jpg`, and `.exr` formats.
- **Audio & Video:** Uncompressed `.wav` audio clips for ambience, voice-overs, and SFX; H.264 `.mp4` opening cinematic (`Opening.mp4` / `Media/Intro.mp4`) and `.mkv` palace preview (`Media/PalaceView.mkv`).

## Version Control & Asset Storage Strategy

- **Git + Git LFS:** Configured at the repository root via `.gitattributes`:
  ```gitattributes
  *.mp4 filter=lfs diff=lfs merge=lfs -text
  *.mkv filter=lfs diff=lfs merge=lfs -text
  *.resS filter=lfs diff=lfs merge=lfs -text
  *.resource filter=lfs diff=lfs merge=lfs -text
  Blender/Enviroment.fbx filter=lfs diff=lfs merge=lfs -text
  ```
- **Why PNG/general FBX/BLEND/EXR are NOT in LFS:** The original Unity project already stored all 4K textures and models as standard Git blobs (all < 100 MB). Keeping them out of LFS allows **Git blob deduplication** across `CRMW-game/Assets/Texuters/` and `Blender/Vlad-Game/textures/` (plus `Original_Game_Palace.fbx`), saving **~1.26 GB** of duplicate storage. Only the standalone large export `Blender/Enviroment.fbx` (81.17 MB) is tracked individually via LFS, keeping total LFS usage at **~537 MB** — comfortably under GitHub's **1 GB free LFS quota**.
- **LFS Deduplication:** `CRMW-game/Assets/Video/Opening.mp4`, `Media/Intro.mp4`, and `SunBane/CRMW game_Data/sharedassets0.resource` all share the identical SHA-256 hash (`fbe9246fdea789658837234c1f3c8d98fa1af3309d4c51c6ac1ef9404d23e78a`, 155.5 MB), so Git LFS stores and transfers only **one copy**.
