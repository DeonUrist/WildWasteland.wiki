# Saves And Compatibility

## Saves

Wild Wasteland writes exactly what the standalone mods wrote - same keys, same formats, same timing - so saves move freely between the standalone mods and WW.

| Data | Where | Format | Written by |
|---|---|---|---|
| Patrol state (raider cars, crews, factions, merchants' stock, spawn clock, world traffic) | ES3 key `Apocapatrol.Patrol` inside the game's `SaveGameN.es3` (written ~1 s after the save finishes) + sidecar `BepInEx\config\WildWasteland\Patrols\Saves\SaveGameN.es3.bin` (+ `.bak`) | Apocapatrol schema 14, magic `APOC`, base64 | Patrols ([[Patrols-Save-Data]]) |
| Per-gun magazines | ES3 key `Apocaunloader.Magazines` inside the save file | `Apocaunloader.Magazines\|1` (Gunplay 1.3.0 / Apocaunloader 1.3.0) | Guns ([[Per-Gun-Magazines]]) |
| What NPCs knew (ghosts, targets, searches) | `BepInEx\config\WildWasteland\NPC\Saves\SaveGameN.es3.senses.txt` | NPCAI `v1` text | NPC ([[NPC-Senses]]) |
| Nest layouts | `BepInEx\config\WildWasteland\NPC\nest-layouts.txt` | NPCAI text (POI-local) | NPC |
| Motorcycles, War Rig | the game's own object records with ES3 prefab ids 735710202610050001 / 735710202610090001 | vanilla ES3 | the game; WW resolves the ids on load |
| Components on saved objects (`Crew`, `Pilot`, `WarRigUnit`, `SuspensionTune`, ...) | the game's own object records, type strings `Apocapatrol.X, Apocapatrol` / `WarRig.X, WarRig` | vanilla ES3 | the game; WW maps the type names on load |
| Player body, HUD, poses | nothing in saves (data files only) | - | - |

Old locations are still read when the new file is missing: `config\Apocapatrol\Saves\`, `config\Apocapatrol.roads\`, `config\NPCAI\Saves\`, `config\Apocaraider\Saves\`.

### Loading a save made with the standalone mods
Works directly. Patrols with crews, motorcycles, War Rigs and magazines are restored; with `[Debug] VerboseLog` the log shows `SaveTypes: Apocapatrol.Crew, Apocapatrol -> WildWasteland.Modules.Patrols.Crew` for every mapped component type. If the standalone mod is still loaded, WW leaves the type lookup to it (and its module is off anyway).

### Loading a WW save in the standalone mods
Works: the keys, sidecars and prefab ids are the same. Copy `config\WildWasteland\Patrols\Saves\<slot>.bin` to `config\Apocapatrol\Saves\` if Apocapatrol should use the sidecar rather than the copy inside the save file.

### Loading a WW save without any of these mods
The game loads the world and the player; everything vanilla is fine. Objects the mods created cannot be restored by the game alone: raider crews (their `Crew` / `Pilot` components are unknown types), motorcycles and War Rigs (unknown prefab ids). That is exactly what happened with the standalone mods removed - WW did not change it. Per-gun magazines and the NPC knowledge are simply ignored.

### Switching a module off
The Patrols module must be **on** while loading a save with motorcycles / War Rigs (the prefab ids are resolved only while it runs). Guns off = magazines are not loaded / saved while off. NPC off = no senses sidecar.

## Apocasaver

Apocasaver (autosave, named saves, clean saves, save transactions) works with WW. Two things changed because Apocasaver looks for the **Apocapatrol plugin GUID**, which WW does not register:
- Apocasaver's patrol participant (tracking the sidecar inside its transaction, forcing patrol builds to wait, treating abandoned raider assemblies as clean-save candidates) is inactive. Patrol saves happen exactly as standalone Apocapatrol did without Apocasaver, and the `Apocapatrol.Patrol` key is carried forward by Apocasaver's normal retention of mod keys.
- Abandoned raider cars are no longer removed by Apocasaver's clean-save step; the Patrols `Cleanup` feature removes them instead.
Convoy spawns are still postponed around Apocasaver's autosaves (WW reads its timer), and Guns injects its magazine key before Apocasaver's final flush as before.

## Other mods

| Mod | Status with WW 0.1.0 |
|---|---|
| Apocasetter | Recommended: the F6 page. WW works without it (then there is no settings UI besides the cfg files and F7). |
| ApocaLanguage, ModProfiler, Apocaspawner, Apocatremors, HealthStacks, CaveDarkness, iTweenGuard, Apocapocket, Apocatemplater, Apocahud | Unaffected. Apocaspawner gets the War Rig in its catalog while Patrols runs. Apocapocket's slots are read by the PlayerBody equipment display. |
| FlyingKlick's Dog Companion | Supported through `[NPC] DogCompanionCompat` (shared dog animations). |
| ApocaDustStorm | Supported: NPC senses react to its storms; the War Rig shelters from them. |
| MotorcycleMod | Patrols prepares its rear access when it is loaded. |
| Part Adjustment / Ultimate Tools, Hazel Cars, ApocalypterGarage | Coexist (shared PlayMaker targets, cheap WW handlers). Garage objects are never touched by WW. |
| ApocalypterAI | Drives the same NPC actions as the NPC module: switch `[NPC] Enabled` off or remove ApocalypterAI. Only one brain per body. |
| Apocaraider (old monolith) | Replaced by NPC + Guns + HUD; not auto-detected. Remove it. |
| Mods that used `NPCAI.Api`, `Apocaplayer.ModAPI`, `Gunplay.Api`, `GunplayHUD.Api` by reflection | Those public types no longer exist (they became `Core.Services` inside WW). No known mod outside WW used them; ask for a shim if yours does. |

## Floating origin

The game shifts the whole world every ~1000 m. Core tells every module (`OnOriginShift`) and the ported code moves what it caches: bullets in flight, floating damage numbers, NPC ghosts / waypoints / camp maps, a climb in progress, traffic pilots. NPCAI and Gunplay used to let some of these jump; that is fixed, not changed.
