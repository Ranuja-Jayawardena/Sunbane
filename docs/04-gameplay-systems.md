# 04 — Gameplay Systems Reference

This document details all **17 C# gameplay scripts** in `CRMW-game/Assets/Scripts/` plus the **2 custom URP post-processing scripts** in `CRMW-game/Assets/`.

## Component Dependency Overview

```mermaid
classDiagram
    class FirstPersonController {
        +float MoveSpeed = 4.0f
        +float SprintSpeed = 6.0f
        +float JumpHeight = 1.2f
        +float Gravity = -15.0f
        +float TopClamp = 70f / BottomClamp = -70f
        +HandleFootsteps()
    }
    class StarterAssetsInputs {
        +Vector2 move
        +Vector2 look
        +bool jump
        +bool sprint
    }
    class PlayerHealth {
        +float maxHealth = 100f
        +float damagePerSecond = 50f
        +AudioClip Intro, Phase2, Phase3, Phase4
        +Die()
        -Won()
        -LockAndPlayAudio(AudioClip)
    }
    class EnemyVision {
        +float viewRadius = 10f
        +float viewAngle = 90f
        +float viewHeight = 2f
        +float detection, detectionMax = 100f
        +CheckVision()
        +UpdateDetection(float)
        +Die()
    }
    class EnemyDetectionBar {
        +Canvas uiCanvas
        +GameObject barPrefab
        +UpdateSlider(float)
        +UpdatePositionAndRotation()
    }
    class EnemyPatrolNavMesh {
        +Transform[] waypoints
        +List~int~ stopAtIndices
        +float waitTime = 7f
    }
    class vampirepatrol {
        +string laserTag = "LaserBeam"
        +bool useRootMotionOnDeath
        +Die()
        -FreezeAnimatorAfter(float)
    }
    class ShootLaser {
        +Material beamMaterial
        +LayerMask collisionMask
        +int beam_num
    }
    class LaserBeam {
        -int maxReflections = 10
        -CastRay()
        -CreateBeamSegment()
    }

    FirstPersonController --> StarterAssetsInputs
    PlayerHealth --> FirstPersonController
    EnemyDetectionBar --> EnemyVision
    vampirepatrol --> EnemyVision
    ShootLaser --> LaserBeam
```

---

## 1. Player Movement & Input

### `FirstPersonController.cs` (`namespace StarterAssets`)
- Requires `CharacterController` and `PlayerInput` (when `ENABLE_INPUT_SYSTEM` is active).
- Sets `stepOffset = 1f` and `slopeLimit = 45f` on `Start()`.
- **Defaults:** `MoveSpeed = 4.0f`, `SprintSpeed = 6.0f`, `SpeedChangeRate = 10.0f`, `JumpHeight = 1.2f`, `Gravity = -15.0f`, `JumpTimeout = 0.1f`, `FallTimeout = 0.15f`.
- **Grounded Check:** Uses `Physics.CheckSphere` with `GroundedOffset = -0.14f`, `GroundedRadius = 0.5f`, ignoring triggers against `GroundLayers`.
- **Camera Rotation (`LateUpdate`):** Rotates `CinemachineCameraTarget` pitch clamped to `[-70°, 70°]` and rotates the player yaw around `Vector3.up`.
- **Footsteps (`HandleFootsteps`):** Plays `footstepClip` with randomized pitch (`0.9f`–`1.1f`) every `walkStepInterval = 0.5f` (walking) or `sprintStepInterval = 0.35f` (sprinting) when grounded and horizontal velocity > `0.1f`.

### `StarterAssetsInputs.cs` (`namespace StarterAssets`)
- Stores `move`, `look`, `jump`, and `sprint` values driven by Unity Input System callbacks (`OnMove`, `OnLook`, `OnJump`, `OnSprint`).
- Locks the mouse cursor on application focus when `cursorLocked = true`.

### `BasicRigidBodyPush.cs`
- Standard `OnControllerColliderHit` impulse pusher for non-kinematic Rigidbodies on `pushLayers`. Ignores downward hits (`hit.moveDirection.y < -0.3f`) and pushes horizontally with `strength = 1.1f`.

---

## 2. Health, Hazards, Phases & Win/Lose

