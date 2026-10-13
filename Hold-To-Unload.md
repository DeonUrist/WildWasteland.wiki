# Hold To Unload

| Field | Value |
|---|---|
| Module | Guns |
| Framework | Ammo |
| Status | Testing |
| F6 toggle | `[Guns] Unloading` |
| F7 tools | Weapons & HUD → Ammo & magazines |
| Source | Gunplay 1.3.0 / Apocaunloader 1.3.0 (AmmoMechanics.cs: AmmoRunner, Unloader, GetButtonDown_Patch) |
| Since | 0.1.0 |

## What it does
Hold the Reload button to unload the gun in your hands: the gun plays its own reload animation and the rounds go back into your backpack; what does not fit drops as an ammo box. A short press still reloads (on release).

## How to use
Hold Reload for `HoldSeconds`; tap to reload.

## Settings
| Where | Setting | Default | Meaning |
|---|---|---|---|
| F6 | `[Guns] Unloading` | true | Off = the game's own Reload button. |
| F6 | `[Guns / Ammo] HoldSeconds` | 0.35 | Hold time. |
| F6 | `[Keys] Guns: unload fallback key` | R | Only if the game's Reload input cannot be read. |
| F7 | `[Guns / Ammo] AnimationTimeout` | 4 | Seconds to wait for an animation phase. |

## Notes
While on, the module owns the game's Reload button (the press itself no longer reloads; the release of a short press does). Dropped boxes are registered in the save like any item.
