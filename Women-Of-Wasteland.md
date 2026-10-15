# Women of Wasteland

| Field | Value |
|---|---|
| Module | NPC |
| Framework | Women |
| Status | Testing |
| F6 toggle | - (in-game WW Debug settings only) |
| F7 tools | Debug > NPC AI & navigation > NPC population; Female appearance & voices |
| Source | WomenOfWasteland 1.0.0 / 21d05c6 |
| Since | 0.1.11 |

## What it does
A configurable share of Flexa and Sprokka raiders becomes Gungirl and Shoota, with female models, textures and voices. Native skeletons, equipment, combat and corpse/save identity are preserved. This feature belongs to the NPC module.

## How to use
Open the in-game WW Settings menu, then Debug > NPC AI & navigation > NPC population. EnableFemaleNpc defaults on, FemalePopulation defaults 33%, and FemaleCrew defaults on. These controls are not in Apocasetter/F6. Adjacent Female appearance & voices settings select models, textures, hidden attachments and voice behaviour.

Eligible drivers, passengers and turret gunners use that population chance. Patrol/template editors also offer Gungirl and Shoota explicitly. They retain female identity after bailing out, through driver/passenger save restoration and through traffic virtualization; restored males are not rerolled. This adds no female variants of other NPC types or Coyote crew. See [[Human-Turrets]].

## Files and compatibility
Default models, textures and sounds are embedded and installed only when missing under `plugins/WildWasteland/NPC/Models` and `NPC/Sounds/Gungirl`. Existing WoW settings and custom files migrate where absent; NPC files are never overwritten. Relative custom paths can fall back to the old WoW plugin folder. Restart after model/texture/voice-file changes.

Disable standalone WomenOfWasteland and restart to use the integrated feature. While it is loaded, the built-in female framework stays off and NPC AI keeps running. Disabling new female conversion preserves existing female identities; disabling the NPC module restores native rendering and sound until it is re-enabled.

## Verification
Testing: Windows build only; game checks and profiling are for Denis. Test 100% and 0% selection, explicit female templates, driving/firing, bailout/death, save/load, traffic virtualization, legacy female saves and NPC off/on. Standalone saved cars retain the existing limitation that turret occupants are not reconstructed; traffic records preserve their turrets.