### `PlayerHealth.cs`
- Initializes `currentHealth = maxHealth` (`100f`), saves initial transform as `lastCheckpointPos`/`lastCheckpointRot`, starts `LockAndPlayAudio(Intro)`, and loops background music `clip` at `volume = 0.1f`.
- **Trigger Handling (`OnTriggerEnter` / `OnTriggerExit`):**
  - `LightArea`: Sets `inLightArea = true/false`. While true, deals `damagePerSecond * Time.deltaTime` (`50 HP/s`).
  - `LaserBeam`: Instantly sets `currentHealth = 0` and calls `Die()`.
  - `Final`: Calls `Won()`.
  - `Phase2`, `Phase3`, `Phase4`: One-shot voice-over triggers guarded by `hasPlayedPhase2/3/4`.
- **Death (`Die()`):** Pauses BGM, plays `clipGameOver`, clears all children under the Canvas containing `healthText`, builds a full-screen red `GameOverPanel` with `"Keep Zero Contact"` (`fontSize = 120`), and loads `ReloadGame` after 2 seconds.
- **Victory (`Won()`):** Removes `EnemyIndecatorUI` and HUD children, builds a full-screen `Color.greenYellow` panel with `"You Won"`, and loads `MainMenu` after 2 seconds.
- **Voice-Over Coroutine (`LockAndPlayAudio`):** Stops `ASVoice`, pauses `AS`, plays the phase clip with `loop = false`, waits `WaitForSecondsRealtime(ASVoice.clip.length)`, then resumes `AS`.

---

## 3. Stealth Vision & Detection HUD

### `EnemyVision.cs`
- **4-Stage Vision Cone (`CheckVision`):**
  1. **Distance:** `dirToPlayer.magnitude <= viewRadius` (default `10f`).
  2. **Vertical Bounds:** `Mathf.Abs(dirToPlayer.y) <= viewHeight * 0.5f` (default `2f`).
  3. **Horizontal Angle:** `Vector3.Angle(eyeTransform.forward, dirFlat) <= viewAngle * 0.5f` (default `90°`).
  4. **Occlusion Raycast:** `Physics.Raycast(eyeTransform.position, dirToPlayer.normalized, distance, environmentMask)` — blocked by walls on the `Enviroment` layer.
- **Detection Accumulation (`UpdateDetection`):**
  - When visible: `t = Mathf.Clamp01(distance / viewRadius)`, `rate = Mathf.Lerp(maxRate, minRate, t)` (`maxRate = 25f`, `minRate = 5f`), increasing `detection`.
  - When hidden: decays by `decayRate` (`10f/s`).
  - Clamped to `[0, detectionMax]` (`100f`). At `detection >= detectionMax`, calls `Die()` (same `"Keep Zero Contact"` overlay and 2-second transition to `ReloadGame`).
- Includes `OnDrawGizmosSelected()` drawing the yellow vision sphere and red cone rays.

### `EnemyDetectionBar.cs`
- Instantiates `barPrefab` (`EnemyIndecatorUI`) onto `uiCanvas`, locates the child `Slider` and `Arrow` `RectTransform`, and keeps it hidden while `detection <= 0`.
- **Slider Fill:** Normalizes `detection / detectionMax` and lerps fill color from `Color.green` to `Color.red`.
- **Screen-Edge Clamping & Behind-Camera Handling:** Clamps bar X inside `[screenEdgeBuffer, Screen.width - screenEdgeBuffer]` at the top edge (`Screen.height - screenEdgeBuffer`). If `enemyScreenPos.z < 0` (enemy behind camera), mirrors X horizontally and flips the arrow direction vector before rotating the arrow via `Mathf.Atan2(dir.y, dir.x) * Mathf.Rad2Deg - 90f`.

---

## 4. Enemy Patrol & Vampire AI

### `EnemyPatrolNavMesh.cs`
- Drives a `NavMeshAgent` through `waypoints[]` (default `speed = 3f`, `acceleration = 8f`, `angularSpeed = 180f`, `stoppingDistance = 0.5f`, `loop = true`).
- Disables Animator root motion (`applyRootMotion = false`) and updates the Animator bool `"isWalking"` when `agent.velocity.magnitude > 0.1f`.
- If the current waypoint index is in `stopAtIndices`, stops the agent for `waitTime` (`7f` default) before advancing.

### `vampirepatrol.cs`
- Extends NavMesh patrol behavior (`speed = 2.5f`, `acceleration = 12f`, `angularSpeed = 360f`, `stoppingDistance = 0.25f`, `waitTime = 2f`) with **laser lethality**:
  - `OnTriggerEnter` checks `other.CompareTag(laserTag)` (`"LaserBeam"`).
  - `Die()` immediately halts and disables the `NavMeshAgent`, cancels coroutines, disables `EnemyVision`, sets Animator `"isWalking" = false` and `"isDead" = true`, optionally enables root motion (`useRootMotionOnDeath`), and finds any animation clip containing `"death"` to call `FreezeAnimatorAfter(deathLength)` so the vampire stays frozen on the final death frame.
  - Optional `destroyAfterSeconds` removes the GameObject if set `> 0`.

