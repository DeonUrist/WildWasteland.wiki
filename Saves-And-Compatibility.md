# Saves And Compatibility

## Saves

Wild Wasteland 1.0 includes its own single-player save manager. Native ES3 world serialization and existing module keys/formats are retained, while snapshots, metadata, companion files and recovery are managed together. Legacy SaveGame1-10 slots remain readable; new named saves use distinct WW identities. Move the complete save and companion-file set when transferring an installation.

### Save library and recovery

Use Save or Load to open the library. It offers named snapshots, screenshot previews, world names, dates, distance from the starting area, search and separate Manual, Autosave and Backups views. Overwrite, delete, restore and load actions require confirmation. Manual snapshots are not pruned by autosave retention. SYSTEM contains saving and optional cleanup controls.

Saving freezes input/time before capture, validates staged files and publishes them with a durable undo journal. Interrupted work is recovered before further world writes. Backups preserve companion files and timestamps; restoring also removes newer companions absent from that backup after first creating an undo copy. Backup storage is under the native save root in WildWasteland-Saves/Backups. These paths are independent of the multiplayer fork.

### Autosaves and vehicles

Fresh settings use a 20-minute interval, a 30-second visible warning, five autosaves and five backup versions. Combat or vehicle-fight activity defers saving until ten quiet seconds have passed, then restarts the warning. Screenshots are enabled; optional cleanup and driving autosaves default off. Existing saved settings retain precedence over tuned defaults.

Manual and exit saves work while seated. Loading a seated save parks and brakes the car, waits for supported terrain and standing clearance, then places the player beside it. The camera holder is detached/reanchored and its mouse axes reset to avoid a player/camera rotation loop. Continue selects the newest published SP snapshot.

The new save workflow remains **Testing**: check backup/restore and interruption recovery on disposable copies, as well as seated save/reload and camera stability, before relying on a particular setup.

| Data | Where | Format | Written by |
|---|---|---|---|
| Patrol state (raider cars, crews, factions, merchants' stock, spawn clock, world traffic) | ES3 key `Apocapatrol.Patrol` inside the world save + sidecar `BepInEx\config\WildWasteland\Patrols\Saves\<slot>.bin` (+ `.bak`); both participate in the save transaction | Apocapatrol schema 14, magic `APOC`, base64 | Patrols ([[Patrols-Save-Data]]) |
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
The module keys, sidecar formats and prefab ids remain compatible, but WW 1.0 named-slot selection, metadata and recovery require its save manager. A standalone/native loader may not list the new filenames. Preserve a complete backup and use a loader that recognizes the chosen slot; do not assume copying one ES3 file transfers all module state.

### Loading a WW save without any of these mods
The game loads the world and the player; everything vanilla is fine. Objects the mods created cannot be restored by the game alone: raider crews (their `Crew` / `Pilot` components are unknown types), motorcycles and War Rigs (unknown prefab ids). That is exactly what happened with the standalone mods removed - WW did not change it. Per-gun magazines and the NPC knowledge are simply ignored.

### Switching a module off
The Patrols module must be **on** while loading a save with motorcycles / War Rigs (the prefab ids are resolved only while it runs). Guns off = magazines are not loaded / saved while off. NPC off = no senses sidecar.

## Apocasaver

Wild Wasteland 1.0 replaces standalone Apocasaver's save engine, callbacks and history ownership after the integrated replacement installs. Disable standalone Apocasaver for ordinary use. Compatible hinge and hand-pose metadata remain supported. Apocasetter is a separate settings/mod-management plugin and remains supported.

Patrols, NPC knowledge, POI state, exploration, quests and crew companions participate directly in WW transactions. Conservative save cleanup is optional and default off; abandoned-patrol cleanup has its own controls. No multiplayer player records or shared-vision data are imported.

## Other mods

| Mod | Compatibility notes |
|---|---|
| Apocasetter | Recommended: the F6 page. WW works without it (then there is no settings UI besides the cfg files and F7). |
| ApocaLanguage, ModProfiler, Apocaspawner, Apocatremors, CaveDarkness, Apocapocket, Apocatemplater, Apocahud | Remain separate. Apocaspawner gets the War Rig in its catalog while Patrols runs. Apocapocket's slots are supported by the body/HUD integration. |
| HealthStacks, iTweenGuard | Integrated/replaced; disable their standalone plugins. |
| FlyingKlick's Dog Companion | Supported through `[NPC] DogCompanionCompat` (shared dog animations). |
| ApocaDustStorm | Supported: NPC senses react to its storms; the War Rig shelters from them. |
| MotorcycleMod | Patrols prepares its rear access when it is loaded. |
| Part Adjustment / Ultimate Tools, Hazel Cars, ApocalypterGarage | Coexist (shared PlayMaker targets, cheap WW handlers). Garage objects are never touched by WW. |
| ApocalypterAI | Drives the same NPC actions as the NPC module: switch `[NPC] Enabled` off or remove ApocalypterAI. Only one brain per body. |
| Apocaraider (old monolith) | Replaced by NPC + Guns + HUD; not auto-detected. Remove it. |
| Mods that used `NPCAI.Api`, `Apocaplayer.ModAPI`, `Gunplay.Api`, `GunplayHUD.Api` by reflection | Those public types no longer exist (they became `Core.Services` inside WW). No known mod outside WW used them; ask for a shim if yours does. |

## Floating origin

The game shifts the whole world every ~1000 m. Core tells every module (`OnOriginShift`) and the ported code moves what it caches: bullets in flight, floating damage numbers, NPC ghosts / waypoints / camp maps, a climb in progress, traffic pilots. NPCAI and Gunplay used to let some of these jump; that is fixed, not changed.
