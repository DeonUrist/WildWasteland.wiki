# Vehicle HUD And Hotkeys

| Field | Value |
|---|---|
| Module | PlayerBody |
| Framework | Vehicles |
| Status | Done |
| F6 toggle | `[PlayerBody / Vehicles] VehicleStatusHint`, `VehicleHotkeyHint` |
| F7 tools | Player body & animation → Vehicles & ModAPI |
| Source | Apocaplayer 2.3.9 (Car.cs, VehicleHud.cs, GameBindings.cs) |
| Since | 0.1.0 |

## What it does
While driving, small icons in the top right show ignition off, handbrake engaged and a playing cassette with its volume; a list on the left shows the vehicle hotkeys. The list reads Headlight and Handbrake bindings from the game's Controls screen; the game handles those actions. The mod adds cassette start/stop and volume shortcuts, which have no equivalent game controls.

## How to use
Rebind Headlight and Handbrake in the game's Controls screen; their hints update automatically. Drive. Cassette: `[Keys] Cassette start/stop` (Z), volume down (-, also keypad -), volume up (=, also + and keypad +).

## Settings
| Where | Setting | Default | Meaning |
|---|---|---|---|
| F6 | `[PlayerBody / Vehicles] VehicleStatusHint` | true | Status icons top right. |
| F6 | `[PlayerBody / Vehicles] VehicleHotkeyHint` | true | Hotkey list on the left (keys work either way). |
| F6 | `[Keys] Cassette start/stop / volume down / volume up` | Z / Minus / Equals | Cassette keys (None = off). |

## Notes
Icons: `Models/Hud/ignition.png`, `handbrake.png`, `cassette.png` (text fallback when missing).

Resolved on 2026-10-13 (issue #17): removed the redundant HeadlightsKey option and extra light-toggle action. Vehicle status icons and native control hints remain available.

RC19 hotkey fix (Testing): PlayerBody no longer suppresses the native INPUT_Headlight handler while seated. HEADLIGHTS and its rebound key use the game's dashboard-switch events in either camera view. Test repeated key presses and alternating the panel click with the key; each action should toggle the lights once.
