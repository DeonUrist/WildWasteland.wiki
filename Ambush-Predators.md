# Ambush Predators

| Field | Value |
|---|---|
| Module | NPC |
| Framework | Brain |
| Status | Testing |
| F6 toggle | `[NPC] Ambush` |
| F7 tools | NPC AI & navigation → Animals |
| Source | NPCAI 1.9.15 (Ambush.cs) |
| Since | 0.1.0 |

## What it does
Scorpions and spiders lie in wait: calm, they let you (or another creature) come within 3-5 m before they attack and ignore sounds. Shot, or alarmed by their nest, they come at once from any distance.

## How to use
Automatic (needs `[NPC] EnableNpcDetection`).

## Settings
| Where | Setting | Default | Meaning |
|---|---|---|---|
| F6 | `[NPC] Ambush` | true | On/off. |
| F7 | `[NPC / Ambush] Prefabs` | Scorpion_Small,Scorpion_Big,Spider_Small,Spider_Big | Who lies in wait. |
| F7 | `[NPC / Ambush] MinDistance / MaxDistance` | 3 / 5 | Attack distance, rolled each time they settle, m. |
