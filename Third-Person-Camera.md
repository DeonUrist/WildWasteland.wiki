# Third Person Camera

| Field | Value |
|---|---|
| Module | PlayerBody |
| Framework | Camera |
| Status | Testing |
| F6 toggle | `[PlayerBody] ThirdPerson`, `ToggleObserving`, `DynamicCrosshair` |
| F7 tools | Player body & animation → Camera |
| Source | Apocaplayer 2.3.9 (ThirdPerson.cs, Cave.cs) |
| Since | 0.1.0 |

## What it does
The game's Change Camera key switches to a camera behind your shoulder, on foot and in cars (it replaces the game's car camera, so the ignition, cassette and door stay usable). The mouse wheel zooms (remembered separately on foot and in cars), the Observe key orbits the camera around you, the right mouse button zooms in with non-scoped guns, binoculars and scopes switch to the game's own view while raised, and with a weapon drawn the crosshair moves to where your shots really land. The camera moves in front of obstacles (or see [Camera Culling](Camera-Culling)).

## How to use
Press the game's Change Camera key. Hold (or with `ToggleObserving` press) the Observe key to orbit. Mouse wheel = distance (not while carrying an item).

## Settings
| Where | Setting | Default | Meaning |
|---|---|---|---|
| F6 | `[PlayerBody] ThirdPerson` | true | Change Camera switches to third person. |
| F6 | `[PlayerBody] ToggleObserving` | false | Observe key toggles instead of hold. |
| F6 | `[PlayerBody] DynamicCrosshair` | true | Crosshair follows the real hit point with a weapon drawn. |
| F6 | `[Keys] Observe (third person)` | LeftAlt | Orbit key. |
| F7 | `[PlayerBody / Camera] ThirdPersonDistance / ThirdPersonCarDistance` | 2.4 / 5.5 | Camera distance on foot / in a car (also set by the wheel). |
| F7 | `[PlayerBody / Camera] ThirdHeight / ThirdShoulder / ThirdCarHeight` | 0.25 / 0.45 / 1.1 | Camera placement, m. |
| F7 | `[PlayerBody / Camera] OrbitSpeed` | 3 | Degrees per mouse step while orbiting. |
| F7 | `[PlayerBody / Camera] EnableMMB` | false | Middle mouse also orbits (the game rotates held items with it). |

## Notes
Shots, picks and use still start from your first-person eye: only the picture is drawn from behind. After every frame the camera's matrices are reset so the game's mouse picks stay correct.

From 0.1.12 RC9, optional ApocaChaseCamera 0.2.5 can use its original Apocaplayer bridge with WW's PlayerBody types. ChaseCamera retains the unarmed driving camera, aim recenter, cutaway and origin handling; armed and special views retain their original ownership rules. Keep it installed separately. Vanilla UI uses its original instruments; CleanHUD shows smaller unboxed speed/RPM/gear text above the weapon panel. Status remains Testing; [RC9 test steps](https://github.com/DeonUrist/WildWasteland/blob/v0.1.12/notes/release-0.1.12-RC9.md).
