# Projectiles And Tracers

| Field | Value |
|---|---|
| Module | Guns |
| Framework | Tracers |
| Status | Testing |
| F6 toggle | `[Guns] Projectiles` |
| F7 tools | Weapons & HUD → Tracers & projectiles |
| Source | Gunplay 1.3.0 (Tracers.cs: BeforeRayHit, BeforeRaycast, Step, Draw) |
| Since | 0.1.0 |

## What it does
Every gun shot - NPC gunmen, crossbows and your own guns - becomes a real bullet that flies from the muzzle at `BulletSpeed` (bolts at `BoltSpeed`) and hits the first thing in its way. Damage stays full up to half the gun's range and falls to zero at the range. Headshots do `HeadshotMultiplier` x damage (replacing the game's x2). Shotgun blasts fire several pellets. Glowing tracers show bullets in flight; bolts are always drawn. NPC misses now show impact sparks, car metal shows metal sparks. Over `MaxTracers` bullets in flight, extra shots hit instantly so no damage is lost.

## How to use
Automatic.

## Settings
| Where | Setting | Default | Meaning |
|---|---|---|---|
| F6 | `[Guns] Projectiles` | true | Off = the game's instant hits. |
| F6 | `[Guns / Projectiles] BulletSpeed` / `BoltSpeed` | 250 / 60 | m/s. |
| F6 | `[Guns / Projectiles] HeadshotMultiplier` | 1.5 | Head damage factor (yours and theirs). |
| F6 | `[Guns / Projectiles] Tracers` / `PlayerGunTracers` | true / true | Draw NPC / your own tracers. |
| F6 | `[Guns / Ranges] PistolRange` ... `CrossbowRange` | 60/70/120/250/35/90 | Falloff range per gun type, m. |
| F7 | `[Guns / Ballistics] PlayerGuns` | true | Your guns fire projectiles too. |
| F7 | `[Guns / Ballistics] FullDamageUntil` | 50 | % of range with full damage. |
| F7 | `[Guns / Ballistics] NpcHitRadius` | 0.05 | NPC bullet thickness, m. |
| F7 | `[Guns / Ballistics] PlayerBodyRadius` / `PlayerHeadRadius` | 0.22 / 0.14 | Your hitbox for NPC bullets, m. |
| F7 | `[Guns / Ballistics] ShotgunPellets` / `ShotgunPelletSpread` / `NpcShotgunDamage` | 3 / 1 / 1.7 | NPC shotgun pellets. |
| F7 | `[Guns / Tracers] TracerColor, Glow, TracerLength, TracerWidth, BoltColor, BoltLength, BoltWidth` | | Look of tracers and bolts. |
| F7 | `[Guns / Tracers] MaxTracers` | 300 | Bullets in flight cap. |
| F7 | `[Guns / Tracers] ImpactEffects`, `MetalSparks`, `MetalSparksScale` | true, true, 0.25 | Impact effects. |

## Notes
RC27 (0.1.30): player crossbow projectiles deal 50 before falloff (native 20 x 2.5). Apocaspawner's Damage stat and native pickup/shop descriptions now show 50 while WW player projectiles are enabled, and native 20 when disabled. No new settings or save changes. Display verification remains Testing.

All tracers are one mesh (one draw call). Each bullet costs one short raycast per frame. With the NPC module on, NPCs hear shots and react to hits through `Services.Npc`; with the HUD module on, your hits show numbers through `Services.Hud`. Bullets in flight follow the floating-origin shift.
