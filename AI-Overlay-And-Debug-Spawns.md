# AI Overlay And Debug Spawns

| Field | Value |
|---|---|
| Module | Patrols |
| Framework | Editor |
| Status | Testing |
| F6 toggle | - |
| F7 tools | Patrols & vehicles → AI overlay & debug spawns |
| Source | Apocapatrol 2.14.4 (Patrol.cs OnGUI, Pilot.OverlayLine, Convoy.OverlayLine, WorldTraffic.OverlayLine) |
| Since | 0.1.0 |

## What it does
One on-screen line per AI car (state, speed, gear, target angle, steering, feelers, roll, recoveries), or the spawn clock / traffic summary when no raider car drives. The page also shows live counts and switches the editor's test spawns.

## How to use
F7 → AI overlay & debug spawns.

## Settings
| Where | Setting | Default | Meaning |
|---|---|---|---|
| F7 | `[Patrols / Debug] AiOverlay` | false | The overlay. |
| F7 | `[Patrols / Debug] AllowDebugSpawns` | false | Spawn controls in the patrol editor. |
| F7 | `[Patrols / Debug] Hide missing-FSM warnings` | true | Quiet the game's "Could not find FSM" log spam. |
| F7 | `[Patrols / Debug] ExitSpeedKmh` | 30 | You can leave your car below this speed (the game's own limit is 21.6 km/h). |
