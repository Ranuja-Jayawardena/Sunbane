# QA & Playtesting Checklist

This guide provides a structured verification checklist for testing **Sunbane** both inside the Unity Editor (`6000.1.13f1`) and in the prebuilt Windows x64 executable (`SunBane/CRMW game.exe`).

---

## 1. Pre-Test Environment Checks

- [ ] **Git LFS assets pulled:** Run `git lfs pull` and confirm large media and Unity resource files (`*.mp4`, `*.mkv`, `*.resS`, `*.resource`, `Blender/Enviroment.fbx`) are resolved rather than pointer stubs.
- [ ] **Unity version:** Open `CRMW-game/` with Unity `6000.1.13f1` (if testing from source).
- [ ] **Build Settings scene order:** Verify `OpeningVideo.unity`, `MainMenu.unity`, `SampleScene.unity`, and `ReloadGame.unity` are present and enabled in Build Settings.

---

## 2. Scene Flow & UI Smoke Tests

| Area | Steps to Verify | Expected Result |
|---|---|---|
| **Opening Video** | Launch `OpeningVideo.unity` (or `SunBane/CRMW game.exe`). | Intro video plays cleanly (`VideoSceneLoader.cs`). |
| **Skip Intro** | Press `Space` during the opening video. | Video skips and transitions directly to `MainMenu.unity`. |
| **Main Menu** | Test **Play** and **Quit** buttons (`Mainmenu.cs`). | **Play** loads `SampleScene.unity`; **Quit** exits the application cleanly in a build. |
| **Pause Menu** | Press `Esc` during normal gameplay (`PauseMenu.cs`). | Gameplay pauses, cursor unlocks, and pause UI appears; pressing `Esc` again resumes. |
| **Pause Audio Lock** | Press `Esc` while a special narrative voice-over clip is playing. | Pause is locked until the special clip finishes so audio/narrative timing stays intact. |

---

## 3. Player Movement & Interaction

- [ ] **Movement & Look:** `W` `A` `S` `D` movement, mouse look, `Left Shift` sprint, and `Space` jump (`FirstPersonController.cs`, `StarterAssetsInputs.cs`).
- [ ] **Footstep Audio:** Moving across surfaces triggers randomized-pitch footsteps without clipping or cutting out.
- [ ] **Mirror Rotation / Sliding:** Near a `Mirror`-tagged object, test `Q` / `E` (`RotateMirror.cs`, `SlidingMirror.cs`) and confirm smooth alignment without clipping through walls.
- [ ] **Barrel Push:** Near a barrel, press `E` (`BarrelPush.cs`) and confirm expected physics push behavior.
- [ ] **Box Push & Lock:** Hold `W` + press `E` near a pushable box (`BoxPush.cs`), then push it into a `StopArea` trigger and confirm it locks permanently in place.

---

## 4. Core Gameplay Systems

### Stealth & Enemy AI
- [ ] **Vision Cone & Occlusion:** Stand behind walls on the `Enviroment` layer (`EnemyVision.cs`) and confirm enemies cannot detect the player through geometry.
- [ ] **Detection Meter & Indicator:** Enter an enemy's line of sight (`EnemyDetectionBar.cs`) and verify the meter fills faster at closer range, drains when hidden, and shows a directional arrow toward the threatening enemy.
- [ ] **Patrol Waypoints:** Observe enemies (`EnemyPatrolNavMesh.cs`, `vampirepatrol.cs`) moving between waypoints and pausing at configured wait stops without getting stuck on NavMesh edges.

### Lasers & Hazards
- [ ] **Laser Reflections:** Align mirrors so a laser (`ShootLaser.cs`, `LaserBeam.cs`) bounces off `Mirror`-tagged surfaces (up to 10 reflections).
- [ ] **Vampire Elimination:** Redirect a laser beam onto a patrolling vampire and confirm the vampire is eliminated.
- [ ] **LightArea Damage:** Step into a `LightArea` trigger (`PlayerHealth.cs`) and verify health drains over time and recovers/stops draining upon leaving.

---

## 5. Win & Lose Conditions

- [ ] **Win Condition:** Reach the `Final` trigger area; verify **You Won** is displayed and the game returns to `MainMenu.unity` after 2 seconds.
- [ ] **Lose — Health Zero:** Drain health to `0` in a `LightArea`; verify **Keep Zero Contact** is displayed and `ReloadGame.unity` loads after 2 seconds.
- [ ] **Lose — Laser Contact:** Touch an active `LaserBeam`; verify instant lethality, **Keep Zero Contact**, and transition to `ReloadGame.unity` after 2 seconds.
- [ ] **Lose — Full Detection:** Let the enemy detection meter reach `100%`; verify **Keep Zero Contact** and transition to `ReloadGame.unity` after 2 seconds.

---

## 6. Post-Test Repository Hygiene

Before committing any changes after testing in Unity or Blender:
- [ ] Check `git status` to ensure no unintended `.meta` deletions, temporary files, or `.blend1` backups are staged.
- [ ] Confirm `CRMW-game/Library/`, `CRMW-game/Logs/`, `CRMW-game/Temp/`, and `CRMW-game/UserSettings/` remain untracked via `.gitignore`.
