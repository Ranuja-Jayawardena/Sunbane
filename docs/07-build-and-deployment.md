# 07 — Build & Deployment

## Prerequisites

- **Git** and **[Git LFS](https://git-lfs.com/)** (`git lfs version`)
- **Windows x64** (required to run the prebuilt Direct3D 12 build in `SunBane/`)
- **Unity Hub** + **Unity `6000.1.13f1`** (only needed to edit or rebuild `CRMW-game/`)

## 1. Cloning the Repository (with Git LFS)

```bash
git lfs install
git clone https://github.com/Ranuja-Jayawardena/Sunbane.git
cd Sunbane
git lfs pull
```

> Without `git lfs pull`, `.mp4`, `.mkv`, `.resS`, and `.resource` files will remain small ~134-byte text pointer files and neither the intro video nor the Windows build will work.

## 2. Running the Prebuilt Windows Game

After pulling LFS files, open the `SunBane/` folder and double-click **`CRMW game.exe`**.

### Contents of `SunBane/`
| Item | Purpose |
|---|---|
| `CRMW game.exe` | Main Windows x64 executable |
| `UnityPlayer.dll` | Unity engine runtime |
| `UnityCrashHandler64.exe` | Crash reporting helper |
| `D3D12/D3D12Core.dll` | Direct3D 12 runtime library |
| `MonoBleedingEdge/` | Mono .NET scripting runtime (`mono-2.0-bdwgc.dll` + BCL) |
| `CRMW game_Data/` | Compiled scenes (`level0`–`level3`), `sharedassets*.assets/.resS/.resource`, `Managed/` DLLs, `app.info`, `boot.config` |
| `CRMW game_BurstDebugInformation_DoNotShip/` | Burst compiler metadata generated during build |

## 3. Building from Source in Unity

1. Launch **Unity Hub** → **Add project from disk** → select `CRMW-game/`.
2. Open with **Unity `6000.1.13f1`**. Wait for package import and library compilation to finish.
3. Open **File → Build Profiles** (Windows x64) and verify scene order:
   1. `Assets/Scenes/OpeningVideo.unity`
   2. `Assets/Scenes/MainMenu.unity`
   3. `Assets/Scenes/SampleScene.unity`
   4. `Assets/Scenes/ReloadGame.unity`
4. Click **Build** and select an output directory outside `CRMW-game/Assets/` (e.g., update `SunBane/`).

## 4. Repository Storage & Git LFS Policy

| File Pattern | Tracked By | Reason |
|---|---|---|
| `*.mp4` | Git LFS | Opening cinematic (`Opening.mp4`, `Media/Intro.mp4` — deduped to 1 copy, 155.5 MB) |
| `*.mkv` | Git LFS | `Media/PalaceView.mkv` (46.9 MB) |
| `*.resS` | Git LFS | Unity build streaming resources (`sharedassets2.assets.resS` = 241.8 MB) |
| `*.resource` | Git LFS | Built media archives (`sharedassets0.resource` deduped with `Opening.mp4`) |
| `Blender/Enviroment.fbx` | Git LFS | Standalone exported environment mesh (81.17 MB); path-scoped so `Original_Game_Palace.fbx` still deduplicates |
| `*.png`, `*.exr`, `*.jpg`, other `*.fbx`, `*.blend` | Standard Git | All < 100 MB; enables 1.26 GB blob deduplication between `CRMW-game/` and `Blender/` |
| `*.blend1`, `CRMW-game/Library/` etc. | `.gitignore` | Auto-backups and regenerable Unity caches |

Total Git LFS footprint is approximately **~537 MB**, comfortably within GitHub's 1 GB free LFS storage quota.

## 5. Troubleshooting

| Issue | Likely Cause | Fix |
|---|---|---|
| Game crashes or shows black screen on launch | LFS pointers not pulled (`sharedassets2.assets.resS` / `sharedassets0.resource` are ~134 bytes) | Run `git lfs install` and `git lfs pull` inside the repo root |
| `OpeningVideo` skips or stays blank | `Opening.mp4` LFS object missing | Verify `CRMW-game/Assets/Video/Opening.mp4` is ~163 MB, not 134 bytes |
| Unity prompts to upgrade project | Wrong Unity editor version | Install and open specifically with `6000.1.13f1` |
| Enemy sees player through walls | Wall object missing layer `Enviroment` | Assign wall mesh/collider to Layer 7 (`Enviroment` — exact spelling) |
| Keyboard controls unresponsive | Active Input Handling mismatch | Confirm Input System package (`1.14.0`) is imported and `InputSystem_Actions.inputactions` is assigned in Project Settings |
| `Esc` does not open Pause Menu | Special narrative audio clip is playing | Intentional behavior in `PauseMenu.cs`; wait for the voice-over clip to finish |
