# Backlog Candidates

The remaining standalone mods that could become modules (or features) of Wild Wasteland, from `docs/modules.md` section 4 (snapshot of `V:\Repos\Apocalypter`, 2026-10-13). Each entry is a backlog item for the project board (module **Future**, status **Backlog**); `tools/wiki-index.py` reads these headings into `features.json` and [[Feature-Status]]. Nothing here is decided; the notes say what a port would have to solve.

## Women of Wasteland
- Module: Future
- Framework: NPC / Bodies
- Status: Backlog
- Source: womenofwasteland 1.0.0 / 21d05c6 (`com.denis.apocalypter.womenofwasteland`)

Female raider bodies, split out of Apocaraider 1.7.0. Would be a framework of the NPC module (or PlayerBody's model loader shared through a service). Needs its model assets shipped like PlayerBody's.

## Apocapocket
- Module: Future
- Framework: Inventory
- Status: Backlog
- Source: Apocapocket 2.0.10 / 41a5032 (`com.denis.apocalypter.apocapocket`)

Extra item slots (weapon slots hold items, backpacks add slots 4-6). Owns save data and uses Apocasaver's `HandPose` keys (`apocasaver.pose.*`) by reflection. PlayerBody's equipment display reads it by type name today; absorbing it needs a Core inventory interface (slots, drawn slot, busy) and keeping the `HandPose` calls by reflection.

## Apocaunloader (leftover)
- Module: Future
- Framework: Guns / Ammo
- Status: Backlog
- Source: Apocaunloader 1.3.0 / 7a215cb (`com.denis.apocalypter.apocaunloader`)

Its mechanics (hold-to-unload, overflow drops, per-gun magazines) are already in the Guns module through Gunplay 1.3.0, and the standalone plugin is in Guns' `ConflictsWith`. Left here only to diff a newer standalone commit against the Guns module; otherwise nothing to port.

## Health Stacks
- Module: Future
- Framework: Player / Items
- Status: Backlog
- Source: HealthStacks 1.0.0 / a326d8d (`com.denis.apocalypter.healthstacks`)

Stackable health items. Small; candidate for a "Items" module together with other item tweaks.

## Apocatremors
- Module: Future
- Framework: NPC / Hazards
- Status: Backlog
- Source: Apocatremors 1.2.0 / 60f2bb2 (`com.denis.apocalypter.apocatremors`)

Desert ambushes while you drive. Overlaps with the NPC module's ambush / burrow animals and with Patrols' spawn budget: port as an NPC Hazards feature that spawns through the shared spawn recipe and respects `Max cars in event` style caps.

## Cave Darkness
- Module: Future
- Framework: Player / Camera
- Status: Backlog
- Source: CaveDarkness 1.0.0 / 2eac97c (`com.denis.apocalypter.cavedarkness`)

Darker caves. Touches the same light probes / cave detection as PlayerBody's `Cave.cs` and the NPC senses' light level: port as a PlayerBody Camera feature sharing the cave state.

## Ultimate Tools
- Module: Future
- Framework: Vehicles / Tools
- Status: Backlog
- Source: ultimatetools 2.3.2 / e0abb4c (`com.denis.apocalypter.partadjustment`)

Already a merge (Part Adjustment + toolbox) that kept Part Adjustment's GUID for save compatibility. Absorbing it means a second plugin class with that GUID (AGENTS.md 5.8 exception, decision needed) and sharing the `GetButtonDown.OnUpdate` dispatcher. Could also stay standalone.

## Apocaclimber (absorbed)
- Module: Future
- Framework: PlayerBody / Climbing
- Status: Backlog
- Source: Apocaclimber 1.0.2 / (no git) (`com.denis.apocalypter.apocaclimber`)

Already inside PlayerBody (`Climbing/`) through Apocaplayer 2.3.9 and listed in its `ConflictsWith`; its cfg is migrated. Listed only so the board shows it as absorbed - nothing to port; could be closed.

## iTween Guard
- Module: Future
- Framework: Core / Fixes
- Status: Backlog
- Source: iTweenGuard 1.0.0 / d7f5411 (`com.denis.apocalypter.itweenguard`)

A tiny fix for iTween errors. Could become a Core patch or stay standalone; no settings.
