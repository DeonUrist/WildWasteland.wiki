# Idle Behaviour

| Field | Value |
|---|---|
| Module | NPC |
| Framework | Brain |
| Status | Testing |
| F6 toggle | `[NPC] EnableIdleBehavior` |
| F7 tools | NPC AI & navigation → Idle & movement |
| Source | NPCAI 1.9.15 (Idle.cs) |
| Since | 0.1.0 |

## What it does
Camp raiders remember their spawn point. When nothing is going on they run back home (with the camp map), and near the camera they walk short rounds to 1-4 patrol points. Searching a spot they walk a short round instead of standing, and they walk to the spots they go to check like they walk home. Coyote towns optionally too.

## How to use
Automatic (needs `[NPC] EnableNpcDetection`).

## Settings
| Where | Setting | Default | Meaning |
|---|---|---|---|
| F6 | `[NPC] EnableIdleBehavior` | true | On/off. |
| F6 | `[NPC] CoyotesIdle` | false | Also for Coyote towns. |
| F7 | `[NPC / Idle] ReturnDelay` | 0 | Seconds before heading home after a fight. |
| F7 | `[NPC / Idle] ReturnTries / RetrySeconds` | 10 / 5 | Failed attempts before home is forgotten; pause between tries. |
| F7 | `[NPC / Idle] WalkRadius` | 200 | Camp walks only within this distance of the camera, m. |
