# Turret Spot Editor

| Field | Value |
|---|---|
| Module | Patrols |
| Framework | Editor |
| Status | Testing |
| F6 toggle | - |
| F7 tools | Seat & turret poses → Turret spot editor |
| Source | Apocapatrol 2.14.4 (TurretSpotter.cs, Rider.cs RiderApi) |
| Since | 0.1.0 |

## What it does
Glowing markers on the human turret spots of the nearest raider car (yellow = selected, orange = others, green = forward) and numpad keys to move the selected spot; save writes it into the car's template file (riderPos / riderPos2 ...).

## How to use
F7 → Turret spot editor: switch it on, close F7. Numpad 8/2 forward/back, 4/6 left/right, 7/9 down/up (Shift x5), 0 next turret, 5 save, . markers. The page shows the nearest car, the selected spot and its position, with Next / Save buttons and the markers switch.

## Settings
| Where | Setting | Default | Meaning |
|---|---|---|---|
| F7 | `[Patrols / Debug] TurretSpotEditor` | false | On/off. |

## Notes
Was the Apocaspotter plugin, then `[Debug] TurretSpotEditor`. Markers are destroyed when the module stops.
