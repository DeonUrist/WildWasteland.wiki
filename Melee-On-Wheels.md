# Melee On Wheels

| Field | Value |
|---|---|
| Module | Guns |
| Framework | Tracers |
| Status | Testing |
| F6 toggle | `[Guns] MeleeOnWheels` |
| F7 tools | Weapons & HUD → Tracers & projectiles |
| Source | Gunplay 1.3.0 (Tracers.cs: AfterSetFsmFloat, SwingAtFittedWheels, CheckMeleeWheels) |
| Since | 0.1.0 |

## What it does
Your melee weapons (knife, shiv, machete, wrench, fists...) take `WheelDamageMultiplier` times more condition off wheels and tyres, and show the blue part-hit number. Wheels still fitted to a car are hit too: the game's own swing passes through their trigger collider, so a second cast during the swing finds them (once per swing). A wheel slashed to 0 condition pops off when `WheelPopOff` is on.

## How to use
Swing at a wheel.

## Settings
| Where | Setting | Default | Meaning |
|---|---|---|---|
| F6 | `[Guns] MeleeOnWheels` | true | Off = the game's own melee damage on wheels; the Patrols module's simpler fitted-wheel melee takes over. |
| F6 | `[Guns / Projectiles] WheelPopOff` | true | Wheels at 0 pop off. |
| F7 | `[Guns / Ballistics] WheelDamageMultiplier` | 5 | Wheel damage factor (bullets and melee). |

## Notes
Works without `[Guns] Projectiles`. While on, `Services.Guns.HandlesFittedWheelMelee` is true so Patrols does not hit the same wheel twice (replaces Gunplay's Harmony patch on Apocapatrol). The swing scan only casts during a melee swing; the weapon's FSM lookups are cached.
