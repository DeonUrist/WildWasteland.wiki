# Rustliner Doorways

| Field | Value |
|---|---|
| Module | PlayerBody |
| Framework | Vehicles |
| Status | Testing |
| F6 toggle | `[PlayerBody / Vehicles] RustlinerDoorways` |
| F7 tools | - |
| Source | Apocaplayer 2.3.9 (RustlinerDoors.cs) |
| Since | 0.1.0 |

## What it does
You no longer get stuck on the door frames of the Rustliner bus: while you stand in a side or rear doorway, only your own collision capsule ignores the frame boxes there. Bullets, items and the rest of the bus keep colliding as before.

## How to use
Automatic on foot.

## Settings
| Where | Setting | Default | Meaning |
|---|---|---|---|
| F6 | `[PlayerBody / Vehicles] RustlinerDoorways` | true | Doorway clearance for the player. |

## Notes
Buses next to you are found within a second, every bus in the scene every 10 s. All collision changes are undone when you leave the doorway or the feature is turned off.
