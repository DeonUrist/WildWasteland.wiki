# Structure Maps

| Field | Value |
|---|---|
| Module | NPC |
| Framework | Navigation |
| Status | Testing |
| F6 toggle | `[NPC] EnableNpcPathfinding` |
| F7 tools | NPC AI & navigation → Navigation & baking |
| Source | NPCAI 1.9.15 (Nav.cs) |
| Since | 0.1.0 |

## What it does
Camps, buildings and caves are mapped into walkability grids (floors, body clearance, walls, low lips to hop) in the background as you approach, nearest first. NPCs inside a mapped structure follow routes to their target or out through the best exit instead of running into walls; maps also give cover spots, patrol and search points and nest floors.

## How to use
Automatic. A map is baked in small slices per frame (faster when an NPC is waiting for it or you are at the place).

## Settings
| Where | Setting | Default | Meaning |
|---|---|---|---|
| F6 | `[NPC] EnableNpcPathfinding` | true | Brain and maps on/off. |
| F7 | `[NPC / Nav] BakeRange` | 200 | Map a structure when you come within this distance, m. |
| F7 | `[NPC / Nav] CellSize` | 0.5 | Map resolution, m. |
| F7 | `[NPC / Nav] Margin` | 4 | Open ground mapped around the outline, m. |
| F7 | `[NPC / Nav] MaxStep` | 0.25 | Largest walkable step between cells, m. |
| F7 | `[NPC / Nav] BakeBudgetMs` | 1 | CPU time per frame for mapping, ms. |
| F7 | `[NPC / Nav] FieldSeconds` | 1 | Route reuse time, s. |
| F7 | `[NPC / Debug] NavDump` | false | BMP pictures of every map. |

## Notes
The Patrols module reads the baked maps through `Services.Npc.Structures` (camp bounds, a drivable floor). After a floating-origin jump the maps are shifted with the world and the route caches are rebuilt.
