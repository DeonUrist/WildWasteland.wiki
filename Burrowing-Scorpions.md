# Burrowing Scorpions

| Field | Value |
|---|---|
| Module | NPC |
| Framework | Animals |
| Status | Testing |
| F6 toggle | `[NPC] Burrow` |
| F7 tools | NPC AI & navigation → Animals |
| Source | NPCAI 1.9.15 (Burrow.cs) |
| Since | 0.1.0 |

## What it does
Small scorpions sink into sand when calm (eyes above the surface, 360 degree view) and come up every 10-30 s; they let you come within 3-5 m before bursting out. Big scorpions also hunt underground: they dive, travel under the sand and come up behind their enemy, with the sand worm's puff and sound.

## How to use
Automatic (needs `[NPC] EnableNpcDetection`). Only on open terrain (sand).

## Settings
| Where | Setting | Default | Meaning |
|---|---|---|---|
| F6 | `[NPC] Burrow` | true | On/off. |
| F7 | `[NPC / Burrow] Prefabs` | Scorpion_Small | Who burrows. |
| F7 | `[NPC / Burrow] MinSeconds / MaxSeconds` | 10 / 30 | Burrow cycle, s. |
| F7 | `[NPC / Burrow] AmbushMin / AmbushMax / SeenFrom` | 3 / 5 / 5 | Ambush distance; others notice a burrowed one only this close, m. |
| F7 | `[NPC / Burrow] Depth / BurrowSeconds / RiseSeconds` | 0.75 / 0.9 / 0.7 | How deep, how fast. |
| F7 | `[NPC / Burrow] UseTextureLayers / SandKeywords / TerrainIsSand` | false / sand / true | What counts as sand. |
| F7 | `[NPC / Burrow] Fx*` | 0.3 / 0.35 / 1.5 / 45 | Puff size, volume, pitch, range. |
| F7 | `[NPC / Hunt] Prefabs` | Scorpion_Big | Who hunts underground. |
| F7 | `[NPC / Hunt] Range / MaxDistance / Behind` | 15 / 60 / 2.5 | Hunt distances, m. |
| F7 | `[NPC / Hunt] Cooldown / DiveSeconds / RiseSeconds / TravelSpeedFactor` | 6 / 1.6 / 1 / 2 | Hunt timing. |

## Notes
Switching the module off brings a travelling hunter back up where it dived.
