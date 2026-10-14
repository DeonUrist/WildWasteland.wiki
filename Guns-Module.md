# Guns, ammo & tracers (module Guns)

| Field | Value |
|---|---|
| Module | Guns |
| Framework | - |
| Status | Testing |
| F6 toggle | `[Guns] Enabled` |
| F7 tools | Weapons & HUD → Tracers & projectiles, NPC aim, Ammo & magazines, Armor & overflow, Bosses & orbs |
| Source | Gunplay 1.3.0 (incl. the absorbed Apocaunloader 1.3.0 ammo mechanics) |
| Since | 0.1.0 |

## What it does
Real bullets for every gun in the game (yours and the NPCs'): travel time, tracers, damage falloff with range, headshots, vehicle part damage and wheels that pop off. NPC gunmen aim at your body and lead you. Your melee weapons cut wheels (fitted ones too) and stab corpses. Monster projectiles stop at walls. The human bosses get adjustable health. On the ammo side every gun keeps its own magazine, you can hold Reload to unload, and a smaller backpack or body armor drops what no longer fits instead of deleting it.

It replaces the standalone **Gunplay** (`com.denis.apocalypter.gunplay`) and **Apocaunloader** (`com.denis.apocalypter.apocaunloader`) mods; remove `BepInEx\plugins\Gunplay\` and `BepInEx\plugins\Apocaunloader\`, otherwise this module stays off and says so in the log and on the F7 Modules page.

## Features
| Page | Framework | F6 toggle |
|---|---|---|
| [Projectiles And Tracers](Projectiles-And-Tracers) | Tracers | `[Guns] Projectiles` |
| [Shotgun Spread](Shotgun-Spread) | Tracers | `[Guns] Projectiles` |
| [Ironsight Zoom](Ironsight-Zoom) | Camera | `[Guns] IronsightWheelZoom` |
| [Toggle Ironsights](Toggle-Ironsights) | Camera | `[Guns] ToggleIronsights` |
| [Smooth Weapon Switch](Smooth-Weapon-Switch) | Camera | `[Guns] SmoothWeaponSwitch` |
| [Vehicle Part Damage](Vehicle-Part-Damage) | Tracers | `[Guns / Projectiles] VehicleDamage` |
| [Guns NPC Aim](Guns-NPC-Aim) | Tracers | `[Guns] NpcAim` |
| [Melee On Wheels](Melee-On-Wheels) | Tracers | `[Guns] MeleeOnWheels` |
| [Melee On Corpses](Melee-On-Corpses) | Tracers | `[Guns] Projectiles` |
| [Monster Projectiles](Monster-Projectiles) | Tracers | `[Guns] MonsterProjectilesHitWalls` |
| [Boss Health](Boss-Health) | Bosses | `[Guns] BossHealth` |
| [Per Gun Magazines](Per-Gun-Magazines) | Ammo | `[Guns] PerGunMagazines` |
| [Hold To Unload](Hold-To-Unload) | Ammo | `[Guns] Unloading` |
| [Backpack Overflow](Backpack-Overflow) | Ammo | `[Guns] BackpackOverflow` |
| [Armor Overflow](Armor-Overflow) | Ammo | `[Guns] ArmorOverflow` |

## Frameworks (source folders)
| Framework | Folder | What is in it | Pages |
|---|---|---|---|
| Tracers | `src/Modules/Guns/Tracers/` | Projectile simulation, tracers, impact effects, NPC lead, vehicle part damage, melee on wheels / corpses, monster orbs | [Projectiles And Tracers](Projectiles-And-Tracers), [Vehicle Part Damage](Vehicle-Part-Damage), [Guns NPC Aim](Guns-NPC-Aim), [Melee On Wheels](Melee-On-Wheels), [Melee On Corpses](Melee-On-Corpses), [Monster Projectiles](Monster-Projectiles) |
| Bosses | `src/Modules/Guns/Bosses/` | Human boss health scaling | [Boss Health](Boss-Health) |
| Camera | `src/Modules/Guns/Camera/` | Ironsight zoom and toggle aiming, weapon lowering and raising | [Ironsight Zoom](Ironsight-Zoom), [Toggle Ironsights](Toggle-Ironsights), [Smooth Weapon Switch](Smooth-Weapon-Switch) |
| Ammo | `src/Modules/Guns/Ammo/` | Per-gun magazine ledger, hold-to-unload, backpack and armor overflow drops (ex Apocaunloader) | [Per Gun Magazines](Per-Gun-Magazines), [Hold To Unload](Hold-To-Unload), [Backpack Overflow](Backpack-Overflow), [Armor Overflow](Armor-Overflow) |

Jobs: `Guns.Tracers` (every frame), `Guns.Bosses` (0.5 s), `Guns.Ammo` (every frame). Shared hooks: CreateObject, SetFsmFloat, Raycast.OnEnter, SensorGetDetectionRayHit, GetButtonDown, ActivateGameObject.OnEnter, Fsm.EnterState, Fsm.ProcessEvent (see [[Harmony-Hooks]]).

## F6 section `[Guns]`
| Setting | Default | Meaning |
|---|---|---|
| `Enabled` | true | Whole module. Off at runtime: bullets in flight vanish, everything returns to the game's own behaviour. |
| `Projectiles` | true | Real bullets (old `EnableGunplay`). Off = the game's instant hits; ammo features keep working. |
| `PerGunMagazines` | true | Every gun keeps its own magazine and chamber state. |
| `Unloading` | true | Hold Reload to unload (old `EnableUnloading`). |
| `BackpackOverflow` | true | Drop excess ammo on a smaller backpack. |
| `ArmorOverflow` | true | Drop armor plates on lower-capacity armor. |
| `BossHealth` | true | Apply `[Guns / Bosses] AdjustHumanBossHP`. |
| `MonsterProjectilesHitWalls` | true | Monster orbs stop at walls and vehicles. |
| `MeleeOnWheels` | true | Melee weapons hit wheels hard, fitted ones too. |
| `NpcAim` | true | NPCs aim at your body and lead moving targets. |
| `IronsightWheelZoom` | true | Mouse-wheel zoom while aiming in first person. |
| `ToggleIronsights` | false | Press Aim Down Sights once to aim, again to stop. |
| `SmoothWeaponSwitch` | true | Lower and raise weapons when switching or holstering. |
| `[Guns / Projectiles]` | | `BulletSpeed` 250, `BoltSpeed` 60, `HeadshotMultiplier` 1.5, `Tracers` true, `PlayerGunTracers` true, `VehicleDamage` true, `WheelPopOff` true |
| `[Guns / Ranges]` | | `PistolRange` 60, `SmgRange` 70, `RifleRange` 120, `SniperRange` 250, `ShotgunRange` 35, `CrossbowRange` 90 (m) |
| `[Guns / Ammo] HoldSeconds` | 0.35 | Hold time before unloading. |
| `[Guns / Bosses] AdjustHumanBossHP` | 40 | Boss health in % of the game's own. |
| `[Keys] Guns: unload fallback key` | R | Only used if the game's Reload input cannot be read. |

## F7
Version 0.1.3 adds `[Guns / Ballistics] PlayerAccuracy` (100) and `NpcAccuracy` (50) for circular shotgun pellet distribution; see [Shotgun Spread](Shotgun-Spread).

Group **Weapons & HUD**, five pages: each shows live values (bullets in flight, tracked magazines, bosses...), the related F6 switches and the technical settings from tools.cfg (`[Guns / Tracers]`, `[Guns / Ballistics]`, `[Guns / NPC aim]`, `[Guns / Melee]`, `[Guns / Ammo]`). These were hidden constants in Gunplay; their defaults are unchanged.

## Services
- Provides `Services.Guns` (`IGunsApi`, ex `Gunplay.Api`): `ProjectilesEnabled`, `EffectiveRange(kind)`, `TryGetWeaponKind`, `HandlesFittedWheelMelee`. The NPC module uses it to stand its vanilla shot observers down; Patrols uses `HandlesFittedWheelMelee`.
- Uses `Services.Npc` (shot noise, hurt reactions, distance spread; built-in fallbacks when the NPC module is off) and `Services.Hud` (hit numbers; sets `ExternalReporter` while projectiles are on, so the HUD does not count a hit twice).
- Reads `Services.Animation.PlayerThirdPerson` so first-person ironsight zoom leaves third-person zoom to PlayerBody.

## Files
- `BepInEx\plugins\WildWasteland\Guns\Sounds\knifestab.wav` (corpse stab sound; the old `plugins\Gunplay\Sounds\` copy is used if the new one is missing; without either, the game's knife sound plays).

## Saves
Per-gun magazines are stored in the game's own save file under the key `Apocaunloader.Magazines`, exactly as Apocaunloader 1.3.0 / Gunplay 1.3.0 did, so existing saves keep their magazines. A save made with Wild Wasteland still loads without it (the game ignores the extra key).

## Migration
On the first Wild Wasteland start the settings of `com.denis.apocalypter.gunplay.cfg` are copied (without that file, the same keys from Apocaraider's cfg), plus the ammo settings of `com.denis.apocalypter.apocaunloader.cfg` where Gunplay had none. Old files are never changed.
