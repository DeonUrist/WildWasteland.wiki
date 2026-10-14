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

SETTINGS → Game → HUD exposes **Convoys on compass** and **Locations on compass (1 km)** separately, both on by default (`CleanHUD / HUD` ShowConvoys / ShowLocations in settings.cfg).

Vehicle groups use one car icon with distance: merchants yellow, Coyotes green (including Coyote convoys), patrols red, other convoys orange. Groups remain tracked as physical vehicles or virtual world traffic; retired/captured groups are removed, and traffic members are not shown twice. Manual/parked merchants and editor spawn groups are included. This is independent of the debug map.

Locations use the game's native mapIcon parents, a camp silhouette and distance, within 1 km only. Discovery shares the existing scene-discovery slice and queues newly applied terrain tiles; no per-frame hierarchy scan. Targets follow terrain streaming and floating-origin shifts. Toggling one category leaves the other and external API markers alone. In-game verification remains pending with Denis.
