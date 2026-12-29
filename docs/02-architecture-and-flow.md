# 02 — Architecture & Flow

## Ecosystem Architecture

The repository connects 3D authoring, Unity development, media assets, and the shipped Windows x64 binary into a single structured workspace.

```mermaid
flowchart TD
    subgraph Authoring["3D Authoring (Blender/)"]
        B1["Enviroment.blend & Original_Game_Palace.blend"]
        B2["Vlad-Game/Original_Game_Palace.blend"]
        B3["Vlad-Game/textures/ (25 x 4K PBR PNGs)"]
        B4["FBX Exports (Enviroment.fbx, Original_Game_Palace.fbx)"]
        B1 --> B4
        B2 --> B4
        B3 --> B4
    end

    subgraph Unity["Unity 6000.1.13f1 Project (CRMW-game/)"]
        U1["Assets/Prefabs & Assets/Materials"]
        U2["Assets/Texuters & Assets/Animations (Mixamo)"]
        U3["Assets/Scripts (17 Gameplay C# Scripts)"]
        U4["Assets/Audio & Assets/Video/Opening.mp4"]
        U5["URP 17.1.0 + NavMesh + Input System 1.14.0"]
        U6["4 Build Scenes (OpeningVideo -> MainMenu -> SampleScene -> ReloadGame)"]
    end

    subgraph Output["Deliverables"]
        S1["SunBane/ (Windows x64 Build: CRMW game.exe)"]
        M1["Media/ (Intro.mp4 & PalaceView.mkv)"]
        D1["docs/ (Technical Documentation Suite)"]
    end

    B4 --> U1
    B3 --> U2
    U1 --> U6
    U2 --> U6
    U3 --> U6
    U4 --> U6
    U5 --> U6
    U6 -->|"File > Build Profiles (Win64)"| S1
    U4 -.->|"Identical SHA-256 (LFS dedup)"| M1
```

## Scene Lifecycle State Machine

The Unity Build Settings (`CRMW-game/ProjectSettings/EditorBuildSettings.asset`) configure four scenes in exact sequence:

```mermaid
stateDiagram-v2
    [*] --> OpeningVideo: Launch Game
    OpeningVideo --> MainMenu: Video finished (loopPointReached) or Space pressed
    MainMenu --> SampleScene: Playgame()
    MainMenu --> [*]: Quitgame()

    state SampleScene {
        [*] --> Playing
        Playing --> Paused: Esc (if special clip not playing)
        Paused --> Playing: Esc or ResumeGame()
    }

    SampleScene --> MainMenu: PauseMenu.LoadMainMenu()
    SampleScene --> WinOverlay: Trigger tag "Final"
    WinOverlay --> MainMenu: After 2s coroutine
    SampleScene --> DeathOverlay: Health <= 0 / LaserBeam / Detection >= 100
    DeathOverlay --> ReloadGame: After 2s coroutine
    ReloadGame --> SampleScene: Retry / Playgame()
    ReloadGame --> MainMenu: Mainmenu1()
```

| Index | Scene Path | Primary Controller(s) |
|---|---|---|
| 0 | `Assets/Scenes/OpeningVideo.unity` | `VideoSceneLoader` |
| 1 | `Assets/Scenes/MainMenu.unity` | `Mainmenu` |
| 2 | `Assets/Scenes/SampleScene.unity` | `FirstPersonController`, `PlayerHealth`, `EnemyVision`, `EnemyDetectionBar`, `EnemyPatrolNavMesh`, `vampirepatrol`, `ShootLaser`, `RotateMirror`, `SlidingMirror`, `BarrelPush`, `BoxPush`, `PauseMenu` |
| 3 | `Assets/Scenes/ReloadGame.unity` | `Mainmenu` |

## Runtime Gameplay Loop Sequence

