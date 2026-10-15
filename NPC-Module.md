# NPC AI & navigation (module NPC)

| Field | Value |
|---|---|
| Module | NPC |
| Framework | - |
| Status | Testing |
| F6 toggle | `[NPC] Enabled` |
| F7 tools | NPC AI & navigation → AI overview, Detection, Navigation & baking, Brain & combat, Idle & movement, Animals, Hazards (nests, webs, storms), Debug |
| Source | NPC Overhaul (NPCAI) 1.9.15; WomenOfWasteland 1.0.0 / 21d05c6 |
| Since | 0.1.0 |

## What it does
NPCs that see, hear, remember and search; steer around obstacles with maps of camps, caves and buildings; take shooting positions, kneel, take cover and pace their bursts; walk home and patrol their camp. Creatures get their own behaviour: burrowing and underground-hunting scorpions, ambushing scorpions and spiders, pouncing spiders, dogs that bite properly (with retargeted animations when the dog bundle is installed), spider nests with webs, and sandstorms that dim sight and hearing.

It replaces the standalone **NPC Overhaul** mod (`com.denis.apocalypter.npcai`, folder `BepInEx\plugins\NPCAI\`). Remove that DLL: while it is installed this module stays off and says so in the log and on the F7 Modules page.

## Features
| Page | Framework | F6 toggle |
|---|---|---|
| [Women of Wasteland](Women-Of-Wasteland) | Women | - (WW Debug > NPC population) |
| [NPC Senses](NPC-Senses) | Detection | `[NPC] EnableNpcDetection` |
| [Player Shout](Player-Shout) | Detection | `[Keys] NPC shout` |
| [Structure Maps](Structure-Maps) | Navigation | `[NPC] EnableNpcPathfinding` |
| [Friends Pass Through](Friends-Pass-Through) | Navigation | `[NPC] FriendsPassThrough` |
| [NPC Brain](NPC-Brain) | Brain | `[NPC] EnableNpcPathfinding` |
| [NPC Aim And Reloads](NPC-Aim-And-Reloads) | Brain | `[NPC] NpcAim` |
| [Gunmen Animations](Gunmen-Animations) | Brain | `[NPC] EnableNpcPathfinding` (F7 `[NPC / Brain] ApocaplayerClips`) |
| [Idle Behaviour](Idle-Behaviour) | Brain | `[NPC] EnableIdleBehavior` |
| [Ambush Predators](Ambush-Predators) | Brain | `[NPC] Ambush` |
| [Simple Convoy Bandits](Simple-Convoy-Bandits) | Brain | - (Patrols API) |
| [Burrowing Scorpions](Burrowing-Scorpions) | Animals | `[NPC] Burrow` |
| [Pouncing Spiders](Pouncing-Spiders) | Animals | `[NPC] Pounce` |
| [NPC Dogs](NPC-Dogs) | Animals | `[NPC] DogBite`, `DogAnimations`, `DogsLieDown`, `DogJumpAttack` |
| [Dog Companion Compatibility](Dog-Companion-Compatibility) | Animals | `[NPC] DogCompanionCompat` |
| [Spider Nests And Webs](Spider-Nests-And-Webs) | Hazards | `[NPC] SpiderNests` |
| [NPC Sandstorms](NPC-Sandstorms) | Hazards | `[NPC] Storms` |
| [NPC Debug Overlay](NPC-Debug-Overlay) | Debug | - (F7 `[NPC / Debug] ShowNavigation`) |
| [NPC Tools](NPC-Tools) | Debug | (F7 pages) |

## Frameworks (source folders)
| Framework | Folder | What is in it | Pages |
|---|---|---|---|
| Detection | `src/Modules/NPC/Detection/` | Senses (sight, hearing, memory, ghosts, search), the player's shout, vanilla shot / hit observers, weapon ranges | [NPC Senses](NPC-Senses), [Player Shout](Player-Shout) |
| Navigation | `src/Modules/NPC/Navigation/` | Baked structure maps of camps / caves / buildings, friend pass-through | [Structure Maps](Structure-Maps), [Friends Pass Through](Friends-Pass-Through) |
| Brain | `src/Modules/NPC/Brain/` | The per-NPC brain (cover, positions, bursts), aim and reloads, gunmen animations, idle life, ambush predators, simple convoy bandits | [NPC Brain](NPC-Brain), [NPC Aim And Reloads](NPC-Aim-And-Reloads), [Gunmen Animations](Gunmen-Animations), [Idle Behaviour](Idle-Behaviour), [Ambush Predators](Ambush-Predators), [Simple Convoy Bandits](Simple-Convoy-Bandits) |
| Animals | `src/Modules/NPC/Animals/` | Burrowing scorpions, pouncing spiders, dogs (bite + bundle animations), Dog Companion compatibility | [Burrowing Scorpions](Burrowing-Scorpions), [Pouncing Spiders](Pouncing-Spiders), [NPC Dogs](NPC-Dogs), [Dog Companion Compatibility](Dog-Companion-Compatibility) |
| Hazards | `src/Modules/NPC/Hazards/` | Spider nests and webs, sandstorms / tornados | [Spider Nests And Webs](Spider-Nests-And-Webs), [NPC Sandstorms](NPC-Sandstorms) |
| Debug | `src/Modules/NPC/Debug/` | The navigation overlay and the F7 pages | [NPC Debug Overlay](NPC-Debug-Overlay), [NPC Tools](NPC-Tools) |

Jobs: `NPC.Senses`, `NPC.Nav`, `NPC.Brain`, `NPC.Idle`, `NPC.Burrow`, `NPC.Pounce`, `NPC.Webs`, `NPC.Nests`, `NPC.DogBite` (every frame), `NPC.Passthrough` (0.25 s), `NPC.Ambush` (0.5 s), `NPC.Aim.Sweep` (10 s), `NPC.WeaponRanges.Sweep` (30 s), `*.Late` (LateUpdate), `NPC.Overlay` (Gui, only with ShowNavigation). Shared hooks: see [[Harmony-Hooks]] (the NPC module subscribes to most of them).

## F6 section `[NPC]`
| Setting | Default | Meaning |
|---|---|---|
| `Enabled` | true | Whole module. Off at runtime hands every NPC back to the game (sensors, movement, animations restored; ghosts, webs and nest webs removed). |
| `EnableNpcDetection` | true | Senses (sight, hearing, ghosts, search). Off = the game's own sensors. Also needed by idle, pass-through, animals and nests. |
| `EnableNpcPathfinding` | true | The brain and the structure maps. Off = the game's own movement. |
| `NpcAim` | true | Burst pacing, hold fire, facing, magazines. |
| `EnableIdleBehavior` | true | Camp raiders go home and patrol. |
| `CoyotesIdle` | false | Idle behaviour also in Coyote towns. |
| `FriendsPassThrough` | true | Same-faction NPCs pass through each other in corridors while busy. |
| `Storms` | true | Sandstorms / dust storms dim NPC senses; tornados make NPCs forget. |
| `Burrow`, `Ambush`, `Pounce`, `SpiderNests`, `DogBite`, `DogAnimations`, `DogsLieDown` | true | Creature features (see their pages). |
| `DogJumpAttack` | false | Dogs' optional jumping bite. |
| `DogCompanionCompat` | true | Shared dog animations for FlyingKlick's Dog Companion. |
| `[NPC / Detection] SightCone` | 100 | Field of view of humans and zombies, degrees. |
| `[NPC / Detection] SightRange` | 100 | Sight in daylight (and at any light with your flashlight on), m. |
| `[NPC / Detection] DarkSightRange` | 5 | Sight in full darkness, m. |
| `[NPC / Pathfinding] ScaleWithActors` | false | Think less often in big fights (saves CPU). |
| `[Keys] NPC shout` / `NPC shout modifier` | Q / LeftAlt | Your shout. |
| `[Keys] NPC test web` | None | Test: a spider web where you look (Shift + key removes them). |

## F7
Group **NPC AI & navigation**: eight pages with live values (agents, brains, map bakes, ms per cell, dogs, nests ...) and every technical setting of NPC Overhaul (its former hidden settings, sections `[NPC / ...]` in `tools.cfg`). See [NPC Tools](NPC-Tools).

## Services
- Provides `Services.Npc` (`INpcApi`, ex `NPCAI.Api` v1): simple convoy bandits, `Shot`, `Hurt`, `SpreadFactor`, `Inform`, plus `Structures(list)` (the baked structure maps the Patrols module reads).
- Uses `Services.Animation` (Player body module) for the gunmen's animations, `Services.Guns` (Guns module) for weapon kinds, ranges and "projectiles on", and the Patrols events `CrewBailedOut` / `VehicleExploded` (bailed-out crews keep their knowledge; exploding cars are heard).
- Third-party bridges kept: FlyingKlick's Dog Companion, ApocaDustStorm.

## Files
- `BepInEx\plugins\WildWasteland\NPC\Models\npcai_dogs.bundle` (+ optional `npcai_wildhound.bundle`): dog animations. Without them dogs use the procedural bite. If missing, the old `plugins\NPCAI\Models\` copy is used.
- `BepInEx\config\WildWasteland\NPC\Saves\<SaveGameN.es3>.senses.txt`: what NPCs knew when you saved (ghosts, targets, searches).
- `BepInEx\config\WildWasteland\NPC\nest-layouts.txt`: where each nest's webs go (same layout every visit).
- `BepInEx\config\WildWasteland\NPC\NavDump\`: map pictures (debug only).

## Migration
On the first Wild Wasteland start the settings of `com.denis.apocalypter.npcai.cfg` (and of `config\NPCAI\hidden-settings.not-saved`, if you made one) are copied; the senses sidecars and nest layouts of `config\NPCAI\` are copied to `config\WildWasteland\NPC\` (the old folder is still read when a file is missing there). Old files are never changed. The web test key is no longer F9 (the game's hide-UI key).

From 0.1.11 RC8, [[Women-Of-Wasteland]] supplies female Flexa/Sprokka variants and crew appearance through Services.NpcAppearance. The default population is 33%; controls are in WW Settings > Debug > NPC AI & navigation > NPC population. Models, textures and voices install only where missing under NPC/Models and NPC/Sounds/Gungirl.
