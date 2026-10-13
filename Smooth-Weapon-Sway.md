# Smooth Weapon Sway

| Field | Value |
|---|---|
| Module | PlayerBody |
| Framework | Camera |
| Status | Testing |
| F6 toggle | `[PlayerBody] SmoothWeaponSway` |
| F7 tools | - |
| Source | Apocaplayer 2.3.9 (FirstPersonSway.cs) |
| Since | 0.1.0 |

## What it does
The game's first-person weapon and item sway lags differently from frame to frame when frame times are uneven, which looks jerky when turning. The same sway is now frame-rate independent and follows a smoothed target.

## How to use
Automatic in first person.

## Settings
| Where | Setting | Default | Meaning |
|---|---|---|---|
| F6 | `[PlayerBody] SmoothWeaponSway` | true | Frame-rate independent sway for the first-person weapon / item / flashlight. |

## Notes
Only the `[Sway]` FSMs under the player camera are affected; turning it off continues from the same pose with the game's own sway.
