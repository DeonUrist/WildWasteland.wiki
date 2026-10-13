# Simple Convoy Bandits

| Field | Value |
|---|---|
| Module | NPC |
| Framework | Brain |
| Status | Testing |
| F6 toggle | - |
| F7 tools | NPC AI & navigation → Brain & combat |
| Source | NPCAI 1.9.15 (SimpleBandits.cs, Api.cs) |
| Since | 0.1.0 |

## What it does
Convoy raiders the Patrols module marks get cheap senses and a simple brain (look every 0.8 s, think every 0.6 s, hold at 70 % of the gun's reach with a clear line, one obstacle sweep). Keeps big convoys affordable.

## How to use
Automatic, through `Services.Npc.SetSimpleConvoyBandit*` (Patrols).

## Settings
| Where | Setting | Default | Meaning |
|---|---|---|---|
| - | (none) | - | Driven by the Patrols module; its convoy settings decide who is marked. |
