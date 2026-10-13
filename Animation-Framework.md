# Animation Framework

| Field | Value |
|---|---|
| Module | PlayerBody |
| Framework | Animation |
| Status | Testing |
| F6 toggle | `[PlayerBody] Enabled` |
| F7 tools | Player body & animation → Animation framework |
| Source | Apocaplayer 2.3.9 (ModAPI.cs, ModCharacter.cs, CharPlan.cs, PlayerTraversal.cs) |
| Since | 0.1.0 |

## What it does
The player's animation set is offered to the other modules as `Services.Animation` (formerly Apocaplayer's ModAPI): any humanoid NPC or turret rider can be animated exactly like your character - locomotion, aiming, reloads, throws, strikes, weapon in hand at the tuned poses. The NPC module's gunmen and the Patrols module's turret riders use it; when this module is off they fall back to their own animations.

## How to use
Automatic. The F7 Animation framework page shows whether the bundle is loaded, how many clips are offered and which characters are animated right now.

## Settings
| Where | Setting | Default | Meaning |
|---|---|---|---|
| F7 | `[PlayerBody / Model] AnimationBundle` | Models/apocaplayer_anims.bundle | The Mixamo clip bundle (loaded once per game start). |
| F7 | `[PlayerBody / ModAPI] VerboseModApi` | false | Log every decision of every animated character (with [Debug] VerboseLog). |

## Notes
Interface: `IAnimationApi` (Ready, ClipNames, GetClip, WeaponKey/Kind, WeaponPose, reload helpers, NativeSpeed, Attach, Find) and `IAnimatedCharacter` (inputs Crouched/Aiming/Firing/Airborne/AimPitch/Velocity, commands SetWeapon/Shoot/Reload/Pump/Jump/Kick/Throw/Strike, Suspended, Dispose). Characters are ticked once per frame after the Animators.
