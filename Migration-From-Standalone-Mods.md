# Migration From Standalone Mods

What happens on the **first start** of Wild Wasteland on a machine that ran the standalone mods, and what you have to do by hand.

## What you do

1. Move the standalone plugins out of `BepInEx\plugins\` (Apocaplayer, Apocaclimber, NPCAI, Gunplay, Apocaunloader, GunplayHUD, Apocapatrol, WarRig, MerchantSpotter; also Apocaraider if you still have it). A folder like `BepInEx\disabled-by-WildWasteland\` keeps them for a rollback. **Leave their config files in `BepInEx\config\` and their data folders in place** - WW reads them once.
2. Copy the assets WW needs into `BepInEx\plugins\WildWasteland\<Module>\` if the release zip did not include them (see [[Installation]]). Patrols does this itself for its own data and the War Rig models; the other modules fall back to the old plugin folders while they still exist.
3. Start the game once, read the log, then check F6 and F7.

## What WW does on the first start

"First start" = the WW cfg file did not exist (`BepInEx\config\com.denis.apocalypter.wildwasteland.cfg` for F6 settings; `BepInEx\config\WildWasteland\tools.cfg` for F7 settings - the two are checked separately). Every migration is logged as `[<Module>] migrated <old cfg> [section] key = value`. Old files are **never** written or deleted. After the first start your edits in WW's files are never overwritten by the old ones again.

### Settings copied

| Module | Read from | Notes |
|---|---|---|
| PlayerBody | `com.denis.apocalypter.apocaplayer.cfg` (every visible key, including the keys Apocaplayer moved between 2.1.11 and 2.3.5 - newest wins), `com.denis.apocalypter.apocaclimber.cfg` (`[General] Enabled` -> Climbing, climb tuning -> F7), `config\Apocaplayer\camera.cfg` (third-person wheel distances -> F7 `PlayerBody / Camera`) | KeyCode key names become InputSystem names (Alpha1 -> Digit1, Keypad* -> Numpad*, Return -> Enter, LeftControl -> LeftCtrl ...). Hidden settings had no file (never saved) - their defaults are unchanged. |
| NPC | `com.denis.apocalypter.npcai.cfg` (General, Gunplay NpcAim, Detection, Pathfinding, Debug -> F7 `NPC / Debug`), `config\NPCAI\hidden-settings.not-saved` if you ever made one (every hidden entry, incl. the `[Behaviour]` switches that are F6 toggles now) | `[Keys] NPC test web` starts as None (was F9 = the game's hide-UI key). |
| Guns | `com.denis.apocalypter.apocaunloader.cfg` `[General]` (Enabled -> Unloading, HoldSeconds, AnimationTimeout, FallbackKey, DropBackpackOverflow), then `com.denis.apocalypter.gunplay.cfg` (General, Gunplay, Tracers ranges, Ammo); without a Gunplay cfg the same keys from `com.denis.apocalypter.apocaraider.cfg` | Later sources win, as Gunplay 1.3.0 itself did. The old rule "standalone unloader off and no Gunplay overflow key -> BackpackOverflow off" is kept. |
| HUD | `com.denis.apocalypter.gunplayhud.cfg` (or Apocaraider's cfg without it), `config\GunplayHUD\hidden-settings.not-saved` (DamageFontSize / HitMarkerSize -> F7) | The retired `TurnOffCrosshair = true` becomes `Crosshair = 0` and `SelectionDot = false` unless those keys were set. |
| Patrols | `com.denis.apocalypter.apocapatrol.cfg` (every section: Experimental, World traffic prototype, General, Scaling, Combat, Balance, Debug, and the old moved keys such as `[Convoy spawner] Enabled`, `[Debug] WitnessMeChance`, `[Debug] TemplateSpawnerKey`; the hidden / pose sections when present), `com.denis.apocalypter.warrig.cfg` (`[Spawn] Enabled`, `WarRigPercent`, `[Recovery] Enabled`), `com.denis.apocalypter.merchantspotter.cfg` (`[Debug] Enabled`) | The old `[General] Enabled` becomes `Automatic spawns`; the module switch is new. `[Keys] Bus passenger pose editor` (old default Insert) and `Merchant item editor` (old default Numpad*) are only carried over when you had changed them. |

Not migrated: each mod's `[General] Apocasetter` marker and `[Debug] VerboseLog` (WW has one shared `[Debug] VerboseLog`).

### Data files copied (only when the new file is missing; the old location stays readable)

| Module | Old | New |
|---|---|---|
| PlayerBody | `config\Apocaplayer\weapon-poses.txt`, `aim-lift.txt`, `ignition-key.txt`, `legacy-base-lines.txt`, `weapon-grips.cfg`, `BuiltinPoses.generated.cs` | `config\WildWasteland\PlayerBody\` (checked on every start) |
| NPC | `config\NPCAI\Saves\*.senses.txt`, `config\NPCAI\nest-layouts.txt` | `config\WildWasteland\NPC\Saves\`, `config\WildWasteland\NPC\nest-layouts.txt` (reads fall back to `NPCAI\Saves`, then `Apocaraider\Saves`) |
| Patrols | `plugins\Apocapatrol\BaseTemplates\`, `PlayerTemplates\`, `OldTemplatesFolder\`, `CarTemplates\`, `Textures\`, `Sounds\`, `PatrolsAndLoot.json`, `MerchantLayouts.json`, `BusPassengerPose.json(.bak)`, the marker files; `plugins\WarRig\WarRig.glb`, `WarRig_colliders.glb`, `Defaults\`; `plugins\Apocapatrol\theme\` | `plugins\WildWasteland\Patrols\`, `plugins\WildWasteland\Patrols\WarRig\`, `plugins\WildWasteland\theme\` |
| Patrols (saves) | `config\Apocapatrol\Saves\<slot>.bin(.bak)`, road cache `config\Apocapatrol.roads\` | New writes go to `config\WildWasteland\Patrols\Saves\` and `...\Patrols\roads\`; the old files are read when the new ones are missing |
| Guns, HUD | no data files | - |

### Saves

From 0.1.36 RC33, native [Quests & hiring](Quests-Module) replaces standalone Apocalypter Quests 1.8.2. Disable that DLL and retain its files. Missing WW settings import from the original cfg; missing custom text and Voice Actors files import from active/Apocasetter-disabled Quests folders before embedded defaults fill gaps. Existing WW choices/files win. ES3 key ApocalypterQuests, AQ1 records, legacy fallback backups and numbered crew-history paths remain supported. Apocatalker stays optional and separate.

Nothing to migrate: every save key and format is unchanged (see [[Saves-And-Compatibility]]). Old saves with patrols, motorcycles, War Rigs and per-gun magazines load directly.

## What changed for you

- Hotkeys: editor keys default to None (open the editors from F7 or bind a key in F6). Everything else keeps its old default.
- New feature toggles, all defaulting to the old behaviour (on): PlayerBody `EquipmentOnBody`, `FemalePainSounds`, `SmoothWeaponSway`, `FirstPersonJumpLegs`, `SmoothAimDownSights`, `PickAssist`, `IgnitionKey`, `RustlinerDoorways`, `LanceIgnoresOwnCar`; NPC `Storms`, `DogCompanionCompat` and the former hidden `[Behaviour]` switches; Guns `PerGunMagazines`, `BossHealth`, `MeleeOnWheels`, `NpcAim`; HUD `HeadshotVolume`; Patrols `Faction battles`, `Merchants`, `Cleanup` (visible now).
- Every hidden / never-saved setting of the old mods is a real entry in `tools.cfg`, editable on F7 ([[F7-Tool-Window]]).
- The old mods' always-on info log lines need `[Debug] VerboseLog` now; warnings and errors are unchanged (rate-limited to 5 repeats per message).
- `[General] Apocasetter` of each old mod is gone; WW has one.

## Rolling back

Move the standalone DLLs back and delete `BepInEx\plugins\WildWasteland\` (or set every module's `Enabled` to false). The old cfg files were never changed. Saves made meanwhile load in the standalone mods (same keys / formats; the patrol sidecar written by WW lives in `config\WildWasteland\Patrols\Saves\` - copy it to `config\Apocapatrol\Saves\` if the copy embedded in the save file is not enough).
