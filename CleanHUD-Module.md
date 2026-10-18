# Clean HUD & menus

| Field | Value |
|---|---|
| Module | CleanHUD |
| Framework | - |
| Status | Testing |
| F6 toggle | - (module switch in F7 Modules) |
| F7 tools | Game → HUD; Modules → Performance; Debug → Clean HUD & menus |
| Source | CleanHUD 1.5.1 / 119a2f8 |
| Since | 0.1.4 |

## What it does

Replaces the native vitals, weapon/quick-slot display, compass, message text and title/pause menus. Combat HUD remains responsible for crosshairs and hit feedback. Disable standalone CleanHUD through Apocasetter and restart: the built-in module stays off while `com.denis.apocalypter.cleanhud` is loaded.

## Features

| Page | Framework | Control |
|---|---|---|
| [CleanHUD Panels](CleanHUD-Panels) | HUD | F3 Debug → Switches → Clean HUD |
| [CleanHUD Menus](CleanHUD-Menus) | Menu | F3 Debug → Switches → Clean menus |
| [CleanHUD Compass](CleanHUD-Compass) | Compass | Clean HUD |
| [CleanHUD Map](CleanHUD-Map) | Map | Map; Fog of war; Map markers; World traffic markers; Map Routes |
| [Binocular Exploration](Binocular-Exploration) | Map | Binoculars; scoped sniper fog reveal |
| [CleanHUD Message Log](CleanHUD-Message-Log) | MessageLog | Clean HUD |
| [Native quests and followers](Native-Quests-And-Followers) | Native dialogue/journal/map presentation | Clean HUD; Quests |
| [Talk compatibility](Quests-Compatibility) | Optional Talk dialogue bridge | Clean HUD; QuestsCompat |

## Settings and files

From RC23, F3 Game / HUD contains Needs, HP and armor numbers, Insanity, vehicle hints/icons, Gear/RPM/Speed HUD (Off / 3rd person / On), compass/map choices and Scale. Clean HUD/Clean menus switches live in Debug; advanced tools are in Developer when enabled. Module Enabled and job timings are in Modules. Entries live under CleanHUD / HUD, CleanHUD / Menu and CleanHUD / Map in `BepInEx\config\WildWasteland\settings.cfg`. Layout and game-key cache live in `config\WildWasteland\CleanHUD\`. From RC20, editable map/compass and bolt PNGs ship separately in `plugins\WildWasteland\CleanHUD\Icons\`; remaining UI/font assets stay embedded. Preserve customized PNGs on updates. The inventory sheet and bolts balance are documented in [CleanHUD Panels](CleanHUD-Panels).

Missing WW settings copy the standalone choices individually, even when WW is already installed. Layout and game_keys.txt copy only if absent; old files are preserved. Menus retain native SaveSettings.es3, Settings.xml and PlayerPrefs behavior. From 0.1.19 RC16, per-slot fog and location-discovery sidecars live in CleanHUD/Saves; see the Map and Compass pages.

## Performance and lifecycle

Uses the shared runner and scheduler. Scene discovery and modded-icon CPU work use 500 microsecond slices. HUD numbers, paths, slot FSMs and menu objects are cached. There is no main-thread worker join. Module off restores the native graphics/menus and disposes owned UI and unfinished renders. In-game verification and standalone performance comparison remain pending; first-use Unity icon rendering/readback/upload cannot be preempted by slicing.

The public compass API is `WildWasteland.Modules.CleanHUD.Api`; old standalone consumers need migration. There are no cross-module type dependencies or compatibility shim.

From 0.1.6 RC3, an optional reflection bridge supports Apocapocket 2.0.10 logical inventory and native widget lifecycle. It preserves stable slot display during operations/saves and borrows ordinary-item textures without owning them. [CleanHUD Panels](CleanHUD-Panels) documents use and testing; Apocapocket remains separate and compatibility remains Testing.

From 0.1.8 RC5, Game/HUD also exposes Compass, Map, Map markers and Map Routes. New entries are stored in settings.cfg under CleanHUD / HUD and CleanHUD / Map. Cave/wreck/camp symbols are shared between map and compass; map icons have no name labels. Dialogue answers use compact gold text, and optional Quests notifications enter the message log. See the compass and quest compatibility pages for modes and verification.

From 0.1.15 RC12, optional ChaseCamera 0.2.5 speed/RPM/gear instruments follow live driving in first and third person; its camera-only scope/binocular flag no longer hides them until ESC. The source HUD enable/size/height settings still apply, with ChaseCam HUD Off/On at the bottom of F3 Game → HUD. The standalone camera/DLL remains separate. General VerboseLog is now at the top of F3 Debug and emits `ChaseCamera readout state:` diagnostics. Status remains Testing: restart, spawn a car and sit without ESC, then check both views, the HUD toggle and pause/resume.
