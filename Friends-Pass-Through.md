# Friends Pass Through

| Field | Value |
|---|---|
| Module | NPC |
| Framework | Navigation |
| Status | Testing |
| F6 toggle | `[NPC] FriendsPassThrough` |
| F7 tools | NPC AI & navigation → Navigation & baking |
| Source | NPCAI 1.9.15 (Passthrough.cs) |
| Since | 0.1.0 |

## What it does
NPCs of the same faction walk through each other in doorways, passages and cave tunnels while they fight, search or walk home - no blocking a passage. Solid again once both are idle and apart; in the open they still bump.

## How to use
Automatic (needs `[NPC] EnableNpcDetection`).

## Settings
| Where | Setting | Default | Meaning |
|---|---|---|---|
| F6 | `[NPC] FriendsPassThrough` | true | On/off. Off restores every ignored collision. |
