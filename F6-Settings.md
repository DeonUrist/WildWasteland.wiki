# F6 Settings

Everything on the **Wild Wasteland** page of the Apocasetter Mods menu (F6). File: `BepInEx\config\com.denis.apocalypter.wildwasteland.cfg`. Sections appear in this order; every module section starts with its `Enabled` master switch, then one on/off toggle per feature, then the gameplay values. All hotkeys of all modules are in `[Keys]` (InputSystem key names; CLICK TO REBIND in Apocasetter; conflicts are shown there and logged at start). Technical / tuning values are **not** here: they are in `tools.cfg` and on the F7 window ([[F7-Tool-Window]]).

Every toggle can be flipped while playing. A module's `Enabled` switch stops the whole module at once (its patches are removed, the game's own behaviour returns) and starts it again when switched back on.

## [General], [Keys] (Core), [Debug]

| Setting | Default | Meaning |
|---|---|---|
| `[General] Apocasetter` | true | Lists Wild Wasteland in the Apocasetter Mods menu (hidden there). |
| `[Keys] Tool window` | F7 | Opens / closes the Wild Wasteland tool window. |
| `[Debug] VerboseLog` | false | Detailed info logging of every module (the old mods' `[Debug] VerboseLog`). Off for normal play. |

## [PlayerBody] - Player body & animation ([[PlayerBody-Module]])

| Setting | Default | Meaning |
|---|---|---|
| `Enabled` | true | Whole module. Off = the game's own arms, driver, TAB picture and camera return at once. |
| `Character` | Female | Your character's body: Female, Male (the game's man) or Max. Also the first-person arm skin, the driver's seat and the TAB picture. |
| `ThirdPerson` | true | The game's Change Camera key switches to a camera behind your character, on foot and in cars (replaces the game's own car camera). |
| `ToggleObserving` | false | Third person, Observe key: off = hold to orbit the camera, it snaps back when released; on = press starts observing, press ends it. |
| `DynamicCrosshair` | true | Third person with a weapon drawn: the crosshair sits where shots and melee hits really land (the eye ray from the head). |
| `BodyFirstPerson` | false | First person: see the body (legs and torso looking down, the shadow, the body in the driver's seat). Off = only the first-person arms. |
| `FirstPersonArms` | false | First person with nothing in hand: the body's own arms (idle / walk swing, hands on the wheel). |
| `FirstPersonArmSkin` | true | The game's first-person arms and kick leg wear your character's skin (Female / Max). |
| `ReplaceDriver` | true | Your character replaces the game's man in the driver's seat and on the TAB screen. |
| `EquipmentOnBody` | true | Backpack, long guns on the back, sidearms, blades, binoculars, flashlight (with glow) shown on the body. |
| `FemalePainSounds` | true | Female character: female voice for the player's hurt sounds. |
| `SmoothWeaponSway` | true | First person: frame-rate independent weapon / item sway. |
| `FirstPersonJumpLegs` | true | First person with the body shown: knees stay below the hips while jumping. Strength in F7. |
| `SmoothAimDownSights` | true | The gun eases between hip and sights instead of jumping. Time in F7. |
| `PickAssist` | true | Third person on foot: an item, part or switch close to the crosshair on screen is picked even if the eye ray misses it. |
| `[PlayerBody / Climbing] Climbing` | true | Climb onto reachable solid ledges on foot (ex Apocaclimber). |
| `[PlayerBody / Climbing] JumpTriggersClimbing` | true | The game's Jump key climbs when pushing forward into a reachable ledge. |
| `[PlayerBody / Climbing] AutomaticStepUp` | true | Step onto low obstacles up to 35 cm automatically while moving on foot. |
| `[PlayerBody / Camera culling] CameraCulling` | false | Third person: keep the camera distance and make geometry between camera and body semi-transparent (prototype). |
| `[PlayerBody / Camera culling] CameraCullingInVehicles` | false | Also while driving (needs CameraCulling). |
| `[PlayerBody / Vehicles] VehicleStatusHint` | true | Ignition off / handbrake / playing cassette with volume, top right while driving. |
| `[PlayerBody / Vehicles] VehicleHotkeyHint` | true | The vehicle hotkeys on the left while driving (hiding them keeps the keys working). |
| `[PlayerBody / Vehicles] IgnitionKey` | true | Adds an "Ignition" row to the game's Controls screen (default E): each press performs one ignition/start panel click (ignition on, crank, then stop on standard cars), even when looking away from the panel. Off also removes the row and the hint. |
| `[PlayerBody / Vehicles] RustlinerDoorways` | true | Walk through the Rustliner bus doorways without catching on the frames. |
| `[PlayerBody / Vehicles] LanceIgnoresOwnCar` | true | A blast lance thrown from the driver's seat flies out of your own car instead of blowing up on it. |
| `[Keys] Observe (third person)` | LeftAlt | Orbit the third-person camera (held, or toggled with ToggleObserving). |
| `[Keys] Climb (alternative key)` | None | Optional separate climb key. |
| `[Keys] Cassette start/stop` | Z | Driving: start / stop the cassette player. |
| `[Keys] Cassette volume down` / `Cassette volume up` | Minus / Equals | Driving: cassette volume -0.1 / +0.1 (keypad minus / plus work too). |

The game's own Change Camera, Jump, Headlight, Handbrake and Ignition rows stay in the game's Controls screen.

## [NPC] - NPC AI & navigation ([[NPC-Module]])

| Setting | Default | Meaning |
|---|---|---|
| `Enabled` | true | Whole module. Off = every NPC back to the game's own sensors, movement and animations; ghosts, webs and nest webs removed. |
| `EnableNpcDetection` | true | NPCs see (field of view, light, flashlight), hear gunshots, shouts, engines and explosions, remember where you were and search. Needed by idle, pass-through, animals and nests. |
| `EnableNpcPathfinding` | true | NPCs steer around obstacles, use the maps of camps, caves and buildings, take shooting positions, kneel and aim. |
| `NpcAim` | true | NPC gunmen pace their bursts: hold fire beyond their gun's reach, aim longer at a distance, lead moving targets. |
| `EnableIdleBehavior` | true | Camp raiders who lose you go back to their spawn spot and walk a short round in their camp. |
| `CoyotesIdle` | false | The idle behaviour also for the peaceful Coyote towns. |
| `FriendsPassThrough` | true | NPCs of the same faction walk through each other while busy (no bumping, no blocked passages). |
| `Storms` | true | Sandstorms (and ApocaDustStorm's dust storms) dim NPC sight and hearing; tornado funnels make NPCs forget. |
| `Burrow` | true | Scorpions burrow into sand when idle; big ones hunt underground and come up behind their enemy. |
| `Ambush` | true | Scorpions and spiders attack only within 3-5 m, when shot, or when a nest web is touched. |
| `Pounce` | true | Small spiders zigzag in, leap at you from 5-6 m, bite and run off. |
| `SpiderNests` | true | Caves, wrecks and camps with spiders become nests: webs across openings and on the ground, big spiders in the webs. |
| `DogBite` | true | Quadrupeds commit to dodgeable running bites and faster bites at close range. |
| `DogAnimations` | true | Retargeted animations on hounds, Grimhound and nightwalkers (needs `NPC\Models\npcai_dogs.bundle`). |
| `DogsLieDown` | true | Non-boss quadrupeds alternate standing and lying idle (10-25 s each). |
| `DogJumpAttack` | false | Optional short, collision-checked jumping bite. |
| `DogCompanionCompat` | true | With FlyingKlick's Dog Companion: the companion dog uses the same dog animations (locomotion, bites, sitting in vehicles, sneaking). |
| `[NPC / Detection] SightCone` | 100 | Width of an NPC's field of view, degrees (10-360). |
| `[NPC / Detection] SightRange` | 100 | How far an NPC sees in daylight, m (and at any light with your flashlight on). |
| `[NPC / Detection] DarkSightRange` | 5 | How far an NPC sees in full darkness, m. |
| `[NPC / Pathfinding] ScaleWithActors` | false | With many NPCs around each one thinks less often (saves CPU in big fights). |
| `[Keys] NPC shout` | Q | Your shout (with the modifier held): every hostile NPC within 25 m comes to check. Alt+Q is shared on purpose with the Patrols merchant stop. |
| `[Keys] NPC shout modifier` | LeftAlt | Hold this and press the shout key (either Alt works). None = the key alone. |
| `[Keys] NPC test web` | None | TEST: a spider web where you look (Shift + key removes them). Also on F7 > Hazards. Was F9 in NPCAI (the game's hide-UI key). |

## [Guns] - Guns, ammo & tracers ([[Guns-Module]])

| Setting | Default | Meaning |
|---|---|---|
| `Enabled` | true | Whole module. Off = bullets in flight vanish, everything returns to the game's own behaviour. |
| `Projectiles` | true | Real bullets for NPC and player guns: flight time, falloff with distance, headshots, vehicle part damage (ex `EnableGunplay`). Off = the game's instant hits. |
| `PerGunMagazines` | true | Every physical gun keeps its own magazine and chamber state (saved with the game). Off = the game's shared ammo per gun type. |
| `Unloading` | true | Hold Reload to unload the current gun; short presses reload on release (ex `EnableUnloading`). |
| `BackpackOverflow` | true | Drop excess ammo when switching to a smaller backpack or removing it (failed drops retain the ammo and retry). |
| `ArmorOverflow` | true | Drop one armor plate per full 50 points of excess armor when switching to lower-capacity body armor. |
| `BossHealth` | true | Adjust the human bosses' health (Duke Ironjaw, Buzzgut) to `AdjustHumanBossHP`. |
| `MonsterProjectilesHitWalls` | true | Projectiles of gunless monsters (Arachnid, Teacher ...) are stopped by walls, terrain and vehicles. Needs Projectiles. |
| `MeleeOnWheels` | true | Your melee weapons hit wheels hard, fitted ones too; a wheel brought to 0 pops off. Off = the Patrols module's simpler fitted-wheel melee takes over. |
| `NpcAim` | true | NPC gunmen aim at the centre of your body and lead moving targets (tuning on F7). Needs Projectiles. |
| `IronsightWheelZoom` | true | Mouse-wheel zoom up to 4x beyond the weapon's normal first-person sight view. |
| `ToggleIronsights` | false | Press Aim Down Sights once to aim and again to stop. |
| `SmoothWeaponSwitch` | true | Lower the current weapon and raise the next when switching or holstering. |
| `[Guns / Projectiles] BulletSpeed` | 250 | Bullet speed, m/s. |
| `[Guns / Projectiles] BoltSpeed` | 60 | Crossbow bolt speed, m/s. |
| `[Guns / Projectiles] HeadshotMultiplier` | 1.5 | Damage of a bullet in the head - yours on NPCs, theirs on you and on each other (replaces the game's x2). |
| `[Guns / Projectiles] Tracers` | true | Draw the glowing trail of every bullet (bolts are always drawn). |
| `[Guns / Projectiles] PlayerGunTracers` | true | Tracers for your own shots too. |
| `[Guns / Projectiles] VehicleDamage` | true | Bullets damage the vehicle parts they hit (20 bullet damage = 1 % condition; wheels much more). |
| `[Guns / Projectiles] WheelPopOff` | true | A wheel shot or slashed to 0 condition jumps off its car. |
| `[Guns / Ranges] PistolRange` / `SmgRange` / `RifleRange` / `SniperRange` / `ShotgunRange` / `CrossbowRange` | 60 / 70 / 120 / 250 / 35 / 90 | Falloff range per weapon kind, m: half damage at half the range, the bullet is gone at 100 %. |
| `[Guns / Ammo] HoldSeconds` | 0.35 | Seconds to hold Reload before unloading; a shorter press reloads. |
| `[Guns / Bosses] AdjustHumanBossHP` | 40 | Health of the human bosses in % of the game's own (Duke Ironjaw 1500, Buzzgut 600). |
| `[Keys] Guns: unload fallback key` | R | Polled for hold-to-unload only if the game's Reload input axis cannot be read. |

## [HUD] - Combat HUD ([[HUD-Module]])

| Setting | Default | Meaning |
|---|---|---|
| `Enabled` | true | Whole module (crosshair features included). Off restores the vanilla crosshair. |
| `Crosshair` | 1 | Weapon crosshair: 0 none, 1 vanilla, 2 two horizontal lines, 3 dot. |
| `SelectionDot` | true | The game's selection dot without a weapon. |
| `HitFeedback` | true | Master switch for hit marker, damage numbers and headshot sound (ex `EnableHudEffects`). |
| `HitMarker` | true | A diagonal cross flashes at the screen centre when your bullet hits a creature (red for a headshot). |
| `FloatingDamage` | 2 | 0 off, 1 list top right, 2 floating numbers at the hit. |
| `HeadshotSound` | true | A sound for your headshots. |
| `HeadshotVolume` | 100 | Headshot sound volume, %. |

## [Patrols] - Patrols, traffic & War Rig ([[Patrols-Module]])

| Setting | Default | Meaning |
|---|---|---|
| `Enabled` | true | Whole module. Off = no spawns, no traffic, editors closed, crews and rigs inert; cars already in the world stay. |
| `Automatic spawns` | true | Raider patrols and convoys spawn on their own while you play (old `[General] Enabled`). The editor's test spawns still work when off. |
| `World traffic` | false | Persistent patrols and convoys travelling between known camps; replaces the spawn timer. Experimental, opt in. |
| `Faction battles` | true | World traffic: Scrapyard and Coyote groups that meet fight each other (off-screen when far away). |
| `Merchants` | true | World traffic: Coyote trader buses (General / Mechanic / Organic) travel and park; stop one with Alt+Q or the horn. |
| `Human turrets` | true | A template's human turrets fight: Warboys throw blast lances (and may leap: "Witness me!"), gunners shoot all around. |
| `Ranged combat` | true | Ranged humans in a car use their vanilla targeting and ranged attack (passenger in the fire arc, driver in bursts). |
| `Ram damage` | true | An AI car that hits you on foot hurts you. |
| `Ram damage in car` | false | Ram damage also while you sit in your own car. |
| `Raider music` | true | A raider car with a cassette in its radio plays it at full volume from spawn until you switch the radio off. |
| `Spawn warning` | true | Red "You hear a sound of distant engines" top left when raiders spawn. |
| `Custom paintjobs` | true | Raider cars wear the paint jobs from `Patrols\Textures` (applies to cars spawned from then on). |
| `Always explode cars` | false | Template explodeChance forced to 100 % (dead driver, every living occupant gone; captured cars protected). |
| `Cleanup` | true | Remove raider cars you left behind (a car you ever sat in is never removed). Was hidden. |
| `Raiders overheat` | false | Raider engines overheat like yours. |
| `Fury Road` | false | Every patrol / convoy group can spawn from the start (minimum distance and boss kills ignored). |
| `Simple convoy bandits AI` | true | NPC module: no crew AI while seated; dismounted bandits fight persistently with map navigation, without ghosts, forgetting or idle behaviour. |
| `Tactical driving` | true | World traffic: varied attack runs and vehicle-checked camp approaches. |
| `War Rig spawns` | true | The War Rig tanker trailer in the game's trailer spawners (and Apocaspawner's catalog). |
| `War Rig ground recovery` | false | Rescue a War Rig (with its truck and passengers) after a confirmed fall below the terrain. |
| `[Patrols / Spawning] MinConvoyCooldown` / `MaxConvoyCooldown` | 5 / 60 | Shortest / longest time between two raider spawns, minutes (Max 0 = automatic spawning off). |
| `[Patrols / Spawning] PatrolSpawnChancePercent` | 80 | 80 = 80 % patrols and 20 % convoys when both have eligible types. |
| `[Patrols / Spawning] PatrolSizePercent` | 100 | Size of every spawned group for weaker PCs (below 100 the group loses cars at random; never below one car). |
| `[Patrols / Spawning] Max patrols` / `Max convoys` | 3 / 1 | Maximum tracked patrol / convoy groups (replaces density). |
| `[Patrols / Spawning] Car spawn limit` | true | Limit physical encounter cars; pending builds count toward the same budget. |
| `[Patrols / Spawning] Max cars in event` / `Max cars in double event` | 5 / 6 | Cars in one group / combined budget when encounters overlap near you. |
| `[Patrols / World traffic] PatrolSpeedKmh` / `ConvoySpeedKmh` | 55 / 38 | Simulated / cruising speeds. |
| `[Patrols / World traffic] Camp traffic range` | 2500 | Loaded, uncleared raider camps within this range support base patrols and convoys, m. |
| `[Patrols / Merchants] Max merchants` | 3 | Maximum merchants, at most one per shop type (0 = none). |
| `[Patrols / Merchants] Merchant spawn chance` | 100 | Average % of Max merchants represented by routes. |
| `[Patrols / Merchants] Merchant check interval (minutes)` | 5 | How often the merchant route population is checked and adjusted. |
| `[Patrols / Combat] ShootDistance` | 40 | Occupants only shoot at a target closer than this, m. |
| `[Patrols / Combat] WitnessMeChance` | 10 | % chance an unhurt lance rider leaps at your car (a wounded one always does). |
| `[Patrols / Balance] MinPartHealth` / `MaxPartHealth` | 80 / 100 | Condition range (%) of a spawned raider car's parts. |
| `[Patrols / Balance] ExplodedCarPartsPercent` | 20 | % chance for each part of an exploded raider car to keep its condition instead of dropping at 0 %. |
| `[Patrols / War Rig] WarRigPercent` | 50 | War Rig share (%) of the trailer spawners' Scrapwagon / War Rig picks. |
| `[Keys] Patrol editor` | None | Opens the patrol / convoy / merchant / loot editor (also F7). Denis's old F3 is migrated. |
| `[Keys] Template recorder` | None | Saves the vehicle you sit in as a template (also F7). Old F5 migrated. |
| `[Keys] Bus passenger pose editor` | None | Toggles that editor (old default Insert not carried over). |
| `[Keys] Merchant item editor` | None | Toggles the merchant item placement editor (old default Numpad* not carried over). |

Motorcycles have no toggle: the bike templates and the save-file prefab resolution need them whenever the module runs.
