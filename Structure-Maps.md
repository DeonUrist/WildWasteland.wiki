# Structure Maps

| Field | Value |
|---|---|
| Module | NPC |
| Framework | Navigation |
| Status | Testing |
| F6 toggle | `[NPC] EnableNpcPathfinding` |
| F7 tools | NPC AI & navigation → Navigation & baking / Debug: cache reset, vanilla export and purple map diagnostic |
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

## Persistent maps (0.1.33 RC30, Testing)

Compatible grids persist as prefab templates across sessions and placements, including yaw/elevation changes. Native discovery also covers numbered wrecks and Starter_Area; supported custom static POIs use native naming or the SpawnerStatic root tag. Reading/writing uses bake slices and incompatible/corrupt maps rebake. Patrols reads transformed floor points for arrival/departure anchors. The grid still has one floor per horizontal cell; terrain joins, caves and rotated placements need in-game acceptance.

Read-only vanilla maps load from the DLL or `plugins/WildWasteland/NPC/NavMaps/Vanilla`. Missing/custom maps save under `config/WildWasteland/NPC/NavMaps/Custom`; legacy loose plugin maps remain readable. RC31 includes 41 captured maps covering all 39 vanilla POI types, with two signatures each for Camp_10 and Building_7. NPC Debug offers Reset custom pathfinding baked data and Export vanilla pathfinding maps. Reset preserves vanilla packs/exports; export writes candidates to `VanillaExport` for capture on clean native geometry, followed by in-game review before embedding.

The optional collection aid tools.cfg `[NPC / Debug] HighlightUnbakedMapPois` defaults false from RC31: when enabled, visible map icons for uncaptured POI types turn light purple until a bake is saved. This overrides allegiance/ambiguity colors, respects fog/Off and leaves the compass intact. Disable Highlight unbaked POIs on map (light purple) on NPC Debug or its F3 Debug switch to immediately restore normal colors. Existing saved choices are retained.

Enable NPC verbose logging, wait for `Nav: saved map <prefab>`, restart and expect `Nav: loaded map <prefab>`. Check NPC routes, another yaw/elevation, cave floors and Patrols anchors before acceptance. See [RC30 checks](https://github.com/DeonUrist/WildWasteland/blob/v0.1.33/notes/release-0.1.33-RC30.md). Status remains Testing.
