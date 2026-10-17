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

RC31 (0.1.34) vehicle routes prefer roads and gentler continuous terrain, including Vistas replacement roads when that optional mod is installed. Vehicle departures wait when the terrain is unavailable or no safe continuous route is found; they no longer fall back to an unchecked cross-country route. Saved remaining routes are checked before travel resumes. Test cars and heavy convoys separately around hills, road bends and camp entrances; foot routes retain their existing rules. Status remains Testing.

### Foot patrols (0.1.23 RC20, Testing)

Game → World → Foot patrols defaults On and requires world traffic. Groups of 2–5 Scrapyard/Coyote travelers leave uncleared camps at least 500 m from the player, visit real POIs and return. They simulate at distance and become NPCs nearby; a loaded destination receives them as residents. Crew stranded without a usable car can form foot journeys after combat. Journeys persist in the existing traffic sidecar. They have no route ink or compass markers; moving map dots/names follow World traffic markers, fog and Map markers ambiguity.

New tuning is under Patrols / Traffic tuning in tools.cfg: maximum generated groups 2, spawn chance 35%, checks 60 s, simulated speed 1.3 m/s, load/unload 280/400 m, preferred POI distance 1000 m and source distance 500 m. [Detailed settings and tests](https://github.com/DeonUrist/WildWasteland/blob/v0.1.23/notes/feature-crew-foot-patrols.md). Status remains Testing.
The traffic state is saved with the game. Road cache: `config\WildWasteland\Patrols\roads\` (the old `config\Apocapatrol.roads\` is read as well).
