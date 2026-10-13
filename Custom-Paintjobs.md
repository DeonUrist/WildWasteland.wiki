# Custom Paintjobs

| Field | Value |
|---|---|
| Module | Patrols |
| Framework | Vehicles |
| Status | Testing |
| F6 toggle | `[Patrols] Custom paintjobs` |
| F7 tools | - |
| Source | Apocapatrol 2.14.4 (Paint.cs) |
| Since | 0.1.0 |

## What it does
Raider cars wear the paint jobs from `Patrols\Textures\` (per body: poloska, tinytyrant, rustcargo, junker, rustliner, piperat, halfbreed ...; faction subfolders `scrapyard` / `coyotes`; truck container sides and insides). The textures are decoded once at game start, not during a spawn.

## How to use
Drop PNGs into `BepInEx\plugins\WildWasteland\Patrols\Textures\` (copied from the old `plugins\Apocapatrol\Textures\` on the first run).

## Settings
| Where | Setting | Default | Meaning |
|---|---|---|---|
| F6 | `[Patrols] Custom paintjobs` | true | Off = the game's own textures for cars spawned from then on (and nothing is preloaded). |

## Notes
Materials named `(Apocapatrol ...)` in old saves are still repaired after load.
