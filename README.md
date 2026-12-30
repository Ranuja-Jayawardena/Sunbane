# Sunbane

**Sunbane** is a dark, 3D, first-person horror stealth-puzzle adventure set in a medieval vampire palace where light can kill. Avoid patrolling enemies, stay out of deadly light zones, redirect laser beams using mirrors, push obstacles into place, and reach the final sanctuary.

[Watch the Trailer on YouTube](https://www.youtube.com/watch?v=yDhGmaZX8gU)

## Key Features

- **Stealth & Line-of-Sight Detection:** Enemies scan with a distance-, height-, and angle-bounded vision cone occluded by walls on the `Enviroment` layer. A dynamic detection meter fills faster when closer, drains when out of sight, and points toward the threatening enemy with a directional arrow.
- **NavMesh Patrol AI & Killable Vampires:** Enemies patrol waypoints with configurable wait stops. Patrolling vampires can be eliminated by redirecting a laser beam into them.
- **Laser & Mirror Puzzles:** Real-time recursive raycast lasers bounce off `Mirror`-tagged surfaces (up to 10 reflections). Players can rotate or slide mirrors into alignment.
- **Push Puzzles:** Interact with barrels and boxes to navigate obstacles; boxes lock permanently when pushed into `StopArea` triggers.
- **Light Hazards & Narrative Phases:** Entering `LightArea` triggers drains health over time, while laser contact is instantly lethal. Four voice-over phases guide the player from intro through escape.
- **Polished Presentation:** Skippable opening cinematic, atmospheric night music, randomized-pitch footsteps, pause menu with audio-lock protection, and custom URP post-processing support.

## Controls

| Action | Key |
|---|---|
| Move | `W` `A` `S` `D` |
| Look | Mouse |
| Sprint | `Left Shift` |
| Jump | `Space` |
| Rotate or slide a mirror (when near) | `Q` / `E` |
| Push a barrel (when near) | `E` |
| Push a box (when near) | Hold `W` + press `E` |
| Skip the opening video | `Space` |
| Pause / resume | `Esc` (locked while special narrative clips play) |

## Winning & Losing

- **Win:** Reach the `Final` trigger area to display **You Won** and return to the Main Menu after 2 seconds.
- **Lose:** Health reaches `0` (via `LightArea`), touching any `LaserBeam`, or an enemy detection meter reaching `100%` displays **Keep Zero Contact** and loads the `ReloadGame` scene after 2 seconds.

## Repository Structure

```text
Sunbane/
├── .gitattributes             # Git LFS rules for *.mp4, *.mkv, *.resS, *.resource, Blender/Enviroment.fbx
├── .gitignore                 # Root-aware ignores scoped to CRMW-game/ caches & *.blend1
├── README.md                  # This overview
├── CRMW-game/                 # Unity 6000.1.13f1 (URP 17.1.0) source project
│   ├── Assets/                # Scenes, Scripts, Prefabs, Materials, Audio, Video, Animations, Texuters
│   ├── Packages/              # manifest.json and packages-lock.json
│   ├── ProjectSettings/       # Build settings, tags/layers, URP & input config
│   ├── .vsconfig              # Visual Studio workload config
│   └── *CommandBuffer.cs      # Auto-generated URP RenderGraph CommandBuffer wrappers
├── Blender/                   # 3D source models (.blend), FBX exports, and Vlad-Game/ PBR textures
├── SunBane/                   # Prebuilt Windows x64 playable game (CRMW game.exe)
├── Media/                     # Intro.mp4 (LFS deduped) and PalaceView.mkv (LFS)
└── docs/                      # Complete technical & project documentation suite
```

## Quick Start

### Option A: Play the Prebuilt Windows Build

1. Ensure [Git LFS](https://git-lfs.com/) is installed and pull LFS assets:
   ```bash
   git lfs install
   git clone https://github.com/Ranuja-Jayawardena/Sunbane.git
   cd Sunbane
   git lfs pull
   ```
2. Run `SunBane/CRMW game.exe` on Windows x64.

### Option B: Open the Unity Source Project

1. Clone the repository with Git LFS pulled (steps above).
2. Open **Unity Hub**, click **Add project from disk**, and select the `CRMW-game/` folder.
3. Open with **Unity `6000.1.13f1`** (Unity 6.1) and allow packages to import.
4. Open `CRMW-game/Assets/Scenes/OpeningVideo.unity` and press **Play**.

## Documentation Index

Full project documentation lives in [`docs/`](docs/README.md):

| Document | Description |
|---|---|
| [`docs/README.md`](docs/README.md) | Documentation hub, repository map, and contributors |
| [`docs/01-project-overview.md`](docs/01-project-overview.md) | Vision, theme, core gameplay pillars, controls, win/lose rules |
| [`docs/02-architecture-and-flow.md`](docs/02-architecture-and-flow.md) | Ecosystem architecture, scene state machine, gameplay sequence & phase flows |
| [`docs/03-technologies-and-stack.md`](docs/03-technologies-and-stack.md) | Unity packages, URP/RenderGraph, D3D12, Blender, Mixamo, and Git LFS details |
| [`docs/04-gameplay-systems.md`](docs/04-gameplay-systems.md) | Deep reference for all 17 gameplay scripts and custom URP post-processing |
| [`docs/05-assets-and-3d-pipeline.md`](docs/05-assets-and-3d-pipeline.md) | Blender sources, 4K PBR texture sets, animations, audio & video inventory |
| [`docs/06-level-design-and-setup.md`](docs/06-level-design-and-setup.md) | Build order, tags/layers, NavMesh setup, and level-building checklists |
| [`docs/07-build-and-deployment.md`](docs/07-build-and-deployment.md) | Cloning, running, building, LFS storage policy, and troubleshooting |
| [`docs/08-qa-and-testing-checklist.md`](docs/08-qa-and-testing-checklist.md) | Structured QA & playtesting checklist for scenes, gameplay systems, and repo hygiene |
