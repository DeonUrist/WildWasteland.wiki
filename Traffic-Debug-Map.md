# Traffic Debug Map

| Field | Value |
|---|---|
| Module | Patrols |
| Framework | Traffic |
| Status | Testing |
| F6 toggle | - |
| F7 tools | Patrols & vehicles → World traffic |
| Source | Apocapatrol 2.14.4 (TrafficMap.cs, TrafficMapInk.cs) |
| Since | 0.1.0 |

## What it does
On the game's debug map: every traffic route as a line, group labels, cleared camps, battle skulls and merchants.

## How to use
F7 → World traffic → DebugMap on, then open the game's debug map.

## Settings
| Where | Setting | Default | Meaning |
|---|---|---|---|
| F7 | `[Patrols / Traffic tuning] DebugMap` | false | Draw routes. |
| F7 | `[Patrols / Traffic tuning] Real patrol names` | true | Group names instead of Patrol / Convoy. |
| F7 | `[Patrols / Traffic tuning] hide route type` | false | All gray, "Distant traffic". |

## Notes
One 512 x 512 texture redrawn at most 2.5 times per second while the map is open.
