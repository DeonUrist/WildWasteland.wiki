# Wild Wasteland

One BepInEx 5 plugin for **Apocalypter** that combines five former mods as modules with one load order, one set of Harmony patches, one save / scene lifecycle and one shared frame budget. Every feature keeps its own on/off switch (F6), every technical setting and editor is on the F7 tool window. This wiki is generated from one page per feature; the page index below and [Feature-Status](Feature-Status) mirror the project board.

**Start here**: [Installation](Installation) · [F6 Settings](F6-Settings) · [Internal SETTINGS menu (formerly F7)](F7-Tool-Window) · [Migration From Standalone Mods](Migration-From-Standalone-Mods) · [Troubleshooting](Troubleshooting) · [Performance](Performance) · [Saves And Compatibility](Saves-And-Compatibility)

**Architecture** (for Denis and AI sessions): [Architecture Overview](Overview) · [Core Services](Core-Services) · [Scheduler And Frame Budget](Scheduler-And-Frame-Budget) · [Harmony Hooks](Harmony-Hooks) · [Config And Tools](Config-And-Tools) · [Adding A Module](Adding-A-Module) · [Release Process](Release-Process)

## Modules

| Module | Replaces | Features | Testing | Verified | Done | F7 pages |
|---|---|---|---|---|---|---|
| [Player body & animation (`PlayerBody`)](PlayerBody-Module) | Apocaplayer 2.3.9 (incl. the absorbed Apocaclimber) | 19 | 16 | 1 | 2 | Player body & animation → Animation framework, Body & model, Camera, Climbing, Weapon pose editor, Car seat poses, First person, Animation tuning, Vehicles & ModAPI |
| [NPC AI & navigation (`NPC`)](NPC-Module) | NPC Overhaul (NPCAI) 1.9.15; WomenOfWasteland 1.0.0 / 21d05c6 | 19 | 19 | 0 | 0 | NPC AI & navigation → AI overview, Detection, Navigation & baking, Brain & combat, Idle & movement, Animals, Hazards (nests, webs, storms), Debug |
| [Guns, ammo & tracers (`Guns`)](Guns-Module) | Gunplay 1.3.0 (incl. the absorbed Apocaunloader 1.3.0 ammo mechanics) | 15 | 15 | 0 | 0 | Weapons & HUD → Tracers & projectiles, NPC aim, Ammo & magazines, Armor & overflow, Bosses & orbs |
| [Combat HUD (`HUD`)](HUD-Module) | Gunplay HUD 1.2.2 | 6 | 6 | 0 | 0 | Weapons & HUD → HUD |
| [Patrols, traffic & War Rig (`Patrols`)](Patrols-Module) | Apocapatrol 2.14.4, War Rig 1.1.3, debug MerchantSpotter 1.0.2 | 29 | 29 | 0 | 0 | Patrols & vehicles → Patrol editor, Template recorder, World traffic, AI overlay & debug spawns, Driving AI tuning, Combat tuning, Spawning & cleanup, War Rig; Seat & turret poses → Turret spot editor, Bus passenger pose editor, Driver & passenger poses, Raider arm & weapon poses, Turret rider pose; Merchants → Merchant item placement, Merchants |
| [CleanHUD (`CleanHUD`)](CleanHUD-Module) | CleanHUD 1.5.1 / 119a2f8 | 6 | 6 | 0 | 0 | Game → HUD; Modules → Performance; Debug → Clean HUD & menus |
| [EngineSimCompat (`EngineSimCompat`)](EngineSimCompat-Module) | Optional Engine Sim 1.7.0 bridge (12d196d) | 1 | 1 | 0 | 0 | Modules → Engine Sim compatibility; Performance |
| [Performance (`Performance`)](Performance-Module) | Wild Wasteland 0.1.26, issue 133 | 0 | 0 | 0 | 0 | F3 Performance: presets and measurements; Developer: individual modes, stats and tuning |
| [Quests (`Quests`)](Quests-Module) | Apocalypter Quests 1.8.2 supplied source | 1 | 1 | 0 | 0 | Quests & hiring; Modules; Performance |
| [QuestsCompat (`QuestsCompat`)](QuestsCompat-Module) | Apocatalker 2.0.0; optional external DLL | 1 | 1 | 0 | 0 | Quests & hiring; Modules; Performance |
| [Survival (`Survival`)](Survival-Module) | Stew Pot 0.1.1, fd48061 | 1 | 1 | 0 | 0 | Debug → Switches → Survival; Developer |
| [Future (candidates)](Backlog-Candidates) | - | 8 | - | - | - | - |

