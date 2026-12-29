# Sunbane
 
Sunbane is a first-person horror stealth-puzzle game set around a medieval vampire theme, built with Unity. Avoid enemy sight, stay out of harmful light, redirect laser beams with mirrors and reach the final area.
 
## Features
 
- **Stealth:** Enemies have a cone of vision that walls can block. A detection meter fills faster the closer you are and drains when you're out of sight. An on-screen arrow points towards the enemy.
- **Patrolling enemies:** NavMesh-based waypoint patrols with optional wait points.
- **Laser and mirror puzzles:** Beams reflect off mirrors (up to 10 bounces). Mirrors can be rotated or slid into place. A beam kills the player on contact, and can also kill vampires.
- **Push puzzles:** Move barrels and boxes. Boxes lock in place on reaching their stop area.
- **Hazards:** Light areas drain health.
- **Presentation:** Skippable opening video, voice-over for each game phase, background music, footsteps and a pause menu.

[Watch the Trailer on YouTube](https://www.youtube.com/watch?v=yDhGmaZX8gU)
 
## Controls
 
| Action | Key |
|---|---|
| Move | W A S D |
| Look | Mouse |
| Sprint | Left Shift |
| Jump | Space |
| Rotate or slide a mirror (when near) | Q / E |
| Push a barrel (when near) | E |
| Push a box (when near) | Hold W, press E |
| Skip the opening video | Space |
| Pause / resume | Esc (disabled while certain audio clips play) |
 
## Winning and losing
 
- **Win:** Reach the final trigger area. The game returns to the main menu.
- **Lose:** Health reaches zero, a laser hits you, or an enemy's detection meter fills. The reload screen then opens.
 
## Requirements
 
- Unity **6000.1.13f1** (Unity 6.1)
- [Git LFS](https://git-lfs.com/) (the opening video is about 163 MB)
 
| Package | Version |
|---|---|
| Universal Render Pipeline | 17.1.0 |
| Input System | 1.14.0 |
| AI Navigation | 2.0.8 |
| Post Processing | 3.5.0 |
| Timeline | 1.8.7 |
| uGUI (includes TextMesh Pro) | 2.0.0 |
 
Player movement is based on Unity's Starter Assets (First Person Controller) 1.3.
 
## Getting started
 
```bash
git lfs install
git clone <repository-url>
cd <repository-folder>
git lfs pull
```
 
1. In Unity Hub, choose **Add project from disk** and select the folder.
2. Open it with Unity 6000.1.13f1 and let the packages import.
3. Open `Assets/Scenes/OpeningVideo.unity` and press **Play**.
 
To build, use **File > Build Profiles**. The scene order is:
 
1. `OpeningVideo`
2. `MainMenu`
3. `SampleScene` (the main level)
4. `ReloadGame`
 
## Project structure
 
```
Assets/
├── Animations/
├── Audio/
├── Materials/
├── Prefabs/
├── Resources/
├── Scenes/
├── Scripts/
├── Texuters/        # textures
└── Video/
Packages/
ProjectSettings/
```
 
## Main scripts
 
| Script | Purpose |
|---|---|
| `PlayerHealth` | Health, hazards, win/lose screens, voice-over triggers |
| `FirstPersonController`, `StarterAssetsInputs` | Movement, camera, footsteps and input |
| `EnemyVision` | Line-of-sight detection |
| `EnemyDetectionBar` | Detection meter and direction arrow |
| `EnemyPatrolNavMesh`, `vampirepatrol` | Enemy patrols and vampire death |
| `ShootLaser`, `LaserBeam` | Laser casting and reflection |
| `RotateMirror`, `SlidingMirror` | Mirror puzzles |
| `BarrelPush`, `BoxPush` | Push puzzles |
| `PauseMenu`, `Mainmenu`, `VideoSceneLoader` | Menus and scene flow |
 
## Setup notes for level design
 
- **Tags:** `LightArea`, `Mirror`, `LaserBeam`, `StopArea`, `Final`, `Phase2`, `Phase3`, `Phase4`
- **Layers:** `Player`, `Enviroment` (blocks enemy sight; the spelling matches the project)
- Gameplay values such as health, detection rates and patrol speed can be changed in the Inspector.
 
