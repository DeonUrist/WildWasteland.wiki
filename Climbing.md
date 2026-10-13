# Climbing

| Field | Value |
|---|---|
| Module | PlayerBody |
| Framework | Climbing |
| Status | Testing |
| F6 toggle | `[PlayerBody / Climbing] Climbing`, `JumpTriggersClimbing` |
| F7 tools | Player body & animation → Climbing |
| Source | Apocaplayer 2.3.9 (Climbing.cs, ClimbGeometry.cs, PlayerTraversal.cs; ex Apocaclimber) |
| Since | 0.1.0 |

## What it does
On foot you can climb onto solid ledges between about 0.45 and 2.5 m: push forward into the ledge and press Jump (or the alternative climb key). Waist-high and high ledges use their own climb animations; the weapon is stowed and in first person the camera follows the head. Parked cars work; a climb is cancelled safely if the surface moves.

## How to use
Walk into a ledge holding forward and press the game's Jump key (with `JumpTriggersClimbing`), or the `[Keys] Climb (alternative key)`.

## Settings
| Where | Setting | Default | Meaning |
|---|---|---|---|
| F6 | `[PlayerBody / Climbing] Climbing` | true | Ledge climbing. |
| F6 | `[PlayerBody / Climbing] JumpTriggersClimbing` | true | Jump climbs when pushing into a reachable ledge. |
| F6 | `[Keys] Climb (alternative key)` | None | Separate climb key. |
| F7 | `[PlayerBody / Climbing] MinimumHeight / MaximumHeight` | 0.45 / 2.5 | Ledge height range, m. |
| F7 | `[PlayerBody / Climbing] Reach` | 0.85 | Max distance to the face, m. |
| F7 | `[PlayerBody / Climbing] WaistHeightLimit` | 1.25 | Higher ledges use the high climb. |
| F7 | `[PlayerBody / Climbing] AnimationSpeed` | 1.5 | Climb playback speed. |

## Notes
Needs `Models/apocaplayer_climbing.bundle`. The F7 Climbing page shows why the last climb attempt was rejected. A floating-origin jump during a climb moves the climb path with the world.
