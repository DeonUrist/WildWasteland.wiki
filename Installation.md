# Installation

Wild Wasteland (WW) is one BepInEx 5 plugin, `WildWasteland.dll`, combining gameplay modules. Version 0.1.36 RC33 is experimental; features marked Testing await Denis's in-game verification.

## 1. What it replaces

Move these out of `BepInEx\plugins\` **before** the first start (into `BepInEx\disabled-by-WildWasteland\` for example - keep them until you are sure; their config and data files stay where they are and WW reads them once):

| Standalone mod (folder / DLL) | Module in WW | Enabled switch |
|---|---|---|
| Apocaplayer 2.3.9 (`plugins\Apocaplayer\`), Apocaclimber | [[PlayerBody-Module]] | `[PlayerBody] Enabled` |
| NPC Overhaul / NPCAI 1.9.15 (`plugins\NPCAI\`) | [[NPC-Module]] | `[NPC] Enabled` |
| Gunplay 1.3.0 (`plugins\Gunplay\`), Apocaunloader | [[Guns-Module]] | `[Guns] Enabled` |
| Gunplay HUD 1.2.2 (`plugins\GunplayHUD\`) | [[HUD-Module]] | `[HUD] Enabled` |
| CleanHUD, Immersive Map | [[CleanHUD-Module]] | `[CleanHUD] Enabled` |
| Stew Pot 0.1.1 | [[Survival-Module]] | `[Survival] Enabled` |
| Apocalypter Quests 1.8.2 | [[Quests-Module]] | `[Quests] Enabled` |
| Apocapatrol 2.14.4 (`plugins\Apocapatrol\`), War Rig 1.1.3 (`plugins\WarRig\`), Merchant Object Spotter | [[Patrols-Module]] | `[Patrols] Enabled` |

From RC23, Apocasetter and its installer queue replaced standalones for disable. The title menu names/counts them and asks for a restart; the installer then moves files into the recoverable disabled cache, retaining configs. WW waits before taking over to avoid duplicate features. This also covers WomenOfWasteland, HealthStacks and iTweenGuard. Without the installer/API, follow the manual-disable notice. From RC33, Quests is included and its standalone must be disabled. Optional Talk, Engine Sim, ChaseCamera and Apocapocket remain installed separately. Apocaraider (the old monolith) is not detected - remove it by hand.

## 2. Files

Unzip the release into `BepInEx\plugins\`:

```
BepInEx\plugins\WildWasteland\WildWasteland.dll
BepInEx\plugins\WildWasteland\icon.png                      (Apocasetter icon, optional)
BepInEx\plugins\WildWasteland\theme\game\, theme\ledger\    skin of the F7 window and the editors
BepInEx\plugins\WildWasteland\PlayerBody\Models\            Player_female/male/max.glb + .png, arms textures, UI pictures,
                                                            apocaplayer_anims / _climbing / _camera.bundle, Hud\*.png
BepInEx\plugins\WildWasteland\PlayerBody\Sounds\Female\     human_hurt.wav, human_hurt_2.wav
BepInEx\plugins\WildWasteland\NPC\Models\                   npcai_dogs.bundle (+ npcai_wildhound.bundle)
BepInEx\plugins\WildWasteland\Guns\Sounds\                  knifestab.wav
BepInEx\plugins\WildWasteland\HUD\Sounds\                   headshot.mp3   (Textures\ optional: copies are built in)
BepInEx\plugins\WildWasteland\Patrols\                      BaseTemplates\, PlayerTemplates\, Textures\, Sounds\, PatrolsAndLoot.json,
                                                            MerchantLayouts.json, BusPassengerPose.json, WarRig\WarRig.glb + WarRig_colliders.glb
```

Missing assets are warnings, not failures: WW falls back to the old plugin folder (`plugins\Apocaplayer\`, `plugins\NPCAI\Models\`, `plugins\Gunplay\Sounds\`, `plugins\GunplayHUD\Sounds\`, `plugins\Apocapatrol\`, `plugins\WarRig\`) or to a copy embedded in the DLL (HUD crosshair textures, Patrols default templates). The Patrols module copies everything it finds in the old folders into its new folder on the first start. Without its models and bundles the PlayerBody module has no body to show.

Config and data:

```
BepInEx\config\com.denis.apocalypter.wildwasteland.cfg     F6 settings (Apocasetter page "Wild Wasteland")
BepInEx\config\WildWasteland\tools.cfg                      F7 technical settings
BepInEx\config\WildWasteland\<Module>\                      data and save sidecars (PlayerBody poses, NPC\Saves, Patrols\Saves, Patrols\roads ...)
```

## 3. Requirements and companions

- BepInEx 5.4.x (HarmonyX). Apocalypter as on Steam (Unity 2020.3).
- **Apocasetter** (recommended): the F6 Mods menu lists Wild Wasteland with every setting and rebindable key. WW runs without it.
- Works with: Apocasaver (see [[Saves-And-Compatibility]]), ApocaLanguage, ModProfiler, Apocaspawner, FlyingKlick's Dog Companion, ApocaDustStorm, MotorcycleMod, Apocapocket, Part Adjustment / Ultimate Tools.
- ApocalypterAI drives the same NPC actions as the NPC module: use one or the other.

## 4. First start

1. Start the game. In `BepInEx\LogOutput.log` look for `Loading [Wild Wasteland 0.1.0]`, then `[PlayerBody] started (N patches)` ... `[Patrols] started (N patches)`, then the summary:
   ```
   Wild Wasteland 0.1.0 modules:
     PlayerBody (Player body & animation): on, patches N
     NPC (NPC AI & navigation): on, patches N
     Guns (Guns, ammo & tracers): on, patches N
     HUD (Combat HUD): on
     Patrols (Patrols, traffic & War Rig): on, patches N
     core hooks: CreateObject.OnEnter[1/6] SendEvent.OnEnter[3/0] ...
   ```
   Every module `on`, no `(NOT PATCHED)`.
2. On the very first start the old settings are copied (`[<Module>] migrated <old cfg> [section] key = value` lines) - see [[Migration-From-Standalone-Mods]].
3. Press **F6** (Apocasetter) and open the Wild Wasteland page; press **F7** for the tool window ([[F7-Tool-Window]]).
4. Load a save or start a new game and run through [[Troubleshooting]] if anything looks off.

## 5. Uninstall

Delete `BepInEx\plugins\WildWasteland\` (and the two cfg files / `BepInEx\config\WildWasteland\` if you want a clean slate). Put the standalone mods back if you want their features. Saves made with WW load without it exactly like saves made with the standalone mods load without them: the mod-created objects (raider crews, motorcycles, War Rigs) cannot be restored by the game alone; everything else is fine. See [[Saves-And-Compatibility]].
