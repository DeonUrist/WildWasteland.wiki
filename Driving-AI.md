# Driving AI

| Field | Value |
|---|---|
| Module | Patrols |
| Framework | Crews |
| Status | Testing |
| F6 toggle | `[Patrols] Tactical driving` |
| F7 tools | Patrols & vehicles → Driving AI tuning, AI overlay & debug spawns |
| Source | Apocapatrol 2.14.4 (Pilot.cs) |
| Since | 0.1.0 |

## What it does
The pilot drives hit-and-run attacks: charge with an intercept lead, ram or drive by (template `ramsTargets`), overshoot, turn around, and recover from obstacles (reverse, retry, give up and wait). Feeler rays and a cliff probe avoid rocks and drops, a rollover guard limits steering at speed, travel mode follows traffic routes, and escorts defend their convoy. Decisions run at 10-20 Hz depending on distance.

## How to use
Automatic. Live tuning on the F7 page; the AI overlay shows one line per car.

## Settings
| Where | Setting | Default | Meaning |
|---|---|---|---|
| F6 | `[Patrols] Tactical driving` | true | Varied attack runs and checked camp approaches (world traffic). |
| F7 | `[Patrols / AI] Throttle ... GiveUpDistance, InvertSteering` | see page | 26 tuning values (steering, feelers, recovery, distances); defaults unchanged. |
