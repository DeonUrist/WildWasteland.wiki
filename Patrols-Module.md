# Patrols, traffic & War Rig (module Patrols)

| Field | Value |
|---|---|
| Module | Patrols |
| Framework | - |
| Status | Testing |
| F6 toggle | `[Patrols] Enabled` |
| F7 tools | Patrols & vehicles → Patrol editor, Template recorder, World traffic, AI overlay & debug spawns, Driving AI tuning, Combat tuning, Spawning & cleanup, War Rig; Seat & turret poses → Turret spot editor, Bus passenger pose editor, Driver & passenger poses, Raider arm & weapon poses, Turret rider pose; Merchants → Merchant item placement, Merchants |
| Source | Apocapatrol 2.14.4, War Rig 1.1.3, debug MerchantSpotter 1.0.2 |
| Since | 0.1.0 |

## What it does
Raider cars driven by an AI: vehicles built from JSON templates out of the game's own frames and parts, live crews (driver, passenger, human turrets on the roof and trailer) that drive, shoot, ram, bail out and fight on foot, patrols and convoys that spawn by distance travelled and boss kills, or - with world traffic on - travel persistently between the camps of the map, fight each other (Scrapyard vs Coyotes) and include travelling merchant buses. Loot trucks, paint jobs, explosions and wrecks, a cleanup of cars you left behind, and the editors to make your own patrols and templates. The War Rig tanker trailer (for the Rustchief) is part of this module.

