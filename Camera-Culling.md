# Camera Culling

| Field | Value |
|---|---|
| Module | PlayerBody |
| Framework | Camera |
| Status | Testing |
| F6 toggle | `[PlayerBody / Camera culling] CameraCulling`, `CameraCullingInVehicles` |
| F7 tools | Player body & animation → Camera |
| Source | Apocaplayer 2.3.9 (OcclusionCutaway.cs, Cave.cs) |
| Since | 0.1.0 |

## What it does
A prototype alternative to the camera moving in front of obstacles: the camera keeps its distance and whatever stands between it and your character becomes see-through in a soft window around the body (roofs and vehicles get a larger window). Off inside caves.

## How to use
Turn on `CameraCulling` (and `CameraCullingInVehicles` for driving). Needs `Models/apocaplayer_camera.bundle`; without it the normal collision camera is used.

## Settings
| Where | Setting | Default | Meaning |
|---|---|---|---|
| F6 | `[PlayerBody / Camera culling] CameraCulling` | false | See-through window in third person. |
| F6 | `[PlayerBody / Camera culling] CameraCullingInVehicles` | false | Also while driving. |
| F7 | `[PlayerBody / Camera culling] OcclusionOpacity` | 0.2 | Opacity of blocking geometry inside the window. |
| F7 | `[PlayerBody / Camera culling] OcclusionRadius` | 0.55 | Window width around the character, m. |

## Notes
Costs up to two extra camera renders (3/4 resolution) in frames where something is cut away; the F7 Camera page shows the blocker count.