```mermaid
sequenceDiagram
    participant P as Player (PlayerHealth / FPC)
    participant E as Enemy (Vision / Patrol)
    participant HUD as EnemyDetectionBar
    participant L as Laser (ShootLaser / LaserBeam)
    participant M as Mirror (Rotate / Slide)
    participant A as Audio (BGM / Voice)

    P->>A: Start() plays Intro VO (pauses BGM), loops NightBackground.wav
    loop Every Frame (SampleScene)
        E->>E: CheckVision() (radius, height, angle, Enviroment raycast)
        E->>HUD: Expose detection / detectionMax
        HUD->>HUD: Clamp top-edge bar, green-to-red fill, rotate arrow
        M->>M: Update() Q/E rotates or slides Mirror
        L->>L: Destroy old LaserBeamN, cast recursive ray (<= 10 bounces)
        alt Laser hits Mirror
            L->>L: Vector3.Reflect() & recurse (+0.01 offset)
        else Laser hits Vampire
            L->>E: OnTriggerEnter("LaserBeam") -> Die() & freeze Animator
        else Laser hits Player
            L->>P: OnTriggerEnter("LaserBeam") -> currentHealth=0 -> Die()
        end
        alt Player in LightArea
            P->>P: Drain 50 HP/s -> Die() if <= 0
        else Detection >= detectionMax
            E->>P: EnemyVision.Die() -> "Keep Zero Contact" -> ReloadGame (2s)
        else Phase Trigger (Phase2/3/4)
            P->>A: LockAndPlayAudio(PhaseN)
        else Final Trigger
            P->>P: Won() -> "You Won" -> MainMenu (2s)
        end
    end
```

## Four-Phase Narrative Flow

Audio phases execute via `PlayerHealth.LockAndPlayAudio(AudioClip)`:

1. **Intro (`Start()`)**: Immediately plays `Track1.wav` (assigned to `Intro`), pauses BGM (`NightBackground.wav`), waits `WaitForSecondsRealtime(clip.length)`, then resumes BGM.
2. **Phase 2 (`Phase2` tag)**: One-shot trigger guarded by `hasPlayedPhase2`.
3. **Phase 3 (`Phase3` tag)**: One-shot trigger guarded by `hasPlayedPhase3`.
4. **Phase 4 (`Phase4` tag)**: One-shot trigger guarded by `hasPlayedPhase4`.
5. **Victory (`Final` tag)**: Triggers `Won()` overlay and returns to `MainMenu` after 2 seconds.

> Note: `PauseMenu.Update()` prevents pausing with `Esc` whenever `audioSource.isPlaying && specialClips.Contains(audioSource.clip)`, ensuring critical audio cues aren't interrupted.

## Script, Tag & Layer Interaction Matrix

| Script | Reads / Checks Tags | Uses Layers | Interacts With |
|---|---|---|---|
| `PlayerHealth` | `LightArea`, `LaserBeam`, `Final`, `Phase2`, `Phase3`, `Phase4` | — | `FirstPersonController`, `AS`/`ASVoice`, `healthText` Canvas, `EnemyIndecatorUI` |
| `FirstPersonController` | `MainCamera` | `GroundLayers` | `StarterAssetsInputs`, `CharacterController`, `PlayerInput`, footsteps `AudioSource` |
| `EnemyVision` | — | `playerMask` (`Player`), `environmentMask` (`Enviroment`) | `player` Transform, `eyeTransform`, `healthText` Canvas, `AS`/`clipGameOver` |
| `EnemyDetectionBar` | — | — | `EnemyVision`, `uiCanvas`, `barPrefab` (`EnemyIndecatorUI`) |
| `EnemyPatrolNavMesh` | — | NavMesh | `NavMeshAgent`, `Animator` (`isWalking`), `waypoints[]` |
| `vampirepatrol` | `LaserBeam` (`laserTag`) | NavMesh | `NavMeshAgent`, `Animator` (`isWalking`, `isDead`), `EnemyVision` |
| `ShootLaser` / `LaserBeam` | `Mirror` (reflects), emits `LaserBeam` | `collisionMask` | `beamMaterial`, dynamically spawned trigger cylinders |
| `RotateMirror` | `Player` | — | `targetObject`, TMP instruction UI |
| `SlidingMirror` | `Player` | — | `sliderParent`, `markL`/`markR`, TMP instruction UI |
| `BarrelPush` | `Player` | — | `boxToPush`, TMP UI, push `AudioSource` |
| `BoxPush` | `Player`, `StopArea` (`stopAreaTag`) | — | Kinematic `Rigidbody`, TMP UI, push `AudioSource` |
| `BasicRigidBodyPush` | — | `pushLayers` | Non-kinematic `Rigidbody` via `OnControllerColliderHit` |
| `PauseMenu` | — | — | `pausePanel`, `Time.timeScale`, `audioSource`/`specialClips` |
| `Mainmenu` | — | — | `SceneManager` (`SampleScene`, `MainMenu`), `Application.Quit()` |
| `VideoSceneLoader` | — | — | `VideoPlayer`, `SceneManager` (`sceneToLoad`) |
