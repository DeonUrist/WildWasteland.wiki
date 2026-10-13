# Vehicle HUD And Hotkeys

| Field | Value |
|---|---|
| Module | PlayerBody |
| Framework | Vehicles |
| Status | Testing |
| F6 toggle | `[PlayerBody / Vehicles] VehicleStatusHint`, `VehicleHotkeyHint` |
| F7 tools | Player body & animation → Vehicles & ModAPI |
| Source | Apocaplayer 2.3.9 (Car.cs, VehicleHud.cs, GameBindings.cs) |
| Since | 0.1.0 |

## What it does
While driving, small icons in the top right show ignition off, handbrake engaged and a playing cassette with its volume; a list on the left shows the vehicle hotkeys. Headlights follow the game's Headlight control, the cassette player gets start/stop and volume keys.

## How to use
Drive. Cassette: `[Keys] Cassette start/stop` (Z), volume down (-, also keypad -), volume up (=, also + and keypad +).

## Settings
| Where | Setting | Default | Meaning |
|---|---|---|---|
| F6 | `[PlayerBody / Vehicles] VehicleStatusHint` | true | Status icons top right. |
| F6 | `[PlayerBody / Vehicles] VehicleHotkeyHint` | true | Hotkey list on the left (keys work either way). |
| F6 | `[Keys] Cassette start/stop / volume down / volume up` | Z / Minus / Equals | Cassette keys (None = off). |
| F7 | `[PlayerBody / Vehicles] HeadlightsKey` | X | Only used if the game has no Headlight control. |

## Notes
Icons: `Models/Hud/ignition.png`, `handbrake.png`, `cassette.png` (text fallback when missing).
