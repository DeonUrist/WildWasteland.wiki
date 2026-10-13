# NPC Sandstorms

| Field | Value |
|---|---|
| Module | NPC |
| Framework | Hazards |
| Status | Testing |
| F6 toggle | `[NPC] Storms` |
| F7 tools | NPC AI & navigation → Hazards (nests, webs, storms) |
| Source | NPCAI 1.9.15 (Storm.cs, Senses.cs) |
| Since | 0.1.0 |

## What it does
Inside a sandstorm (or where ApocaDustStorm's dust is hazardous) NPCs see 80 % and hear 50 % as far; NPCs shoved by a tornado funnel forget what they were doing (unless they see you right now).

## How to use
Automatic.

## Settings
| Where | Setting | Default | Meaning |
|---|---|---|---|
| F6 | `[NPC] Storms` | true | On/off. |
| F7 | `[NPC / Senses] StormSight / StormHearing` | 80 / 50 | % of normal sight / hearing. |
| F7 | `[NPC / Senses] StormRadius` | 2500 | A storm covers this far around its centre, m. |
