# CleanHUD Map

| Field | Value |
|---|---|
| Module | CleanHUD |
| Framework | Map |
| Status | Testing |
| F6 toggle | - |
| F7 tools | Game → HUD → Map; Fog of war; Map markers; Map Routes |
| Source | WW map overlay; Immersive Map 1.12.0 exploration format |
| Since | 0.1.19 |

## What it does

Adds CleanHUD framing and a glyph hint to the native debug map, plus saved fog of war. Travel reveals terrain even with fog hidden; explored areas survive toggles and save/load. Unexplored location symbols are hidden, while quest flags remain visible.

Map markers and routes offer Off / Ambiguous / On, defaulting to Ambiguous for fresh settings. Location symbols switch from question marks to their real icon/color when approached within 100 horizontal metres, sharing discovery with the compass. Cleared red scrapyards become white. Existing settings are preserved.

## Settings

F3 Settings → Game → HUD exposes Map, Fog of war, Map markers and Map Routes. The additional `CleanHUD / Map` entries in settings.cfg are FogRevealRadius (500 m), FogEdgeFade (200 m) and FogOpacity (1); FogOfWar defaults true. Relevant settings import from Immersive Map where applicable.

## Saves and compatibility

Exploration saves to `config/WildWasteland/CleanHUD/Saves/<slot>.fog.bin`. If absent, matching `config/ImmersiveMap/slots/<slot>_seed<N>.bin` exploration imports once. A loaded standalone Immersive Map disables only WW fog. Location discoveries use a separate `<slot>.locations.txt` sidecar with a world-seed header. From 0.1.20 RC17, fog writes immediately at SaveLoadGame wait/SaveGame so save-and-quit cannot drop its pending write; location discovery retains SaveBus.AfterSave. Native game save keys and sidecar formats remain unchanged.

Fog uses a world-anchored Alpha8 window with chunk copies, rather than rebuilding the full exploration texture. Uploads are limited to four per second while the map is open. Native location discovery uses the existing sliced scene traversal.

## Verification

From 0.1.20 RC17, traffic routes are clipped to explored terrain in 50 m pieces, and route labels, merchants and battle skulls in fog are skipped. Fog off or CleanHUD absent restores the usual overlay. Test explored/unexplored boundaries and the fog switch, then explore further, save-and-quit and reload: the new exploration should remain. Logs include `Fog of war saved:` before leaving gameplay and `Fog of war loaded from` on reload. [RC17 test steps](https://github.com/DeonUrist/WildWasteland/blob/v0.1.20/notes/release-0.1.20-RC17.md). Status remains Testing.

Travel, toggle fog off/back on, save/reload and cross terrain/floating-origin boundaries. Confirm explored areas remain revealed and quest flags stay visible. Approach locations, change marker modes and clear a scrapyard; map and compass must agree. Verify another slot/new world does not inherit discoveries. [RC16 test steps](https://github.com/DeonUrist/WildWasteland/blob/v0.1.19/notes/release-0.1.19-RC16.md). In-game and performance verification remain pending.
