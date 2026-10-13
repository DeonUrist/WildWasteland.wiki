# Patrols Cleanup

| Field | Value |
|---|---|
| Module | Patrols |
| Framework | Spawning |
| Status | Testing |
| F6 toggle | `[Patrols] Cleanup` |
| F7 tools | Patrols & vehicles → Spawning & cleanup |
| Source | Apocapatrol 2.14.4 (Cleanup.cs) |
| Since | 0.1.0 |

## What it does
Raider cars you left behind are removed with their crew, parts and cargo (also from the game's save lists), so they do not pile up in the world and the save. A car you ever sat in is never removed. A car goes after `RemoveAfterMinutes` beyond `MinDistance`, or at once (farthest first) while there are more than `MaxCars` raider cars.

## How to use
Automatic (checks every 5 s).

## Settings
| Where | Setting | Default | Meaning |
|---|---|---|---|
| F6 | `[Patrols] Cleanup` | true | Was a hidden setting. |
| F7 | `[Patrols / Cleanup] RemoveAfterMinutes` | 10 | 0 = never by time. |
| F7 | `[Patrols / Cleanup] MaxCars` | 30 | 0 = no limit. |
| F7 | `[Patrols / Cleanup] MinDistance` | 800 | Cars closer than this are kept, m. |
