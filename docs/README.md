# Sunbane Documentation Hub

Welcome to the complete technical and design documentation for **Sunbane**, a 3D first-person horror stealth-puzzle game built for the EXE Competition with Unity 6.1 (`6000.1.13f1`) and Blender.

## Table of Contents

| # | Guide | What It Covers |
|---|---|---|
| 01 | [Project Overview](01-project-overview.md) | Vision, medieval vampire theme, competition context, gameplay pillars, controls, win/lose conditions, and top-level folders. |
| 02 | [Architecture & Flow](02-architecture-and-flow.md) | End-to-end pipeline diagrams, scene lifecycle state machine, runtime gameplay loop sequence, 4-phase narrative flow, and tag/layer/script interaction matrix. |
| 03 | [Technologies & Stack](03-technologies-and-stack.md) | Engine, URP 17.1 / RenderGraph, D3D12, Input System, AI Navigation, TextMesh Pro, VideoPlayer, Blender/Mixamo pipeline, and Git LFS + blob deduplication strategy. |
| 04 | [Gameplay Systems](04-gameplay-systems.md) | Deep technical reference for all 17 scripts under `CRMW-game/Assets/Scripts/` plus custom URP post-processing scripts and component dependencies. |
| 05 | [Assets & 3D Pipeline](05-assets-and-3d-pipeline.md) | Blender source files, FBX exports, 4K PBR texture sets, rigged characters/animations, audio clips, and cinematic/preview media inventory. |
| 06 | [Level Design & Setup](06-level-design-and-setup.md) | Exact Build Settings scene order, Unity tags & layers (including exact `Enviroment` spelling), NavMesh assets, and step-by-step setup checklists. |
| 07 | [Build & Deployment](07-build-and-deployment.md) | Prerequisites, Git LFS clone/pull workflow, running `SunBane/CRMW game.exe`, building from Unity, LFS storage policy, and troubleshooting. |
| 08 | [QA & Playtesting Checklist](08-qa-and-testing-checklist.md) | Structured verification checklist for scene flow, stealth/detection, lasers & mirrors, push puzzles, win/lose states, and repo hygiene. |

## Repository Map

```text
Sunbane/
├── .gitattributes          # Root Git LFS rules (*.mp4, *.mkv, *.resS, *.resource, Blender/Enviroment.fbx)
├── .gitignore              # Unity cache ignores scoped to CRMW-game/ + *.blend1
├── README.md               # Project entry point and quick start
├── CRMW-game/              # Unity 6000.1.13f1 source project
├── Blender/                # Original .blend models, .fbx exports, and 4K PBR textures
├── SunBane/                # Prebuilt Windows x64 playable build (175 files)
├── Media/                  # Intro.mp4 (deduped via LFS) & PalaceView.mkv
└── docs/                   # This documentation suite
```

## Quick Links

- **Repository:** https://github.com/Ranuja-Jayawardena/Sunbane
- **Trailer:** https://www.youtube.com/watch?v=yDhGmaZX8gU
- **Unity Version:** `6000.1.13f1` (`418bd0acaa6b`)
- **Executable Build:** `SunBane/CRMW game.exe`

## Contributors

- **Ranuja Jayawardena** (`Ranuja-Jayawardena`)
- **Sandaru Nethmina** (`sandaruns2004`)
- **Sithum D. Fernando** (`SithumDFernando`)
