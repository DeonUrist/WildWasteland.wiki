# Melee On Corpses

| Field | Value |
|---|---|
| Module | Guns |
| Framework | Tracers |
| Status | Testing |
| F6 toggle | `[Guns] Projectiles` |
| F7 tools | Weapons & HUD → Tracers & projectiles (`[Guns / Melee]`) |
| Source | Gunplay 1.3.0 (Tracers.cs: AfterGetLayer, AfterSetAudioClip, StabClip, Wav.cs) |
| Since | 0.1.0 |

## What it does
Hitting a dead body with a melee weapon shows blood instead of the ground's dust. Blades (knife, shiv, machete) stab with a dedicated sound. Bullets in a corpse bleed too, without damage numbers.

## How to use
Automatic.

## Settings
| Where | Setting | Default | Meaning |
|---|---|---|---|
| F6 | `[Guns] Projectiles` | true | Also switches this off. |
| F7 | `[Guns / Melee] StabWeapons` | knife,shiv,machete | Weapon name parts that count as blades. |
| F7 | `[Guns / Melee] StabSound` | Sounds/knifestab.wav | WAV, relative to `plugins\WildWasteland\Guns\`. |

## Notes
The sound file must be installed as `BepInEx\plugins\WildWasteland\Guns\Sounds\knifestab.wav`; the old `plugins\Gunplay\Sounds\knifestab.wav` is used as a fallback. Missing: one warning, the game's knife sound.
