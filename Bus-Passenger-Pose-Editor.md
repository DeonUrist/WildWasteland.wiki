# Bus Passenger Pose Editor

| Field | Value |
|---|---|
| Module | Patrols |
| Framework | Editor |
| Status | Testing |
| F6 toggle | - |
| F7 tools | Seat & turret poses → Bus passenger pose editor |
| Source | Apocapatrol 2.14.4 (BusPassengerPose.cs) |
| Since | 0.1.0 |

## What it does
Live arm, leg and seat adjustment for seated bus passengers (thighs, knees, upper arms, elbows, wrists, left / right / mirrored, and the seat offset). The saved pose applies to every bus passenger and merchant type.

## How to use
F7 → Bus passenger pose editor: switch it on (or the hotkey), close F7. Num0 joint, Num/ side, Num8/2 bend, Num4/6 sideways, Num7/9 twist, Num5 save, Num. reset. The page has the same as buttons.

## Settings
| Where | Setting | Default | Meaning |
|---|---|---|---|
| F7 | `[Patrols / Debug] Bus passenger pose editor` | false | On/off. |
| F6 | `[Keys] Bus passenger pose editor` | None | Toggle key (the old default Insert is not carried over). |

## Notes
Saved to `Patrols\BusPassengerPose.json` (+ .bak).