Status values: `Backlog`, `Working on`, `Testing`, `Verified`, `Done` (the GitHub project columns).

## Features

### [Player body & animation](PlayerBody-Module)

- **Body**: [Character Body](Character-Body) (Testing), [Equipment On Body](Equipment-On-Body) (Testing), [Female Pain Sounds](Female-Pain-Sounds) (Testing), [Pick Assist](Pick-Assist) (Testing), [Blast Lance From Car](Blast-Lance-From-Car) (Testing)
- **Camera**: [Third Person Camera](Third-Person-Camera) (Testing), [Camera Culling](Camera-Culling) (Testing), [Smooth Weapon Sway](Smooth-Weapon-Sway) (Testing), [First Person Jump Legs](First-Person-Jump-Legs) (Done)
- **Animation**: [Player Animations](Player-Animations) (Testing), [Smooth Aim Down Sights](Smooth-Aim-Down-Sights) (Testing), [Animation Framework](Animation-Framework) (Testing), [Weapon Pose Editor](Weapon-Pose-Editor) (Testing)
- **Climbing**: [Climbing](Climbing) (Testing)
- **Vehicles**: [Driver Seat Body](Driver-Seat-Body) (Testing), [Steering Wheel Hands](Steering-Wheel-Hands) (Testing), [Vehicle HUD And Hotkeys](Vehicle-HUD-And-Hotkeys) (Done), [Ignition Key](Ignition-Key) (Verified), [Rustliner Doorways](Rustliner-Doorways) (Testing)

### [NPC AI & navigation](NPC-Module)

- **Women**: [Women of Wasteland](Women-Of-Wasteland) (Testing)
- **Detection**: [NPC Senses](NPC-Senses) (Testing), [Player Shout](Player-Shout) (Testing)
- **Navigation**: [Structure Maps](Structure-Maps) (Testing), [Friends Pass Through](Friends-Pass-Through) (Testing)
- **Brain**: [NPC Brain](NPC-Brain) (Testing), [NPC Aim And Reloads](NPC-Aim-And-Reloads) (Testing), [Gunmen Animations](Gunmen-Animations) (Testing), [Idle Behaviour](Idle-Behaviour) (Testing), [Ambush Predators](Ambush-Predators) (Testing), [Simple Convoy Bandits](Simple-Convoy-Bandits) (Testing)
- **Animals**: [Burrowing Scorpions](Burrowing-Scorpions) (Testing), [Pouncing Spiders](Pouncing-Spiders) (Testing), [NPC Dogs](NPC-Dogs) (Testing), [Dog Companion Compatibility](Dog-Companion-Compatibility) (Testing)
- **Hazards**: [Spider Nests And Webs](Spider-Nests-And-Webs) (Testing), [NPC Sandstorms](NPC-Sandstorms) (Testing)
- **Debug**: [NPC Debug Overlay](NPC-Debug-Overlay) (Testing), [NPC Tools](NPC-Tools) (Testing)

### [Guns, ammo & tracers](Guns-Module)

- **Tracers**: [Projectiles And Tracers](Projectiles-And-Tracers) (Testing), [Shotgun Spread](Shotgun-Spread) (Testing), [Vehicle Part Damage](Vehicle-Part-Damage) (Testing), [Guns NPC Aim](Guns-NPC-Aim) (Testing), [Melee On Wheels](Melee-On-Wheels) (Testing), [Melee On Corpses](Melee-On-Corpses) (Testing), [Monster Projectiles](Monster-Projectiles) (Testing)
- **Camera**: [Ironsight Zoom](Ironsight-Zoom) (Testing), [Toggle Ironsights](Toggle-Ironsights) (Testing), [Smooth Weapon Switch](Smooth-Weapon-Switch) (Testing)
- **Bosses**: [Boss Health](Boss-Health) (Testing)
- **Ammo**: [Per Gun Magazines](Per-Gun-Magazines) (Testing), [Hold To Unload](Hold-To-Unload) (Testing), [Backpack Overflow](Backpack-Overflow) (Testing), [Armor Overflow](Armor-Overflow) (Testing)

