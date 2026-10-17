# Vehicle Templates

| Field | Value |
|---|---|
| Module | Patrols |
| Framework | Vehicles |
| Status | Testing |
| F6 toggle | - |
| F7 tools | Patrols & vehicles → Patrol editor, Template recorder |
| Source | Apocapatrol 2.14.4 (Templates.cs, CarTemplates.cs, CarTemplateFile.cs, Patrol.cs Build, Cargo.cs, Suspension.cs, TrailerSupport.cs, VehicleRules.cs, VehicleAttachments.cs, ModVehicles.cs) |
| Since | 0.1.0 |

## What it does
Raider vehicles are JSON templates: the game frame, every part hinge by hinge (with offsets), bumper rolls, fuel / oil / water fill, part condition rolls, a lift kit (Part Adjustment's API when installed, else our own geometry with the same centre-of-mass rule), a trailer (Trailer_Small / Big, Scrapwagon, War Rig) with a native hitch and up to 4 trailer turrets, crew (driver, passenger, 3 roof turrets), loot or cargo profile and explode chance. 29 templates ship (bikes, Chariot, Porcupine, PipeRats, Tyrants, Junkers, Vultures, Rustcargo loot trucks, the War rig bus, the Truck War Rig, Coyote PipeRat / Trader). Cargo is placed physically in truck beds; convoys can carry uniform cargo.

## How to use
Edit in F7 → Patrol editor (E on a template); record new ones with the Template recorder. Files: `Patrols\BaseTemplates\` (shipped, rewritten from the DLL when missing; RESET backs them up to `OldTemplatesFolder\`) and `Patrols\PlayerTemplates\` (yours). A star moves a template between the two.

## Settings
| Where | Setting | Default | Meaning |
|---|---|---|---|
| F6 | `[Patrols / Balance] MinPartHealth / MaxPartHealth` | 80 / 100 | Part condition roll, %. |
| F7 | `[Patrols / Loot] MinPartsFill / MaxPartsFill` | 15 / 60 | Tank, oil, water fill, %. |
| F7 | `[Patrols / Combat tuning] SuspensionLiftCenterOfMass` | true | Lower centre of mass on lifted cars. |

## Notes
Templates whose prefab is not loaded (another mod's vehicle) show gray in the editor. Third-party vehicle mods still plug in through the `Factory.Name` / `Factory.Template()` convention; the War Rig and the motorcycle chassis are registered directly.

## Prepared builds and loading (0.1.34 RC31, Testing)

Full car and War Rig builds are prepared during loading and cached for later spawns, including changed templates. Spawning no longer waits through the old per-stage/per-vehicle construction delays. Native Unity activation can still have an indivisible cost; no zero-cost spawning claim is made.

Saved patrols are placed and their AI is prepared before control returns. Loading retains saved missing parts/wheels, damage, crew injuries/deaths, remaining loot and attached/detached trailer state rather than replacing the saved car with a fresh template. Check a damaged patrol and both connected/disconnected War Rig trailers after save/load.

Default Coyote Scout is a Coyote bike; Coyote patrol is two Coyote PipeRats and a bike. Existing custom groups remain editable. Preserve customized templates and PatrolsAndLoot.json when updating.
