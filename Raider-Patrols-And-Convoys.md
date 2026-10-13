# Raider Patrols And Convoys

| Field | Value |
|---|---|
| Module | Patrols |
| Framework | Spawning |
| Status | Testing |
| F6 toggle | `[Patrols] Automatic spawns` |
| F7 tools | Patrols & vehicles → Spawning & cleanup, Patrol editor |
| Source | Apocapatrol 2.14.4 (Convoy.cs, Patrol.cs, EventBudget.cs, EditorData.cs) |
| Since | 0.1.0 |

## What it does
Raider patrols (a few fast cars) and convoys (loot trucks with escorts) appear while you travel. Heat grows with the game's Distance Travelled (25 % per `HeatIntervalKm`) and boss kills; a cooldown clock rolls the next spawn between `MinConvoyCooldown` and `MaxConvoyCooldown` (a little shorter at high heat). Each group (patrol / convoy type) has a minimum distance, minimum boss kills and a chance, set in the patrol editor; the last group is avoided on the next roll. Spawns appear `SpawnDistance` ahead of your car (behind you on foot), wait for saves to finish, and stay inside the car caps. With world traffic on, groups travel between camps instead of spawning on a timer.

## How to use
Automatic. Groups and rosters: F7 → Patrol editor. `Fury Road` unlocks every group from the start. Spawns are postponed while an Apocasaver autosave is due within 30 s.

## Settings
| Where | Setting | Default | Meaning |
|---|---|---|---|
| F6 | `[Patrols] Automatic spawns` | true | Off = no automatic spawns (the clock still runs and skips due raids). |
| F6 | `[Patrols] Fury Road` | false | Ignore every group's minimum distance / boss kills. |
| F6 | `[Patrols / Spawning] MinConvoyCooldown` | 5 | Shortest wait between spawns, minutes. |
| F6 | `[Patrols / Spawning] MaxConvoyCooldown` | 60 | Longest wait; 0 = automatic spawning off. |
| F6 | `[Patrols / Spawning] PatrolSpawnChancePercent` | 80 | Patrol vs convoy split. |
| F6 | `[Patrols / Spawning] PatrolSizePercent` | 100 | Shrink groups for weaker PCs (convoys keep their trucks). |
| F6 | `[Patrols / Spawning] Max patrols / Max convoys` | 3 / 1 | Tracked groups. |
| F6 | `[Patrols / Spawning] Car spawn limit, Max cars in event, Max cars in double event` | true, 5, 6 | Physical car caps per encounter. |
| F7 | `[Patrols / Spawner] MaxHeat` | 3 | Heat cap (300 %). |
| F7 | `[Patrols / Spawner] HeatIntervalKm` | 10 | Km per 25 % heat. |
| F7 | `[Patrols / Spawner] SpawnDistance` | 350 | Spawn distance, m. |

## Notes
The clock and the last group are saved with the game (see Patrols Save Data). Performance: the spawner's tick is a cheap countdown; builds are spread over several frames.
