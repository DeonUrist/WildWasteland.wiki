# CleanHUD Panels

| Field | Value |
|---|---|
| Module | CleanHUD |
| Framework | HUD |
| Status | Testing |
| F6 toggle | - |
| F7 tools | Game → HUD |
| Source | CleanHUD 1.5.1 / 119a2f8 (Hud.cs, Bindings.cs, Assets.cs) |
| Since | 0.1.4 |

## What it does

Shows HP/armor bottom left, bandage/first-aid/weapon slots bottom centre and current weapon, ammo and grenades bottom right. Weapon silhouettes use embedded images for vanilla items; other items get a cached generated silhouette. Native radiation, crosshair and interaction prompts remain native. Clean menus owns the loading/autosave screen.

## How to use

F7 → Game → HUD → Clean HUD enables the replacement. Needs adds water/food/sleep. HP and armor numbers adds bar values. Insanity appears top right while above zero. Vehicle ignition, handbrake and playing cassette/volume use matching vector icons to its left; hiding Insanity lets them pack against the right edge. Needs and HP/armor numbers are on by default in RC1. Scale ranges from 0.5 to 1.5 and grows each panel away from its screen edge. Switch Clean HUD off to restore native graphics.

Edit `config\WildWasteland\CleanHUD\layout.json` to reposition groups; it reloads within two seconds. Modded-item icons may initially be blank until their queued render finishes. Validate weapon switching/reloads, healing, F9 hide/show and module off/on in game.