It replaces the standalone **Apocapatrol** (`com.denis.apocalypter.apocapatrol`), **War Rig** (`com.denis.apocalypter.warrig`) and the debug **Merchant Object Spotter** (`com.denis.apocalypter.merchantspotter`) mods; remove `BepInEx\plugins\Apocapatrol\`, `BepInEx\plugins\WarRig\` and the MerchantSpotter DLL, otherwise this module stays off and says so in the log and on the F7 Modules page. Their data (templates, layouts, poses, textures, sounds, War Rig models) is copied into `BepInEx\plugins\WildWasteland\Patrols\` on the first run; saves keep loading (same ES3 key, same sidecar format, same prefab ids).

## Features
| Page | Framework | F6 toggle |
|---|---|---|
| [Raider Patrols And Convoys](Raider-Patrols-And-Convoys) | Spawning | `[Patrols] Automatic spawns` |
| [Spawn Warning](Spawn-Warning) | Spawning | `[Patrols] Spawn warning` |
| [Patrols Cleanup](Patrols-Cleanup) | Spawning | `[Patrols] Cleanup` |
| [Vehicle Templates](Vehicle-Templates) | Vehicles | - |
| [Custom Paintjobs](Custom-Paintjobs) | Vehicles | `[Patrols] Custom paintjobs` |
| [Car Explosions And Wrecks](Car-Explosions-And-Wrecks) | Vehicles | `[Patrols] Always explode cars` |
| [Raider Music](Raider-Music) | Vehicles | `[Patrols] Raider music` |
| [Integrated Motorcycles](Integrated-Motorcycles) | Vehicles | - |
| [Raider Crews](Raider-Crews) | Crews | `[Patrols] Raiders overheat`, `[Patrols] Simple convoy bandits AI` |
| [Driving AI](Driving-AI) | Crews | `[Patrols] Tactical driving` |
| [Ranged Combat](Ranged-Combat) | Crews | `[Patrols] Ranged combat` |
| [Human Turrets](Human-Turrets) | Crews | `[Patrols] Human turrets` |
| [Ram Damage](Ram-Damage) | Crews | `[Patrols] Ram damage`, `[Patrols] Ram damage in car` |
| [Patrols Melee Wheels](Patrols-Melee-Wheels) | Crews | - |
| [Seat And Arm Poses](Seat-And-Arm-Poses) | Crews | - |
| [World Traffic](World-Traffic) | Traffic | `[Patrols] World traffic` |
| [Faction Battles](Faction-Battles) | Traffic | `[Patrols] Faction battles` |
| [Traffic Debug Map](Traffic-Debug-Map) | Traffic | - |
| [Coyote Merchants](Coyote-Merchants) | Merchants | `[Patrols] Merchants` |
| [Merchant Item Placement](Merchant-Item-Placement) | Editor | - |
| [Patrol Editor](Patrol-Editor) | Editor | - |
| [Template Recorder](Template-Recorder) | Editor | - |
| [Turret Spot Editor](Turret-Spot-Editor) | Editor | - |
| [Bus Passenger Pose Editor](Bus-Passenger-Pose-Editor) | Editor | - |
| [AI Overlay And Debug Spawns](AI-Overlay-And-Debug-Spawns) | Editor | - |
| [Patrols Save Data](Patrols-Save-Data) | Persistence | - |
| [War Rig](War-Rig) | WarRig | `[Patrols] War Rig spawns` |
| [War Rig Storm Shelter](War-Rig-Storm-Shelter) | WarRig | - |
| [War Rig Ground Recovery](War-Rig-Ground-Recovery) | WarRig | `[Patrols] War Rig ground recovery` |

## Frameworks (source folders)
| Framework | Folder | What is in it | Pages |
|---|---|---|---|
| Spawning | `src/Modules/Patrols/Spawning/` | The convoy spawner (heat, cooldowns, budget), patrol builds, visibility, cleanup, spawn warning | [Raider Patrols And Convoys](Raider-Patrols-And-Convoys), [Spawn Warning](Spawn-Warning), [Patrols Cleanup](Patrols-Cleanup) |
| Vehicles | `src/Modules/Patrols/Vehicles/` (+ `Motorcycles/`) | JSON vehicle templates, car building, cargo, suspension, trailers, paint, explosions, mod vehicles, the integrated motorcycles | [Vehicle Templates](Vehicle-Templates), [Custom Paintjobs](Custom-Paintjobs), [Car Explosions And Wrecks](Car-Explosions-And-Wrecks), [Raider Music](Raider-Music), [Integrated Motorcycles](Integrated-Motorcycles) |
| Crews | `src/Modules/Patrols/Crews/` | Driver AI (Pilot), passengers, human turrets, poses, ram damage, melee wheels, bail-out, simple-bandit bridge | [Raider Crews](Raider-Crews), [Driving AI](Driving-AI), [Ranged Combat](Ranged-Combat), [Human Turrets](Human-Turrets), [Ram Damage](Ram-Damage), [Patrols Melee Wheels](Patrols-Melee-Wheels), [Seat And Arm Poses](Seat-And-Arm-Poses) |
| Traffic | `src/Modules/Patrols/Traffic/` | Persistent world traffic: roads, camps, routes, factions, battles, the debug map | [World Traffic](World-Traffic), [Faction Battles](Faction-Battles), [Traffic Debug Map](Traffic-Debug-Map) |
| Merchants | `src/Modules/Patrols/Merchants/` | Coyote merchant buses, stock, guards | [Coyote Merchants](Coyote-Merchants) |
| Editor | `src/Modules/Patrols/Editor/` | The patrol ledger, template recorder, turret spot / bus pose / merchant item editors, AI overlay | [Patrol Editor](Patrol-Editor), [Template Recorder](Template-Recorder), [Turret Spot Editor](Turret-Spot-Editor), [Bus Passenger Pose Editor](Bus-Passenger-Pose-Editor), [Merchant Item Placement](Merchant-Item-Placement), [AI Overlay And Debug Spawns](AI-Overlay-And-Debug-Spawns) |
| Persistence | `src/Modules/Patrols/Persistence/` | Save / load of the whole patrol state | [Patrols Save Data](Patrols-Save-Data) |
| WarRig | `src/Modules/Patrols/WarRig/` | The War Rig tanker trailer (ex War Rig 1.1.3): model, layout, spawning, storm shelter, ground recovery | [War Rig](War-Rig), [War Rig Storm Shelter](War-Rig-Storm-Shelter), [War Rig Ground Recovery](War-Rig-Ground-Recovery) |

Jobs (all every frame, on the `WW.Patrols` runner child): `Patrol.Tick`, `TemplateMenu`, `TemplateExporter`, `TurretSpotter`, `BusPassengerPoseEditor`, `Convoy`, `WorldTraffic`, `Cleanup`, `MerchantEditor` (+ LateTick / Gui where the old runner had them). Shared hooks: CreateObject (prefix + postfix), ES3 GetPrefab, SetPosition, LOS 3D, SendEvent, SetFsmFloat.DoSetFsmFloat; module patches: GetGameObjectFsm, ArrayListGetRandom, PlayMakerFSM.OnEnable, Explosion, Tornado and the third-party bridges (see [[Harmony-Hooks]]).

## F6 section `[Patrols]` (Apocasetter)
Feature switches first, then the player-facing values. Every value was migrated from `com.denis.apocalypter.apocapatrol.cfg` / `com.denis.apocalypter.warrig.cfg` on the first run.

| Setting | Default | Meaning |
|---|---|---|
| `Enabled` | true | Whole module. Off at runtime: nothing of Patrols runs (no spawns, no traffic, editors closed, crews and rigs go inert); cars already in the world stay. |
| `Automatic spawns` | true | Patrols / convoys spawn on their own (old `[General] Enabled`). |
| `World traffic` | false | Persistent traffic between camps instead of the spawn timer (old `[World traffic prototype] Enabled`). |
| `Faction battles` | true | Scrapyard and Coyote groups that meet fight each other. |
| `Merchants` | true | Automatic Coyote merchant routes. |
| `Human turrets` | true | Turret riders fight (old `[Combat] HumanTurrets`). |
| `Ranged combat` | true | Occupants shoot. |
| `Ram damage` / `Ram damage in car` | true / false | AI cars hurt you on foot / also in your car. |
| `Raider music` | true | Cassettes in raider radios play. |
| `Spawn warning` | true | "You hear a sound of distant engines". |
| `Custom paintjobs` | true | Paint jobs from `Patrols\Textures`. |
| `Always explode cars` | false | explodeChance 100 for every template. |
| `Cleanup` | true | Remove raider cars you left behind (was hidden). |
| `Raiders overheat` | false | Raider engines overheat like yours. |
| `Fury Road` | false | Every group can spawn from the start. |
| `Simple convoy bandits AI` | true | NPC module's simple-bandit mode for crews. |
| `Tactical driving` | true | Varied attack runs, checked camp approaches. |
| `War Rig spawns` | true | War Rig in the game's trailer spawners (old War Rig `[Spawn] Enabled`). |
| `War Rig ground recovery` | false | Rescue a War Rig that fell below the terrain (old `[Recovery] Enabled`). |
| `[Patrols / Spawning]` | | `MinConvoyCooldown` 5, `MaxConvoyCooldown` 60 (min), `PatrolSpawnChancePercent` 80, `PatrolSizePercent` 100, `Max patrols` 3, `Max convoys` 1, `Car spawn limit` true, `Max cars in event` 5, `Max cars in double event` 6 |
| `[Patrols / World traffic]` | | `PatrolSpeedKmh` 55, `ConvoySpeedKmh` 38, `Camp traffic range` 2500 |
| `[Patrols / Merchants]` | | `Max merchants` 3, `Merchant spawn chance` 100, `Merchant check interval (minutes)` 5 |
| `[Patrols / Combat]` | | `ShootDistance` 40, `WitnessMeChance` 10 |
| `[Patrols / Balance]` | | `MinPartHealth` 80, `MaxPartHealth` 100, `ExplodedCarPartsPercent` 20 |
| `[Patrols / War Rig] WarRigPercent` | 50 | War Rig share of the Scrapwagon / War Rig trailer picks. |
| `[Keys] Patrol editor` | None | Opens the patrol editor (old `ApocaPatrol Config Key`; Denis's F3 migrated). |
| `[Keys] Template recorder` | None | Opens the template recorder while seated (old `TemplateDumpKey`; F5 migrated). |
| `[Keys] Bus passenger pose editor` | None | Toggles that editor (old default Insert is not carried over). |
| `[Keys] Merchant item editor` | None | Toggles the merchant item placement editor (old MerchantSpotter key, default NumpadMultiply not carried over). |

## F7
Everything that was hidden, a constant, behind `PoseConfiguration = true`, or a `[Debug]` switch is now in `BepInEx\config\WildWasteland\tools.cfg` under `Patrols / <name>` and on the F7 pages listed above: `Patrols / Debug`, `Patrols / Traffic tuning`, `Patrols / Combat tuning`, `Patrols / Turret pose`, `Patrols / Driving`, `Patrols / AI`, `Patrols / Loot`, `Patrols / Spawner`, `Patrols / Cleanup`, `Patrols / Audio`, `Patrols / Pose`, `Patrols / Pose.<Human>`. Defaults are unchanged.

## Services
- Uses `Services.Animation` (PlayerBody) to animate human turrets; without it the old bone crouch is used.
- Uses `Services.Npc` (NPC) for the simple convoy bandit mode and the baked camp maps (`Structures`); without it crews keep the vanilla AI and camps use collider bounds.
- Uses `Services.Guns.HandlesFittedWheelMelee` (Guns): when true, Patrols' own fitted-wheel melee stands down.
- Raises `Services.CrewBailedOut(car, pax, npc)` after every bail-out and `Services.VehicleExploded(car)` when a raider car explodes (the NPC module subscribes).

## Files
- `BepInEx\plugins\WildWasteland\Patrols\`: `BaseTemplates\`, `PlayerTemplates\`, `OldTemplatesFolder\`, `PatrolsAndLoot.json`, `MerchantLayouts.json`, `BusPassengerPose.json`, `Textures\`, `Sounds\witness-me.wav`, `WarRig\WarRig.glb` + `WarRig_colliders.glb`. Missing files are copied from `plugins\Apocapatrol\` / `plugins\WarRig\` on start; missing default templates are rewritten from the DLL.
- `BepInEx\config\WildWasteland\Patrols\Saves\<SaveGameN.es3>.bin` (sidecar; the old `config\Apocapatrol\Saves\` is still read) and `...\Patrols\roads\` (road cache; the old `config\Apocapatrol.roads\` is still read).
