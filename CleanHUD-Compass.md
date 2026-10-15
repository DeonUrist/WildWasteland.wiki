# CleanHUD Compass

| Field | Value |
|---|---|
| Module | CleanHUD |
| Framework | Compass |
| Status | Testing |
| F6 toggle | - |
| F7 tools | Game → HUD → Clean HUD |
| Source | CleanHUD 1.5.1 / 119a2f8 (Hud.cs, Api.cs) |
| Since | 0.1.4 |

## What it does

A scrolling strip compass replaces the native round compass. Layout controls the visible arc, cardinal/eight-point labels, heading caret and off-arc marker visibility. External callers can register transform, world-callback or MapMagic-anchored markers with icons/distances.

## Settings and API

Edit the compass section of `config\WildWasteland\CleanHUD\layout.json`. Public API types are `WildWasteland.Modules.CleanHUD.Api.Compass` and `Marker`, version 1. Class/method names stay the same; the old standalone assembly/namespace is not a shim. Uses Core camera/origin references. Verify heading and anchored markers while driving through an origin shift.

## Vehicle groups and nearby locations (0.1.5 RC2, Testing)

SETTINGS → Game → HUD exposes **Patrols on compass** and **Locations on compass (1 km)** separately (`CleanHUD / HUD` ShowConvoys / ShowLocations in settings.cfg). Each offers Off / Ambiguous / On. From 0.1.14 RC11, ambiguous patrols keep their car icons and all appear white; undiscovered ambiguous locations use white question marks. Both retain distances. From 0.1.19 RC16, fresh settings default to Ambiguous; existing saved choices are preserved.

Vehicle groups use one car icon with distance: merchants yellow, Coyotes green (including Coyote convoys), patrols red, other convoys orange. Groups remain tracked as physical vehicles or virtual world traffic; retired/captured groups are removed, and traffic members are not shown twice. Manual/parked merchants and editor spawn groups are included. This is independent of the debug map.

Locations use the game's native mapIcon parents and distance, within 1 km only. From 0.1.8 RC5, caves have white cave symbols, wrecks have separate white wreck symbols, and camps use red Scrapyard or green Coyote symbols. Discovery shares the existing scene-discovery slice and queues newly applied terrain tiles; no per-frame hierarchy scan. Targets follow terrain streaming and floating-origin shifts. Toggling one category leaves the other and external API markers alone. In-game verification remains pending with Denis.

## Map and compass controls (0.1.8 RC5, Testing)

F3 SETTINGS → Game → HUD places Compass Off/On above Patrols on compass, then Locations on compass, Map Off/On, Map markers Off/Ambiguous/On and Map Routes Off/Ambiguous/On. Compass Off hides the entire strip. Map Off closes and disables the native debug map; On restores the game Map key.

Map markers Off hides symbols, Ambiguous shows white question marks, and On shows distinct symbols/colors. Map icons have no name labels. From 0.1.23 RC20, Map Routes controls only route lines (Off/gray Ambiguous/faction colors On); World traffic markers independently controls moving dots/names, with ambiguity following Map markers. Existing Patrols route choices seed the setting once; native map graphics are restored when CleanHUD is disabled.
From 0.1.11 RC8, all quest phases use flags on the map and compass, including returns. Each quest keeps a stable color matching the small bar beside its tracker row, including after phase changes and save/load.

## Remembered locations (0.1.19 RC16, Testing)

RC20 loads POI artwork from `plugins/WildWasteland/CleanHUD/Icons/`, shared by map and compass: Building_* uses building.png, unclassified locations other.png, and camps/caves/wrecks retain separate files. Replace transparent PNGs and restart; preserve customized files when updating. Generic API markers retain diamond.png as fallback. See [CleanHUD Map](CleanHUD-Map).

Approaching a location within 100 horizontal metres reveals its real symbol/color on both map and compass. Visits are recorded even when markers, ambiguity or fog are off. Switching Off/On/Ambiguous does not forget discoveries, and saving/loading preserves them independently for each slot/world seed. Cleared red scrapyards become white using Patrols' saved cleared state; unloaded/unknown camps are not treated as cleared.

Discovery is stored in `config/WildWasteland/CleanHUD/Saves/<slot>.locations.txt`; no new discovery settings are required. Verify approaching, moving away, display toggles, save/load and cleared scrapyards on both displays. See [CleanHUD Map](CleanHUD-Map) for separate fog exploration and [RC16 test steps](https://github.com/DeonUrist/WildWasteland/blob/v0.1.19/notes/release-0.1.19-RC16.md).
