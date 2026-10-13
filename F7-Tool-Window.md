# F7 Tool Window

The Wild Wasteland tool window: every debug page, editor and technical setting of all modules in one place. Key: `[Keys] Tool window` (default **F7**, rebindable in F6). Esc or the CLOSE button closes it.

- The window **pauses the game** (timeScale 0), frees the cursor and blocks game input (through Apocasetter's input blocker when Apocasetter is installed). Only one modal editor can be open at a time: while the patrol ledger or the template recorder is open, F7 does nothing (the log says `F7: another editor is open or the game is paused`).
- Left column: **groups**, each with its pages. Pages of a module that is not running are marked "(off)" and shown read-only, with a note; settings pages (ConfigPage) can still be edited.
- Every setting on an F7 page is a `tools.cfg` entry (`BepInEx\config\WildWasteland\tools.cfg`), written live: sliders, number fields, toggles, key rebinds. They are invisible to Apocasetter. Defaults are those of the old mods' hidden settings.
- Live values on the pages are from the paused game: close the window, play, reopen.

## Groups and pages

| Group | Page | Module | What is on it |
|---|---|---|---|
| Wild Wasteland | Modules | Core | State of every module (RUNNING / off / OFF - standalone mod installed / FAILED to start / DISABLED after errors), patch and error counts, the `Enabled` toggle of each (same as F6), "Write startup summary to the log". |
| Player body & animation | Animation framework | PlayerBody | Service registered, API version, bundle state and clip count, clips offered, attached characters (NPC gunmen / turret riders) with their clips; `AnimationBundle`, `VerboseModApi`. [[Animation-Framework]] |
| | Body & model | PlayerBody | Player found, body state, character / model, driver seat, "Rebuild the body now", the body F6 toggles, model files. [[Character-Body]] |
| | Camera | PlayerBody | Third person / orbit / aim zoom / crosshair / culling state, camera F6 toggles + Observe key, camera and culling tuning (`PlayerBody / Camera`, `/ Camera culling`). [[Third-Person-Camera]] |
| | Climbing | PlayerBody | Clips loaded, climbing now, can climb, last climb / rejection, step-up rejection code, climbing toggles + key, tuning (`PlayerBody / Climbing`). [[Climbing]] |
| | Weapon pose editor | PlayerBody | On/off (`[PlayerBody / Editors] WeaponAdjustment`), key list, current weapon / clip / pose / mode / clipboard, buttons Move-rotate, Previous / Next clip, Back to playing, Copy, Paste, Delete clip's pose, SAVE now, RESET. [[Weapon-Pose-Editor]] |
| | Car seat poses | PlayerBody | `PlayerBody / Car seat` (first-person driving offsets, camera forward, seat drop). [[Driver-Seat-Body]] |
| | First person | PlayerBody | `PlayerBody / First person` (body offsets, chest lean, jump knee correction). |
| | Animation tuning | PlayerBody | `PlayerBody / Animation` + `/ Animation (fallback clips)`. [[Player-Animations]] |
| | Vehicles & ModAPI | PlayerBody | `PlayerBody / ModAPI` (VerboseModApi); vehicle hints use the game's Controls bindings. |
| NPC AI & navigation | AI overview | NPC | Agents / alert / ghosts, brains (registered, engaged, think interval), structures found / baked, current bake (phase, %, ms), ms per cell, idle controllers, animation framework and Guns integration state, overlay toggles, per-job times of the module. [[NPC-Tools]] |
| | Detection | NPC | Counts, light level and current sight, storms, shout keys; `NPC / Detection`, `NPC / Senses`. [[NPC-Senses]] |
| | Navigation & baking | NPC | Structures, bake, ms/cell, pass-through pairs; `NPC / Nav`. [[Structure-Maps]] |
| | Brain & combat | NPC | Brains, think interval; `NPC / Brain`, `NPC / NpcAim`. [[NPC-Brain]] |
| | Idle & movement | NPC | Idle controllers / walking; `NPC / Idle`, `NPC / Movement`. [[Idle-Behaviour]] |
| | Animals | NPC | Burrowers (hidden now), pouncers (airborne), dogs, bundle clips, Dog Companion state; `NPC / Behaviour`, `/ Burrow`, `/ Hunt`, `/ Ambush`, `/ Pounce`, `/ Dogs`. [[NPC-Dogs]] |
| | Hazards (nests, webs, storms) | NPC | Nests (built, pending spiders), webs, storms, test-web key; buttons "Place a test web where you look" / "Remove test webs"; `NPC / Nests`, `NPC / Webs`. [[Spider-Nests-And-Webs]] |
| | Debug | NPC | Overlay toggle, status strings of Senses / Brain / Nav, "Write the NPC status to the log"; `NPC / Debug` (VerboseLog, NavDump, ShowNavigation). [[NPC-Debug-Overlay]] |
| Weapons & HUD | Tracers & projectiles | Guns | Bullets in flight / MaxTracers, orbs tracked, player guns / NPC shooters known, HUD reporting state; `Guns / Tracers`, `/ Ballistics`, `/ Melee`. [[Projectiles-And-Tracers]] |
| | NPC aim | Guns | Aim / lead state, spread source (NPC module or built-in); `Guns / NPC aim`. [[Guns-NPC-Aim]] |
| | Ammo & magazines | Guns | Ledger state (active / loading / saving / FAULTED), tracked magazines, gun in hand, unloader phase; F6 PerGunMagazines / Unloading / HoldSeconds / fallback key; `Guns / Ammo`. [[Per-Gun-Magazines]] |
| | Armor & overflow | Guns | Watched ammo / armor clamps; F6 BackpackOverflow / ArmorOverflow. [[Backpack-Overflow]] |
| | Bosses & orbs | Guns | Tracked bosses with health / cap, orbs in flight; F6 BossHealth / AdjustHumanBossHP / MonsterProjectilesHitWalls. [[Boss-Health]] |
| | HUD | HUD | Crosshair UI found, textures loaded, headshot clip state, current hit source (Guns / vanilla / none); **TEST HIT** / **TEST HEADSHOT**; `HUD / Hit feedback`, `/ Crosshair`, `/ Headshot sound`. [[HUD-Tools]] |
| Patrols & vehicles | Patrol editor | Patrols | OPEN (closes F7, opens the ledger), hotkey row, spawn-controls note + AllowDebugSpawns, template summary, reload. [[Patrol-Editor]] |
| | Template recorder | Patrols | Open (only while seated), hotkey row, target folder. [[Template-Recorder]] |
| | World traffic | Patrols | Status line, road cache, DebugMap / Real patrol names / hide route type, `Patrols / Traffic tuning`, the F6 values. [[World-Traffic]] |
| | AI overlay & debug spawns | Patrols | Overlay, live counts, spawn clock, AllowDebugSpawns, FSM warnings, exit speed (`Patrols / Debug`). [[AI-Overlay-And-Debug-Spawns]] |
| | Driving AI tuning | Patrols | `Patrols / AI`, `Patrols / Driving`. [[Driving-AI]] |
| | Combat tuning | Patrols | `Patrols / Combat tuning`, `Patrols / Audio`. [[Ranged-Combat]] |
| | Spawning & cleanup | Patrols | Toggles, spawn clock, `Patrols / Spawner`, `/ Loot`, `/ Cleanup`, F6 caps. [[Raider-Patrols-And-Convoys]] |
| | War Rig | Patrols | Toggles, model / template / rig status, nearest rig + truck, spawn 14 m ahead, re-apply layout, rebind visuals. [[War-Rig]] |
| Seat & turret poses | Turret spot editor | Patrols | On/off (`[Patrols / Debug] TurretSpotEditor`), numpad help, nearest car + template, selected spot + rider + local position, markers toggle, Next turret / SAVE. [[Turret-Spot-Editor]] |
| | Bus passenger pose editor | Patrols | On/off, key row, numpad help, passenger, joint / side / value, Next joint / Next side / SAVE / RESET. [[Bus-Passenger-Pose-Editor]] |
| | Driver & passenger poses | Patrols | `Patrols / Pose`. [[Seat-And-Arm-Poses]] |
| | Raider arm & weapon poses | Patrols | `Patrols / Pose.<Boltjaw|Flexa|Lugnut|Scrud|Sprokka|Scraffa|Spanna>`. |
| | Turret rider pose | Patrols | `Patrols / Turret pose`. [[Human-Turrets]] |
| Merchants | Merchant item placement | Patrols | On/off, key row, numpad help, bus, object type, selection + local position, step, Next type / Next object / Hold bus still / SAVE layout. [[Merchant-Item-Placement]] |
| | Merchants | Patrols | Toggle, F6 values, loaded buses. [[Coyote-Merchants]] |
| Debug & performance | Performance | Core | Frames measured, WW average / worst frame, per module avg ms/frame + worst job, every job (avg, last, worst, calls, errors, "(off)"), Reset statistics. [[Performance]] |
| | Harmony patches | Core | Conflicts, the dispatcher summary (`hooks: ...`), every patch record per owner (FAILED rows in red). [[Harmony-Hooks]] |
| | Core settings | Core | `[Core] Frame budget (ms)` (default 2). |

## The in-world editors and their keys

The numpad editors keep running in the game **after F7 is closed**; F7 only switches them on, shows the selection and offers the SAVE / RESET buttons the old editors had on keys. Their numpad input is ignored while the game is paused. Use one numpad editor at a time (the bus pose editor owns the numpad while it is on).

**Weapon pose editor** (PlayerBody; on in third person with a weapon drawn): Numpad 8/2 up/down, 6/4 right/left, 7/1 forward/back (muzzle up/down, right/left, roll when ROTATING); Numpad 5 / 0 / . / Enter = MOVING <-> ROTATING; Numpad 9/3 next / previous clip of the drawn weapon; Numpad - delete the clip's own pose; Numpad / copy the shown pose; Numpad * paste it; aiming: Page Up/Down lift the hands, Home/End head tilt, Insert/Delete hands forward. Saves to `config\WildWasteland\PlayerBody\weapon-poses.txt` / `aim-lift.txt`.

**Turret spot editor** (Patrols; near a raider car with turret spots, within 80 m): Numpad 8/2 forward/back, 4/6 left/right, 7/9 down/up, Shift = x5; Numpad 0 next turret, 5 save the spot into the car's template (`riderPos` / `riderPos2` ...), . markers on/off.

**Bus passenger pose editor** (Patrols; near a seated bus passenger): Num0 next joint, Num/ both (mirrored) / left / right, Shift faster; Num8/2 bend, Num4/6 sideways, Num7/9 twist; seat position Num8/2 forward/back, Num4/6 left/right, Num7/9 down/up; Num5 save (`BusPassengerPose.json`), Num. reset to defaults.

**Merchant item placement** (Patrols; near a merchant bus spawned from the patrol editor's MERCHANTS tab): Num/ object type, Num0 next object, Num5 save (`MerchantLayouts.json`); Num8/2 forward/back, Num4/6 sideways, Num7/9 down/up, Shift = x5, Num+ / Num- step size; Ctrl + Num4/6 yaw, Ctrl + Num7/9 pitch, Ctrl + Num8/2 roll.

**Patrol editor** (the ledger) and **Template recorder** are modal windows of their own (they pause the game like F7); open them from their F7 page or bind `[Keys] Patrol editor` / `Template recorder` in F6.

## tools.cfg sections

`[Core]`; `PlayerBody / Editors, Camera, First person, Car seat, Camera culling, Climbing, Animation, Animation (fallback clips), Model, ModAPI`; `NPC / Detection, Senses, Nav, Brain, NpcAim, Idle, Movement, Behaviour, Burrow, Hunt, Ambush, Pounce, Dogs, Nests, Webs, Debug`; `Guns / Tracers, Ballistics, NPC aim, Melee, Ammo`; `HUD / Hit feedback, Crosshair, Headshot sound`; `Patrols / Debug, Traffic tuning, Audio, Combat tuning, Turret pose, Driving, AI, Loot, Spawner, Cleanup, Pose, Pose.<Human>`. About 544 entries; the file is created on the first start with every default.
