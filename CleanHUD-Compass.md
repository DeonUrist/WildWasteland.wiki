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
