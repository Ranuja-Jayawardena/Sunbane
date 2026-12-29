# 05 — Assets & 3D Pipeline

## Blender → Unity Pipeline

```mermaid
flowchart LR
    A["Blender/*.blend<br/>(Source Modeling & UV)"] --> B["FBX Export<br/>(Enviroment.fbx, Original_Game_Palace.fbx)"]
    C["Blender/Vlad-Game/textures/<br/>(25 x 4K PBR PNG Maps)"] --> D["CRMW-game/Assets/Texuters/<br/>(Identical Git Blobs - Deduped)"]
    B --> E["CRMW-game/Assets/Prefabs/<br/>(Direct .blend Props & Palace FBX)"]
    D --> F["CRMW-game/Assets/Materials/<br/>(9 URP PBR Materials)"]
    E --> G["CRMW-game/Assets/Scenes/SampleScene.unity"]
    F --> G
```

## 1. Blender Source Files (`Blender/`)

| File | Size | Notes |
|---|---|---|
| `Blender/Enviroment.blend` | 41.37 MB | Main environment source scene |
| `Blender/Enviroment.fbx` | 81.17 MB | Exported environment mesh (tracked in Git LFS) |
| `Blender/Original_Game_Palace.blend` | 6.03 MB | Palace source model |
| `Blender/Original_Game_Palace.fbx` | 0.23 MB | Exported palace FBX |
| `Blender/Vlad-Game/Original_Game_Palace.blend` | 1.71 MB | Variant palace blend file |
| `Blender/Vlad-Game/Original_Game_Palace.fbx` | 0.63 MB | Exact match to `CRMW-game/Assets/Prefabs/Original_Game_Palace.fbx` (deduped) |
| `Blender/Vlad-Game/textures/*.png` | 1,261 MB (25 files) | Exact matches to `CRMW-game/Assets/Texuters/*.png` (deduped) |

> `*.blend1` automatic Blender backup files are intentionally excluded via `.gitignore`.

## 2. Core 4K PBR Environment Textures

Five full 4K PBR texture sets (each containing `ao`, `diff`, `disp`, `nor_gl`, and `rough` PNG maps) are shared identically between `Blender/Vlad-Game/textures/` and `CRMW-game/Assets/Texuters/`:

| Set Name | Maps Included | Approximate Total Size |
|---|---|---|
| `castle_brick_07` | AO, Diffuse, Displacement, Normal (GL), Roughness | ~286.6 MB |
| `ceramic_roof_01` | AO, Diffuse, Displacement, Normal (GL), Roughness | ~256.1 MB |
| `monastery_stone_floor` | AO, Diffuse, Displacement, Normal (GL), Roughness | ~227.8 MB |
| `stone_brick_wall_001` | AO, Diffuse, Displacement, Normal (GL), Roughness | ~267.9 MB |
| `worn_planks` | AO, Diffuse, Displacement, Normal (GL), Roughness | ~222.8 MB |

Plus quick legacy/base textures: `Brick.jpg`, `Ground.jpg`, `Ground 1.jpg`, `Stone.jpg`.

## 3. Prefabs & Prop PBR Textures

`CRMW-game/Assets/Prefabs/` contains Unity prefabs (`PlayerCapsule.prefab`, `EnemyIndecatorUI.prefab`), `Original_Game_Palace.fbx`, and **16 medieval `.blend` props** (paired with 4K `.jpg`/`.png`/`.exr` PBR maps inside `Assets/Texuters/PrefabTextures/`):

- **Furniture & Architecture:** `ClassicNightstand_01_4k.blend`, `folding_wooden_stool_4k.blend`, `gallinera_table_4k.blend`, `GothicCabinet_01_4k.blend`, `GothicCommode_01_4k.blend`, `painted_wooden_cabinet_4k.blend`, `round_wooden_table_02_4k.blend`, `vintage_cabinet_01_4k.blend`, `WoodenTable_03_4k.blend`
- **Interactive & Hero Props:** `Lantern_01_4k.blend`, `ornate_mirror_01_4k.blend`, `treasure_chest_4k.blend`, `wine_bottles_01_4k.blend 1.blend`, `wooden_barrels_01_4k.blend`, `wooden_crate_01_4k.blend`, `wooden_crate_02_4k.blend 1.blend`

### Materials (`CRMW-game/Assets/Materials/`)
`Brick_2.mat`, `Floor.mat`, `Glass.mat`, `Ground.mat`, `Lantern_01_brass.mat`, `Lantern_01_glass.mat`, `Roof.mat`, `Wall_1.mat`, `Wood.mat`.

## 4. Characters & Animations (`CRMW-game/Assets/Animations/`)

| Character | FBX Assets | Animator Controller | Textures & Materials |
|---|---|---|---|
| **Paladin (Patrol Guard)** | `Paladin J Nordstrom.fbx`, `@Idle.fbx`, `@Swagger Walk.fbx` | `EnemyPatrol.controller` (`isWalking`) | `Paladin_diffuse.png`, `Paladin_normal.png`, `Paladin_specular.png`, `Paladin_MAT.mat` |
| **Vampire (Killable Patrol)** | `Vampire A Lusth (1).fbx`, `@Idle.fbx`, `@Walking.fbx`, `@Zombie Death.fbx` | `vampirecontroller.controller` (`isWalking`, `isDead`) | `Vampire_diffuse.png`, `Vampire_diffuse_transparent.png`, `Vampire_emission.png`, `Vampire_normal.png`, `Vampire_specular.png`, `Vampire_MAT1.mat`, `Vampire_MAT_Transparent.mat` |

## 5. Audio (`CRMW-game/Assets/Audio/`)

| File | Size | Usage |
|---|---|---|
| `NightBackground.wav` | 2.13 MB | Looping background ambiance (`volume = 0.1f`) |
| `Track1.wav` | 1.52 MB | Intro narrative voice-over |
| `Track2.wav` | 0.77 MB | Phase 2 narrative voice-over |
| `Track3.wav` | 0.72 MB | Phase 3 narrative voice-over |
| `Track4.wav` | 0.67 MB | Phase 4 narrative voice-over |
| `Gameover.wav` | 0.96 MB | Game Over sound cue |
| `Walking.WAV` | 0.11 MB | Player footsteps (pitch-randomized) |
| `Pushing (mp3cut.net) (1).wav` | 0.07 MB | Barrel/box push SFX |

## 6. Video & Promotional Media

| File | Size | Storage | SHA-256 Notes |
|---|---|---|---|
| `CRMW-game/Assets/Video/Opening.mp4` | 155.50 MB | Git LFS | Played in `OpeningVideo.unity` |
| `Media/Intro.mp4` | 155.50 MB | Git LFS (deduped) | Byte-identical to `Opening.mp4` (`fbe9246f...`) |
| `Media/PalaceView.mkv` | 46.94 MB | Git LFS | Palace showcase / preview recording |
| `SunBane/CRMW game_Data/sharedassets0.resource` | 155.50 MB | Git LFS (deduped) | Built video asset — byte-identical to `Opening.mp4` |

Other art assets: `CRMW-game/Assets/Resources/Adobe Express - file.jpg`, `CRMW-game/Assets/Red_Arrow_Up.svg.png` (detection arrow icon), and the cover art JPG in `CRMW-game/Assets/`.
