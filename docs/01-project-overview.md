# 01 — Project Overview

## Vision & Theme

**Sunbane** is a dark, 3D, first-person horror stealth-puzzle adventure set in a medieval vampire palace **"in a world where light can kill."** Built for the **EXE Competition**, the game combines tense line-of-sight stealth, lethal light hazards, tactile mirror-and-laser reflection puzzles, and obstacle manipulation within an atmospheric stone castle environment.

## Core Gameplay Pillars

1. **Stealth & Tension**
   - Patrolling enemies (`Paladin` and `Vampire` archetypes) scan corridors using a 3D vision cone restricted by range, vertical height, horizontal angle, and wall occlusion.
   - Being seen fills a directional detection meter faster the closer the player is; breaking line of sight decays it back down.
2. **Deadly Light Hazards**
   - Areas tagged `LightArea` drain the player's health continuously (`50` HP/s by default from `100` max HP).
   - Active laser beams (`LaserBeam`) kill the player instantly on contact.
3. **Mirror & Laser Puzzles**
   - Continuous raycast laser emitters bounce up to `10` times off `Mirror`-tagged surfaces.
   - Players rotate (`RotateMirror`) or slide (`SlidingMirror`) mirrors to clear paths or turn deadly beams against patrolling vampires.
4. **Physical Obstacle Pushing**
   - Players push barrels (`BarrelPush`) and heavy boxes (`BoxPush`) to reposition cover or solve spatial locks where boxes snap permanently inside `StopArea` triggers.
5. **Four-Phase Narrative Voice-Over**
   - Guided audio storytelling (`Intro`, `Phase2`, `Phase3`, `Phase4`) pauses the background soundtrack temporarily so narrative cues remain clear as the player progresses toward the `Final` trigger.

## Controls

| Action | Input | Script |
|---|---|---|
| Move | `W` `A` `S` `D` | `FirstPersonController` / `StarterAssetsInputs` |
| Look | Mouse | `FirstPersonController` / `StarterAssetsInputs` |
| Sprint | `Left Shift` | `FirstPersonController` / `StarterAssetsInputs` |
| Jump | `Space` | `FirstPersonController` / `StarterAssetsInputs` |
| Rotate mirror (stepped) | `Q` / `E` | `RotateMirror` |
| Slide mirror (continuous) | Hold `Q` / `E` | `SlidingMirror` |
| Push barrel | `E` | `BarrelPush` |
| Push box | Hold `W` + press `E` | `BoxPush` |
| Skip opening video | `Space` | `VideoSceneLoader` |
| Pause / resume | `Esc` | `PauseMenu` |

## Win & Lose Conditions

### Win Condition
- Entering a trigger collider tagged `Final` invokes `PlayerHealth.Won()`:
  - Destroys the enemy indicator UI (`EnemyIndecatorUI`) and clears the active HUD Canvas.
  - Renders a full-screen `greenYellow` overlay displaying **"You Won"**.
  - After **2 seconds**, transitions back to `MainMenu`.

### Lose Conditions
Any of the following calls `Die()` (in `PlayerHealth` or `EnemyVision`):
- Staying inside a `LightArea` trigger until `currentHealth <= 0`.
- Touching any raycast-generated cylinder tagged `LaserBeam`.
- Allowing an enemy's `detection` meter to reach `detectionMax` (`100`).

On death:
- Background music pauses and `Gameover.wav` plays.
- Existing HUD elements are destroyed and replaced by a full-screen red overlay displaying **"Keep Zero Contact"**.
- After **2 seconds**, the `ReloadGame` scene loads so the player can retry or return to the menu.

## Repository Folder Overview

| Folder | Purpose | Key Contents |
|---|---|---|
| `CRMW-game/` | Unity 6000.1.13f1 source project | `Assets/` (scenes, scripts, prefabs, materials, audio, video, animations, textures), `Packages/`, `ProjectSettings/`, `.vsconfig`, and URP `*CommandBuffer.cs` files. |
| `Blender/` | 3D authoring sources | `Enviroment.blend`/`.fbx`, `Original_Game_Palace.blend`/`.fbx`, and `Vlad-Game/` (palace variant + 25 4K PBR PNG textures). |
| `SunBane/` | Playable Windows x64 build | `CRMW game.exe`, `UnityPlayer.dll`, `UnityCrashHandler64.exe`, `D3D12/`, `MonoBleedingEdge/`, `CRMW game_Data/`, and burst debug info (175 files). |
| `Media/` | Promotional & intro video | `Intro.mp4` (exact duplicate of `Opening.mp4`, deduplicated in Git LFS) and `PalaceView.mkv` palace showcase. |
| `docs/` | Full project documentation | This 8-file technical and design documentation suite. |