### [Combat HUD](HUD-Module)

- **Crosshair**: [Crosshair Styles](Crosshair-Styles) (Testing), [Selection Dot](Selection-Dot) (Testing)
- **HitFeedback**: [Hit Marker](Hit-Marker) (Testing), [Damage Numbers](Damage-Numbers) (Testing), [Headshot Sound](Headshot-Sound) (Testing)
- **General**: [HUD Tools](HUD-Tools) (Testing)

### [Patrols, traffic & War Rig](Patrols-Module)

- **Spawning**: [Raider Patrols And Convoys](Raider-Patrols-And-Convoys) (Testing), [Spawn Warning](Spawn-Warning) (Testing), [Patrols Cleanup](Patrols-Cleanup) (Testing)
- **Vehicles**: [Vehicle Templates](Vehicle-Templates) (Testing), [Custom Paintjobs](Custom-Paintjobs) (Testing), [Car Explosions And Wrecks](Car-Explosions-And-Wrecks) (Testing), [Raider Music](Raider-Music) (Testing), [Integrated Motorcycles](Integrated-Motorcycles) (Testing)
- **Crews**: [Raider Crews](Raider-Crews) (Testing), [Driving AI](Driving-AI) (Testing), [Ranged Combat](Ranged-Combat) (Testing), [Human Turrets](Human-Turrets) (Testing), [Ram Damage](Ram-Damage) (Testing), [Patrols Melee Wheels](Patrols-Melee-Wheels) (Testing), [Seat And Arm Poses](Seat-And-Arm-Poses) (Testing)
- **Traffic**: [World Traffic](World-Traffic) (Testing), [Faction Battles](Faction-Battles) (Testing), [Traffic Debug Map](Traffic-Debug-Map) (Testing)
- **Merchants**: [Coyote Merchants](Coyote-Merchants) (Testing)
- **Editor**: [Merchant Item Placement](Merchant-Item-Placement) (Testing), [Patrol Editor](Patrol-Editor) (Testing), [Template Recorder](Template-Recorder) (Testing), [Turret Spot Editor](Turret-Spot-Editor) (Testing), [Bus Passenger Pose Editor](Bus-Passenger-Pose-Editor) (Testing), [AI Overlay And Debug Spawns](AI-Overlay-And-Debug-Spawns) (Testing)
- **Persistence**: [Patrols Save Data](Patrols-Save-Data) (Testing)
- **WarRig**: [War Rig](War-Rig) (Testing), [War Rig Storm Shelter](War-Rig-Storm-Shelter) (Testing), [War Rig Ground Recovery](War-Rig-Ground-Recovery) (Testing)

### [CleanHUD](CleanHUD-Module)

- **HUD**: [CleanHUD Panels](CleanHUD-Panels) (Testing)
- **Menu**: [CleanHUD Menus](CleanHUD-Menus) (Testing)
- **Compass**: [CleanHUD Compass](CleanHUD-Compass) (Testing)
- **Map**: [CleanHUD Map](CleanHUD-Map) (Testing), [Binocular Exploration](Binocular-Exploration) (Testing)
- **MessageLog**: [CleanHUD Message Log](CleanHUD-Message-Log) (Testing)

### [EngineSimCompat](EngineSimCompat-Module)

- **Compatibility**: [Optional Engine Sim bridge](Engine-Sim-Compatibility) (Testing)

### Future (candidates)

- **Inventory**: Apocapocket (Backlog)
- **Guns / Ammo**: Apocaunloader (leftover) (Backlog)
- **Player / Items**: Health Stacks (Backlog)
- **NPC / Hazards**: Apocatremors (Backlog)
- **Player / Camera**: Cave Darkness (Backlog)
- **Vehicles / Tools**: Ultimate Tools (Backlog)
- **PlayerBody / Climbing**: Apocaclimber (absorbed) (Backlog)
- **Core / Fixes**: iTween Guard (Backlog)

### [Quests](Quests-Module)

- **Gameplay**: [Native quests and followers](Native-Quests-And-Followers) (Testing)

### [QuestsCompat](QuestsCompat-Module)

- **Compatibility**: [Optional Talk content](Quests-Compatibility) (Testing)

### [Survival](Survival-Module)

- **StewPot**: [Stew Pot](Stew-Pot) (Testing)
