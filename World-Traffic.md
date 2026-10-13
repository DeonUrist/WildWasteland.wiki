# World Traffic

| Field | Value |
|---|---|
| Module | Patrols |
| Framework | Traffic |
| Status | Testing |
| F6 toggle | `[Patrols] World traffic` |
| F7 tools | Patrols & vehicles → World traffic |
| Source | Apocapatrol 2.14.4 (WorldTraffic.cs, Traffic*.cs, RoadPath.cs, RoadPlanner.cs) |
| Since | 0.1.0 |

## What it does
Persistent traffic instead of the spawn timer: camps are discovered on the map (and from the NPC module's baked camp maps), patrols and convoys travel between them on sparse routes influenced by the map's roads (captured from MapMagic, cached on disk, planned on a worker thread), and become real cars within `LoadRange` (state captured when they unload again: crew health, parts, fluids, turrets). Patrols see and hear you and search your last known position; convoy escorts guard their trucks; Coyote roamers visit points of interest; arrived groups wait and leave. Cleared camps stop supporting traffic.

## How to use
Turn on `[Patrols] World traffic` (experimental, opt in). Status and tuning on the F7 page.

## Settings
| Where | Setting | Default | Meaning |
|---|---|---|---|
| F6 | `[Patrols] World traffic` | false | Opt in. |
| F6 | `[Patrols / World traffic] PatrolSpeedKmh, ConvoySpeedKmh, Camp traffic range` | 55, 38, 2500 | Simulation speeds, camp radius. |
| F7 | `[Patrols / Traffic tuning] FollowRoads, MaxRoadConnectorMetres, MaxGroups, MaxRealCars, LoadRange, UnloadRange, DestinationGraceSeconds, ConvoyGuardRange, PatrolMemorySeconds` | true, 350, 24, 24, 650, 1000, 180, 300, 20 | Simulation limits. |

## Notes
The traffic state is saved with the game. Road cache: `config\WildWasteland\Patrols\roads\` (the old `config\Apocapatrol.roads\` is read as well).
