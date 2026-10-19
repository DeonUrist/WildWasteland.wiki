# CleanHUD Map

| Field | Value |
|---|---|
| Module | CleanHUD |
| Framework | Map |
| Status | Testing |
| F6 toggle | - |
| F7 tools | Game → HUD → Map; Fog of war; Map markers; World traffic markers; Map Routes |
| Source | WW map overlay; Immersive Map 1.12.0 exploration format |
| Since | 0.1.19 |

## What it does

Adds CleanHUD framing and a glyph hint to the native debug map, plus saved fog of war. Travel reveals terrain even with fog hidden; explored areas survive toggles and save/load. Unexplored location symbols are hidden, while quest flags remain visible.

Map markers, World traffic markers and Map Routes independently offer Off / Ambiguous / On. From 0.1.26 RC23, fresh settings use Map markers Ambiguous, World traffic markers Ambiguous and Map Routes Off. Location ambiguity no longer controls traffic ambiguity. Locations gain real icons/colors within 100 horizontal metres or when observed through binoculars; discoveries are shared with the compass and saved. Binocular-identified patrols/travelers gain real moving map names/colors for their current group lifetime. Cleared red scrapyards become white. Existing settings migrate.

## Settings

F3 Settings → Game → HUD exposes Map, Fog of war, Map markers, World traffic markers and Map Routes. Additional `CleanHUD / Map` entries in settings.cfg are FogRevealRadius (base 500 m), FogEdgeFade (200 m) and FogOpacity (1); FogOfWar defaults true. RC23 reveals twice the base radius, normally 1 km. Binoculars extend the viewed cone to 2x normal range (2 km); the scoped sniper extends fog only to 1.5x (1.5 km), without names or identification. See [[Binocular-Exploration]]. Relevant settings import from Immersive Map where applicable.

RC23 migrates the old TrafficMarkers boolean to `TrafficMarkersMode` with independent detail. Mouse wheel zooms the map up to 1.5x and resets on close; weapon/body/binocular wheel zoom stands down while the map is open. The green player chevron is 18x21 HUD units with a 22x25 outline, above routes and marker icons.

Editable map/compass artwork lives in `plugins/WildWasteland/CleanHUD/Icons/`: building.png for Building_*, other.png for unclassified POIs, plus camp.png, cave.png, wreck.png and unknown.png. diamond.png remains the generic compass API fallback; player.png is the player chevron. Use transparent white PNGs, preserve customized files on updates and restart after replacing them. Higher-resolution images retain their UI draw size.

## Saves and compatibility

Exploration saves to `config/WildWasteland/CleanHUD/Saves/<slot>.fog.bin`. If absent, matching `config/ImmersiveMap/slots/<slot>_seed<N>.bin` exploration imports once. With standalone Immersive Map loaded, WW fog waits for the replacement restart; Apocasetter queues the standalone for disable when available. Location discoveries use a separate `<slot>.locations.txt` sidecar with a world-seed header. From 0.1.20 RC17, fog writes immediately at SaveLoadGame wait/SaveGame so save-and-quit cannot drop its pending write; location discovery retains SaveBus.AfterSave. Native game save keys and sidecar formats remain unchanged.

Fog uses a world-anchored Alpha8 window with chunk copies, rather than rebuilding the full exploration texture. Uploads are limited to four per second while the map is open. Native location discovery uses the existing sliced scene traversal.

## High-ground scouting (0.1.34 RC31, Testing)

Height above surrounding terrain extends exploration by up to 3x, with base radial fog reveal capped at 4 km before optic cone bonuses. Location and traffic compass range grows from 1 km to up to 3 km. Visible locations and live groups are identified only in view with an unobstructed sight line; normal close visits and binocular identification remain available. Test a summit, flat ground and targets behind ridges, then save/load to check exploration and location discoveries persist.

With optional Vistas installed, its region and nearby landmark notifications use CleanHUD banners. WW handles high-ground scouting and, while WW Weather is enabled, sandstorms; Vistas' other weather remains available. Its debug overlay starts hidden. Vistas remains a separate installation.

## Verification

Version1.0.1 corrects the accidentally captured transparent fog default to opacity1.0. Unexplored terrain is fully hidden, with the same soft edge and exploration state. An existing saved opacity exactly0.463468 upgrades to1.0; other custom values remain. Check unexplored/explored boundaries and save/reload. No new setting or exploration format; status remains Testing.

From 0.1.20 RC17, traffic routes are clipped to explored terrain in 50 m pieces, and route labels, merchants and battle skulls in fog are skipped. Fog off or CleanHUD absent restores the usual overlay. Test explored/unexplored boundaries and the fog switch, then explore further, save-and-quit and reload: the new exploration should remain. Logs include `Fog of war saved:` before leaving gameplay and `Fog of war loaded from` on reload. [RC17 test steps](https://github.com/DeonUrist/WildWasteland/blob/v0.1.20/notes/release-0.1.20-RC17.md). Status remains Testing.

Travel, toggle fog off/back on, save/reload and cross terrain/floating-origin boundaries. Confirm explored areas remain revealed and quest flags stay visible. Approach locations, change marker modes and clear a scrapyard; map and compass must agree. Verify another slot/new world does not inherit discoveries. [RC16 test steps](https://github.com/DeonUrist/WildWasteland/blob/v0.1.19/notes/release-0.1.19-RC16.md). In-game and performance verification remain pending.
