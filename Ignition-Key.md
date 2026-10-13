# Ignition Key

| Field | Value |
|---|---|
| Module | PlayerBody |
| Framework | Vehicles |
| Status | Testing |
| F6 toggle | `[PlayerBody / Vehicles] IgnitionKey` |
| F7 tools | - |
| Source | Apocaplayer 2.3.9 (IgnitionControl.cs, Car.cs) |
| Since | 0.1.0 |

## What it does
Adds an "Ignition" row to the game's own Controls screen (after Handbrake, default E). In the driver's seat one press turns the key and starts the engine (the game's own two clicks, with its sounds), another press stops it.

## How to use
Rebind it in the game's Controls screen like any other control. Sit in a car and press it.

## Settings
| Where | Setting | Default | Meaning |
|---|---|---|---|
| F6 | `[PlayerBody / Vehicles] IgnitionKey` | true | The Ignition row, the hotkey and its hint. |

## Notes
The binding is kept in `config\WildWasteland\PlayerBody\ignition-key.txt` (the game drops unknown rows when it loads its bindings, so the row is added again every start). Turning the feature or the module off removes the row.
