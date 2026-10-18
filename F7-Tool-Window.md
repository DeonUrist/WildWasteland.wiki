# Internal SETTINGS menu (formerly F7)

Press **F3** by default in RC1. Rebind **In-Game Settings Button** in F6 → Wild Wasteland. The menu pauses the game; Escape or BACK closes it. Changes apply live unless the setting says restart.

| Page | Controls |
|---|---|
| PLAYER | Male/Female body, Full Body, First Person Arms, Climbing, Third Person Camera and Occlusion. |
| WORLD | Enemy Vehicles (Loner / New arrival / Fury road), New POI, storm areas on map, compass marker detail and map fog/markers/traffic/routes. |
| HUD | Crosshair and hit feedback first, then Needs, HP/armor numbers, Insanity, driving HUD choices, vehicle icons, overall Compass/Map display switches and scale. |
| Modules | Every module switch, conflicts/errors, and scheduler performance. |
| Performance | Optimization enable switch, presets, frame-time preview and Reset counters / Write census file. See [[Performance-Module]]. |
| Debug | Requires Enable Debug in F6. Patrol editor access first, then logging, navigation display and switches (Ground recovery first). Clean HUD/Clean menus and Allow stew pot spilling live here. Developer mode is the final checkbox. |
| Developer | Requires both Enable Debug and Developer mode. Individual performance modes, feature statistics, shadow results and tuning overrides, followed by the advanced editors, settings and diagnostics. |

RC24 uses CleanHUD's panel, atlas text throughout, 54-unit rows, right-side toggles, text choices, filled slider bars and the shared eight-color palette. Gold WILD WASTELAND entries above SETTINGS open this menu from title and ESC screens; closing returns to that menu and preserves its pause.

Gameplay settings, module switches and hotkeys live in `BepInEx\config\WildWasteland\settings.cfg`. Technical settings and editor controls live in `tools.cfg`. Debug editor keys act only in their appropriate in-game context after closing SETTINGS. [[Weapon-Pose-Editor]], [[Patrol-Editor]], [[Template-Recorder]], [[Turret-Spot-Editor]], [[Bus-Passenger-Pose-Editor]] and [[Merchant-Item-Placement]] explain their controls.

RC1 defaults enable needs/health numbers, toggled observing and Patrols debug spawn/map controls. Crosshair is Vanilla, Occlusion is off, third-person distances are 3.26 / 5.38 m, and toggle ironsights remains off. Global VerboseLog and Enable Debug stay off. The [complete audit](https://github.com/DeonUrist/WildWasteland/blob/v0.1.4/docs/defaults-rc1.md) lists every default; existing saved values and standalone migration are preserved.

SETTINGS opens automatically after a new game reaches gameplay, never merely from loading a save. All feature statuses remain unchanged until Denis verifies them in game.

RC30 (0.1.33) adds RESET on Game. It restores bound Game, Performance, Debug and Developer config entries, including Enable Debug and the optional ChaseCamera HUD enable switch. Performance and POI masters reset; other module master switches stay intact. Asset/pose files and saves are retained. Callbacks apply live and config writes are batched. Test with settings you intend to reset: the hidden Debug/Developer pages should disappear when Enable Debug returns to false. Performance now displays PERFORMANCE / BALANCED / VISUALS / VANILLA with Vanilla as the fresh default; existing saved choices remain compatible until changed or reset.

From 0.1.15 RC12, logging controls appear once at the top of Debug. They retain their existing config keys, values and behavior; NPC verbose traces also work with general VerboseLog off. ModAPI verbose logging still needs the general switch. This changes their placement, not their logging dependencies.

RC35 (0.1.38, Testing) splits Game into PLAYER, WORLD and HUD as shown above, retaining existing settings and values. Each page has RESET with the existing shared reset scope. Hurricane density, front width and storm depth now appear only under Debug → Weather → Storm tuning, excluded from WORLD and generic Developer listings. No config migration or new entries are needed.
