# Smooth Aim Down Sights

| Field | Value |
|---|---|
| Module | PlayerBody |
| Framework | Animation |
| Status | Testing |
| F6 toggle | `[PlayerBody] SmoothAimDownSights` |
| F7 tools | Player body & animation → Camera |
| Source | Apocaplayer 2.3.9 (AimTransition.cs) |
| Since | 0.1.0 |

## What it does
In first person the game jumps the gun between hip and sights in one or two frames. The move now takes a short, eased time from wherever the gun is.

## How to use
Automatic when aiming down sights (right mouse button).

## Settings
| Where | Setting | Default | Meaning |
|---|---|---|---|
| F6 | `[PlayerBody] SmoothAimDownSights` | true | Eased hip <-> sights move. |
| F7 | `[PlayerBody / Camera] AimDownSightsTime` | 0.2 | Seconds for the move; 0 = the game's own. |

## Notes
Turning it (or the module) off restores the game's own tween speed and easing.
