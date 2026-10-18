# Player Animations

| Field | Value |
|---|---|
| Module | PlayerBody |
| Framework | Animation |
| Status | Testing |
| F6 toggle | `[PlayerBody] Enabled` |
| F7 tools | Player body & animation → Animation tuning |
| Source | Apocaplayer 2.3.9 (Loco.cs, LocoPlan.cs, Body.cs, Anims.cs, GunPose.cs, AimLift.cs, BuiltinPoses.cs) |
| Since | 0.1.0 |

## What it does
The body moves with Mixamo animations: idle, eight directions of walk, run and sprint, crouching, turning in place, walk-to-stop, jumps and kicks; relaxed and aiming arm sets for rifles, pistols and bare hands; reloads (also one round at a time), shotgun pumping, grenade and lance throws, punches and melee swings timed to the game's own attacks. The weapon sits in the hand at a tuned pose per clip, and while aiming the hands are lifted toward the eyes.

## How to use
Automatic. Without `Models/apocaplayer_anims.bundle` the game's raider clips and a procedural walk are used instead.

## Settings
| Where | Setting | Default | Meaning |
|---|---|---|---|
| F7 | `[PlayerBody / Animation] BundleWalkSpeed / BundleRunSpeed / BundleSprintSpeed / BundleCrouchSpeed` | 1.4 / 3.8 / 5.5 / 1.0 | Ground speeds at which the clips play at normal speed. |
| F7 | `[PlayerBody / Animation] RunFrom / SprintFrom` | 3.2 / 4.3 | Speeds where run / sprint clips take over. |
| F7 | `[PlayerBody / Animation] TurnClipAngle / TurnStartRate` | 70 / 8 | Turn-in-place clips. |
| F7 | `[PlayerBody / Animation] AimPitch` | 0.9 | Share of the camera pitch the spine follows. |
| F7 | `[PlayerBody / Animation] FootIK / WalkToStop` | true / true | Foot IK on idle/walk clips, walk-to-stop step. |
| F7 | `[PlayerBody / Animation (fallback clips)] IdleClip ... RightHanded` | (game clips) | Used only without the animation bundle. |

## Notes
Weapon poses and aim lift are edited with the [Weapon Pose Editor](Weapon-Pose-Editor).

## Low Crawl (0.1.39 RC36, Testing)

Y or the rebound Crawl key plays an embedded Low Crawl loop: W/S move forward/back, A/D cannot strafe, and the pose holds while stopped. Entering crawl holsters the weapon through native states without dropping it; drawing, firing, reloading, throwing, jumping and kicking are blocked until exit. Select the weapon manually after leaving crawl. Native speed, camera, capsule and overhead standing clearance remain in use. No new config or save format, and no MP downed-state system.

Check both character models and camera views, stopping/reversing, entry during firing/reloading, overhead clearance, manual redraw, save/load and module off/on. Startup confirms `[PlayerBody] Low Crawl ready: native Y stance, forward/back only, weapons holstered.` Appearance and performance remain pending Denis's test.
