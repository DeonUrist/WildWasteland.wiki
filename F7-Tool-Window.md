# Internal SETTINGS menu (formerly F7)

Press **F3** by default in RC1. Rebind **In-Game Settings Button** in F6 → Wild Wasteland. The menu pauses the game; Escape or CLOSE closes it. Changes apply live unless the setting says restart.

| Page | Controls |
|---|---|
| Game → Player | Male/Female body, Full Body, First Person Arms, Climbing, Third Person Camera and Occlusion. |
| Game → World | Enemy Vehicles (Loner / New arrival / Fury road), New POI. |
| Game → HUD | Crosshair and hit feedback first, then Needs, HP/armor numbers, Insanity, driving HUD choices, compass and independent map/traffic/route modes. |
| Modules | Every module switch, conflicts/errors, and scheduler performance. |
| Performance | Separate experimental optimization presets, switches and frame-time diagnostics. See [[Performance-Module]]. |
| Debug | Requires Enable Debug in F6. Patrol editor access first, then logging, navigation display and switches (Ground recovery first). Clean HUD/Clean menus and Allow stew pot spilling live here. Developer mode is the final checkbox. |
| Developer | Requires both Enable Debug and Developer mode. Contains the remaining advanced editors, settings and diagnostics. |

Gameplay settings, module switches and hotkeys live in `BepInEx\config\WildWasteland\settings.cfg`. Technical settings and editor controls live in `tools.cfg`. Debug editor keys act only in their appropriate in-game context after closing SETTINGS. [[Weapon-Pose-Editor]], [[Patrol-Editor]], [[Template-Recorder]], [[Turret-Spot-Editor]], [[Bus-Passenger-Pose-Editor]] and [[Merchant-Item-Placement]] explain their controls.

RC1 defaults enable needs/health numbers, toggled observing and Patrols debug spawn/map controls. Crosshair is Vanilla, Occlusion is off, third-person distances are 3.26 / 5.38 m, and toggle ironsights remains off. Global VerboseLog and Enable Debug stay off. The [complete audit](https://github.com/DeonUrist/WildWasteland/blob/v0.1.4/docs/defaults-rc1.md) lists every default; existing saved values and standalone migration are preserved.

SETTINGS opens automatically after a new game reaches gameplay, never merely from loading a save. All feature statuses remain unchanged until Denis verifies them in game.

From 0.1.15 RC12, logging controls appear once at the top of Debug. They retain their existing config keys, values and behavior; NPC verbose traces also work with general VerboseLog off. ModAPI verbose logging still needs the general switch. This changes their placement, not their logging dependencies.
