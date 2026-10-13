# Ignition Key

| Field | Value |
|---|---|
| Module | PlayerBody |
| Framework | Vehicles |
| Status | Verified |
| F6 toggle | `[PlayerBody / Vehicles] IgnitionKey` |
| F7 tools | - |
| Source | Apocaplayer 2.3.9 (IgnitionControl.cs, Car.cs) |
| Since | 0.1.0 |

## What it does
Adds an "Ignition" row to the game's own Controls screen (after Handbrake, default E). In the driver's seat each press performs one click on the car's ignition/start panel, using its current state and configured events. On a standard car, the first press turns the ignition on, the second cranks the engine, and a press while running stops it. The vehicle hotkey hint shows the next action: Ignition On, Start Engine or Stop Engine; during transitions it shows Ignition (wait).

## How to use
Rebind it in the game's Controls screen like any other control. Sit in the driver's seat and press it once for each panel action. You can look away from the panel, including in third person. You can alternate between the key and clicking the panel; both follow the same sequence.

## Settings
| Where | Setting | Default | Meaning |
|---|---|---|---|
| F6 | `[PlayerBody / Vehicles] IgnitionKey` | true | The Ignition row, the hotkey and its hint. |

## Notes
The binding is kept in `config\WildWasteland\PlayerBody\ignition-key.txt` (the game drops unknown rows when it loads its bindings, so the row is added again every start). Turning the feature or the module off removes the row.

The hotkey feeds one press through the ignition panel's own input action, preserving its engine checks, sounds and event handling by other mods.

Verified in game by Denis on 2026-10-13 after correcting hotkey handling while looking away from the ignition panel (issue #18).
