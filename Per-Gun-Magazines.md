# Per Gun Magazines

| Field | Value |
|---|---|
| Module | Guns |
| Framework | Ammo |
| Status | Testing |
| F6 toggle | `[Guns] PerGunMagazines` |
| F7 tools | Weapons & HUD → Ammo & magazines |
| Source | Gunplay 1.3.0 / Apocaunloader 1.3.0 (PerGunAmmo.cs, MagazineLedger.cs) |
| Since | 0.1.0 |

## What it does
The game keeps one loaded-rounds count per gun type, so two AKs share one magazine. Here every physical gun item keeps its own magazine and chamber (hammer) state, through weapon switches and pocket swaps, and it is saved with the game.

## How to use
Automatic. The F7 page shows how many guns are tracked and the gun in hand.

## Settings
| Where | Setting | Default | Meaning |
|---|---|---|---|
| F6 | `[Guns] PerGunMagazines` | true | Off = the game's shared count per gun type; magazines are not saved while off. |

## Notes
Version 0.1.3 fixes Folk 17 tracking: the game's `folk17` weapon type is matched to its `folk_17` arm model. Each pistol now uses the existing item ledger, including when dropped and picked up again. In-game verification remains pending.

Save key `Apocaunloader.Magazines` in the game's own save file (same key and format as Apocaunloader/Gunplay, so old saves carry over; saves still load without the mod). The first gun of each type inherits the game's count, later ones start empty. Any corrupt data suspends the feature for the session instead of overwriting the save (shown as FAULTED in F7). Switching the toggle or the module at runtime starts a fresh ledger.
