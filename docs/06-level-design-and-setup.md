# 06 — Level Design & Setup Guide

Exact configuration values below come from `CRMW-game/ProjectSettings/EditorBuildSettings.asset` and `CRMW-game/ProjectSettings/TagManager.asset`.

## 1. Build Settings Scene Order

| Build Index | Enabled | Scene Path |
|---|---|---|
| `0` | Yes | `Assets/Scenes/OpeningVideo.unity` |
| `1` | Yes | `Assets/Scenes/MainMenu.unity` |
| `2` | Yes | `Assets/Scenes/SampleScene.unity` |
| `3` | Yes | `Assets/Scenes/ReloadGame.unity` |

## 2. Tags (`TagManager.asset`)

| Tag | Purpose | Used By |
|---|---|---|
| `CinemachineTarget` | Camera follow target on player | `FirstPersonController` |
| `LightArea` | Continuous damage zone (`50 HP/s`) | `PlayerHealth` |
| `Mirror` | Reflects raycast laser beams | `LaserBeam` |
| `LaserBeam` | Auto-assigned to beam cylinders; kills player & vampires | `LaserBeam`, `PlayerHealth`, `vampirepatrol` |
| `StopArea` | Permanently locks pushed boxes | `BoxPush` |
| `Mark1`, `Mark2` | Scene marker tags | Level design markers |
| `Final` | Level completion / win trigger | `PlayerHealth` |
| `Phase2`, `Phase3`, `Phase4` | One-shot narrative voice-over triggers | `PlayerHealth` |

Built-in tags also used: `Player` (interaction triggers) and `MainCamera`.

## 3. Layers (`TagManager.asset`)

| Index | Name | Purpose |
|---|---|---|
| `0` | `Default` | General geometry |
| `1` | `TransparentFX` | Unity default |
| `2` | `Ignore Raycast` | Unity default |
| `4` | `Water` | Unity default |
| `5` | `UI` | Canvas & HUD elements |
| `6` | `Player` | Player capsule detection mask (`EnemyVision.playerMask`) |
| `7` | `Enviroment` | **Exact spelling required** — walls/obstacles blocking enemy line of sight (`EnemyVision.environmentMask`) |
| `8` | `Post Processing` | URP post-processing volumes |

> **Important:** Layer 7 is intentionally spelled **`Enviroment`** (missing the second `n`) to match the Unity project configuration. Do not rename it without updating scene references.

## 4. Baked NavMesh Assets

Located in `CRMW-game/Assets/Scenes/SampleScene/`:
- `NavMesh-NavMesh Surface.asset` (107.8 KB)
- `NavMesh-NavMesh Surface (1).asset` (111.5 KB)
- `GameObject Profile.asset` (URP Volume profile)

Re-bake the NavMesh Surface in **Window > AI > Navigation** whenever walls, pillars, or floors are moved.

## 5. Level-Building Checklists

### Adding a Patrolling Guard (`Paladin`)
1. Place the Paladin prefab with `NavMeshAgent` and `Animator` (`EnemyPatrol.controller`).
2. Add `EnemyPatrolNavMesh`: assign `waypoints[]`, toggle `loop`, and list wait indices in `stopAtIndices` with `waitTime`.
3. Add `EnemyVision`: assign `eyeTransform`, `player`, `playerMask = Player`, `environmentMask = Enviroment`, `healthText`, `AS`, and `clipGameOver`.
4. Add `EnemyDetectionBar`: assign `uiCanvas`, `barPrefab = EnemyIndecatorUI`, `enemyTransform`, and `vision`.

### Adding a Killable Vampire
1. Same setup as a Guard, but use `vampirecontroller.controller` and **`vampirepatrol`** instead of `EnemyPatrolNavMesh`.
2. Ensure the vampire has a trigger or collider capable of receiving `OnTriggerEnter` from `LaserBeam` cylinders and verify `laserTag = "LaserBeam"`.

### Adding a Laser & Mirror Puzzle
1. **Emitter:** Attach `ShootLaser`, set a unique integer `beam_num`, assign `beamMaterial`, and set `collisionMask` to include mirrors and walls. Orient the emitter so its local **+X (`transform.right`)** points downrange.
2. **Reflective Mirror:** Give the mirror collider the tag **`Mirror`**.
   - For rotational control, add a trigger zone with `RotateMirror` referencing the mirror `targetObject` and instruction TMP text.
   - For sliding control, add a trigger zone with `SlidingMirror` referencing `sliderParent`, `markL`, `markR`, `stopDistance`, and instruction TMP text.

### Adding Push Puzzles
- **Barrel:** Attach `BarrelPush` to a trigger volume around the barrel, set `boxToPush`, `stepDistance`, `moveSpeed`, UI `textObject`, and audio.
- **Box (Lockable):** Attach `BoxPush` + `Rigidbody` directly to the box, place a trigger collider tagged `StopArea` at the destination.

### Adding Light Hazards & Narrative Triggers
- **Light Hazard:** Add a trigger volume tagged `LightArea` covering the illuminated floor area.
- **Narrative Trigger:** Add a trigger volume tagged `Phase2`, `Phase3`, or `Phase4` across the corridor chokepoint.
- **Exit / Win:** Add a trigger volume tagged `Final` at the escape goal.