---

## 5. Laser & Mirror Puzzle System

### `ShootLaser.cs`
- Every `Update()`, finds and destroys `"LaserBeam" + beam_num`, then instantiates a new `LaserBeam` starting at `transform.position` pointing along `transform.right`.

### `LaserBeam.cs`
- Pure C# class (non-`MonoBehaviour`) managing a parent `GameObject("LaserBeam" + beam_num)` and a list of cylinder segments.
- **Recursive Raycasting (`CastRay`):**
  - Maximum ray distance: `100f` per segment.
  - Maximum bounces: `maxReflections = 10` (prevents infinite mirror loops).
  - On hitting a collider tagged `"Mirror"`, computes `reflectDir = Vector3.Reflect(dir, hit.normal)` and recurses from `hit.point + reflectDir * 0.01f` (offset avoids self-intersection).
  - On hitting anything else, terminates the beam at `hit.point`.
- **Segment Creation (`CreateBeamSegment`):** Spawns a primitive `Cylinder` with `isTrigger = true`, `tag = "LaserBeam"`, scale `(0.5f, length / 2f, 0.5f)`, midpoint positioning, and `cyl.transform.up` aligned to the beam vector.

### `RotateMirror.cs`
- Activates instruction UI (`"Press Q or E"`) while `Player` is inside the trigger zone.
- Each key tap rotates `targetObject` around its Z-axis by `-rotateStep` (`Q`) or `+rotateStep` (`E`), default `10f` degrees per press.

### `SlidingMirror.cs`
- Activates directional UI while `Player` is inside the trigger zone.
- Holding `Q` or `E` slides `sliderParent` smoothly along `sliderParent.right` at `moveSpeed = 5f`.
- Checks Euclidean distances to `markL` and `markR` against `stopDistance = 0.5f` to prevent moving past either track endpoint.

---

## 6. Push Puzzles

### `BarrelPush.cs`
- Shows prompt (`"Press E to push the box"`) when `Player` is in range.
- Pressing `E` (when not already moving) computes the player's flattened forward vector (`direction.y = 0`), sets `targetPosition` to `stepDistance` (`1f`) ahead, plays one-shot audio `clip`, and interpolates smoothly via `Vector3.MoveTowards` at `moveSpeed = 5f`. Stops audio when done.

### `BoxPush.cs`
- Sets attached `Rigidbody.isKinematic = true` on `Start()`.
- Requires holding **`W`** AND pressing **`E`** while `Player` is in range to step `stepDistance = 1f` along `pushDirectionRef.forward`.
- Entering a collider tagged `stopAreaTag` (`"StopArea"`) permanently locks the box (`reachedTarget = true`), zeroes `linearVelocity`/`angularVelocity`, hides the prompt UI, and stops audio.

---

## 7. Menus, Video & Custom URP Post-Processing

### `VideoSceneLoader.cs`
- Subscribes to `videoPlayer.loopPointReached` to load `sceneToLoad` automatically when the intro cinematic ends.
- Pressing `Space` skips immediately to `sceneToLoad`.

### `Mainmenu.cs`
- UI button handlers: `Playgame()` → loads `SampleScene`, `Quitgame()` → `Application.Quit()`, `Mainmenu1()` → loads `MainMenu`.

### `PauseMenu.cs`
- Toggles pause state with `Esc` (`Time.timeScale = 0f` / `1f`, `isPaused` static flag).
- **Audio Guard:** Ignores `Esc` if `audioSource.isPlaying && specialClips.Contains(audioSource.clip)`.
- **Resume UI Reset:** Deselects buttons and cycles pointer exit/enter states on resume so Unity button highlights reset cleanly.
- `LoadMainMenu()` resets `Time.timeScale = 1f` before loading `MainMenu`.

### `NewPostProcessEffectRendererFeature.cs` & `NewPostProcessEffectVolumeComponent.cs`
- Template URP 17.1 custom fullscreen post-processing feature and volume override (`Post-processing Custom/NewPostProcessEffect`) with `ClampedFloatParameter intensity` (`0..1`). Enqueues at `RenderPassEvent.AfterRenderingPostProcessing` using `FullscreenInvertColors.mat` by default when active inside a Volume.
