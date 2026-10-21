# Optional mods and compatibility

Wild Wasteland includes the gameplay described in this guide. The mods below are separate installations that can add their own features; they are not bundled with the 1.0 download.

| Optional mod | What it adds or how it connects |
| --- | --- |
| Apocasetter | Mod management and its F6 Mods menu. Wild Wasteland also has its own F3 window. |
| Engine Sim | Its own engine simulation. Wild Wasteland connects player and crew ignition to it while preserving its settings. |
| ApocaChaseCamera | Its own camera and supported Gear/RPM/Speed readout. When present, the HUD can show the readout in third person only or both views. |
| Apocapocket | Additional item slots, supported by the inventory and visible carried gear. |
| Apocatalker | Additional conversations. Native quests and hiring do not require it. |
| ApocaLanguage | Language selection through the styled menus, when its language button is enabled. |
| Vistas World Amp | Its own world and engine changes, with supported engine warnings and region/landmark banners. Wild Wasteland handles its own high-ground scouting and, while Weather is enabled, sandstorms; Vistas' other weather remains available. From 1.0.6, towns and added POIs leave terrain heights unchanged. Towns use naturally flatter sites without access roads; fewer may fit, and road-dependent town bus/convoy visits are unavailable. Terrain seams and natural-ground placement remain under testing. |
| Dog Companion | A companion dog, with supported dog movement and riding poses. |
| Apocalypter Weapons Pack 1.6.4 | Chainsaw/flamethrower with WW-style icons, first-person weapon shadows and slash contact sound. Burning sends eligible ground enemies to cover; chainsaw kills frighten nearby visible hostile humans. Drawn chainsaw footsteps have triple range. Dismemberment is disabled. |
| BloodFX 0.2.0 | Optional blood effects. With WW Guns active, compatibility resumes its updater after the game destroys the plugin object during loading. Its F8 test action is suppressed at runtime; saved bindings are preserved. Denis confirmed effects work; behavior with every mod combination remains under testing. |
| Apocaspawner | Item and vehicle spawning, including entries for the War Rig and stew pot. Natural spawns work without it. |

## Engine controls with Engine Sim

Use that mod's ignition behavior: a short click operates the key, a hold cranks, and release ends cranking. Dashboard interaction remains available. The standard car's press-by-press ignition sequence should not be assumed to override Engine Sim.

## Avoid overlapping replacements

Disable the standalone plugins listed in [Updating and old saves](Updating-And-Old-Saves). Other AI overhauls may compete for the same enemies; enable only the behavior system you intend to use.

The 1.0 save library replaces standalone Apocasaver. Apocasetter remains supported and has a different purpose.

Compatibility support is specific to the described interactions, rather than a guarantee for every version or mod combination. If an interaction fails, include the optional mod versions when [reporting the problem](Troubleshooting).
