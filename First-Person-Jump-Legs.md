# First Person Jump Legs

| Field | Value |
|---|---|
| Module | PlayerBody |
| Framework | Camera |
| Status | Done |
| F6 toggle | `[PlayerBody] FirstPersonJumpLegs` |
| F7 tools | Player body & animation → First person |
| Source | Apocaplayer 2.3.9 (FirstPersonJump.cs) |
| Since | 0.1.0 |

## What it does
Fixed in v0.1.2 (#9). Crouched jumps keep the animated body inside the crouched player capsule, so the body does not rise above the first-person camera. The animation supplies the leg bends without extra thigh or knee rotations. Landing blends back to idle or locomotion without the floating recovery bounce.

The Guns module follows the final animated head position for jump headshots in both first and third person.

## How to use
Automatic with `BodyFirstPerson` on.

## Settings
| Where | Setting | Default | Meaning |
|---|---|---|---|
| F6 | `[PlayerBody] FirstPersonJumpLegs` | true | Retained; enables verbose jump alignment diagnostics when VerboseLog is on. |
| F7 | `[PlayerBody / First person] FirstPersonJumpKneeCorrection` | 1 | Retained for config compatibility; extra thigh correction was removed in v0.1.2. |
