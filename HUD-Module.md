# Combat HUD (module HUD)

| Field | Value |
|---|---|
| Module | HUD |
| Framework | - |
| Status | Testing |
| F6 toggle | `[HUD] Enabled` |
| F7 tools | Weapons & HUD → HUD |
| Source | Gunplay HUD 1.2.2 |
| Since | 0.1.0 |

## What it does
Combat feedback on screen: a choice of weapon crosshair, an on/off selection dot, a hit marker, damage numbers (floating or as a list) and a headshot sound. It replaces the standalone **Gunplay HUD** mod (`com.denis.apocalypter.gunplayhud`); remove `BepInEx\plugins\GunplayHUD\` or the module stays off and says so in the log and on the F7 Modules page.

Hits come from the **Guns** module when its projectiles are on (it reports every hit itself), otherwise from the game's own hits (the HUD watches the vanilla damage write). Never both, so a shot is never counted twice.

## Features
| Page | Framework | F6 toggle |
|---|---|---|
| [Crosshair Styles](Crosshair-Styles) | Crosshair | `[HUD] Crosshair` |
| [Selection Dot](Selection-Dot) | Crosshair | `[HUD] SelectionDot` |
| [Hit Marker](Hit-Marker) | HitFeedback | `[HUD] HitMarker` |
| [Damage Numbers](Damage-Numbers) | HitFeedback | `[HUD] FloatingDamage` |
| [Headshot Sound](Headshot-Sound) | HitFeedback | `[HUD] HeadshotSound` |
| [HUD Tools](HUD-Tools) | - | (F7 page) |

## Frameworks (source folders)
| Framework | Folder | What is in it | Pages |
|---|---|---|---|
| Crosshair | `src/Modules/HUD/Crosshair/` | Crosshair style and selection dot on the game's own UI objects, old-setting migration | [Crosshair Styles](Crosshair-Styles), [Selection Dot](Selection-Dot) |
| HitFeedback | `src/Modules/HUD/HitFeedback/` | Hit marker, damage numbers / list, headshot sound, the vanilla damage observer | [Hit Marker](Hit-Marker), [Damage Numbers](Damage-Numbers), [Headshot Sound](Headshot-Sound) |
| - | `HudModule.cs` | The F7 page and the `Services.Hud` adapter | [HUD Tools](HUD-Tools) |

Jobs: `HUD.Crosshair` (0.25 s), `HUD.Hit feedback flush` (LateUpdate), `HUD.Hit feedback draw` (Gui). Shared hook: SetFsmFloat.OnEnter prefix (observe only).

## F6 section `[HUD]`
| Setting | Default | Meaning |
|---|---|---|
| `Enabled` | true | Whole module (crosshair features included). Off at runtime restores the vanilla crosshair. |
| `Crosshair` | 1 | 0 none, 1 vanilla, 2 two lines, 3 dot. |
| `SelectionDot` | true | Show the unarmed selection dot. |
| `HitFeedback` | true | Master switch for hit marker, damage numbers and headshot sound (old `EnableHudEffects`). |
| `HitMarker` | true | Diagonal cross on a creature hit. |
| `FloatingDamage` | 2 | 0 off, 1 list top right, 2 floating numbers. |
| `HeadshotSound` | true | Sound on your headshots. |
| `HeadshotVolume` | 100 | Headshot sound volume, %. |

## F7
Weapons & HUD → **HUD**: status, test buttons and the technical settings (`[HUD / Hit feedback]`, `[HUD / Crosshair]`, `[HUD / Headshot sound]` in tools.cfg). See [HUD Tools](HUD-Tools).

## Services
Provides `Services.Hud` (`IHitFeedback`, ex `GunplayHUD.Api`): `PlayerHit`, `PartHit`, `Enabled`, `ExternalReporter`. The Guns module calls it and sets `ExternalReporter` while its projectiles are on.

## Files
- `BepInEx\plugins\WildWasteland\HUD\Sounds\headshot.mp3` (needed for the headshot sound; the old `plugins\GunplayHUD\Sounds\` copy is used if the new one is missing).
- `BepInEx\plugins\WildWasteland\HUD\Textures\crosshair_lines.png`, `crosshair_dot.png` (optional: copies are built into the DLL; a file here replaces them).

## Migration
On the first Wild Wasteland start the settings of `com.denis.apocalypter.gunplayhud.cfg` are copied (or, without that file, the same keys from Apocaraider's cfg). The retired `TurnOffCrosshair = true` becomes `Crosshair = 0` and `SelectionDot = false` unless those keys were already set. Old files are never changed.
