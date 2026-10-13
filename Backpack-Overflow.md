# Backpack Overflow

| Field | Value |
|---|---|
| Module | Guns |
| Framework | Ammo |
| Status | Testing |
| F6 toggle | `[Guns] BackpackOverflow` |
| F7 tools | Weapons & HUD → Armor & overflow |
| Source | Gunplay 1.3.0 / Apocaunloader 1.3.0 (AmmoMechanics.cs: BackpackOverflow, AmmoBox, OverflowTransfer.cs) |
| Since | 0.1.0 |

## What it does
Switching to a smaller backpack, or taking it off, used to delete the ammo above the new capacity. Now the excess drops in front of you as a save-registered ammo box of that caliber. Taking the backpack off restores the base capacities.

## How to use
Automatic.

## Settings
| Where | Setting | Default | Meaning |
|---|---|---|---|
| F6 | `[Guns] BackpackOverflow` | true | Off = the game deletes the excess. |

## Notes
If a box cannot be spawned (registry not ready) the ammo is kept above capacity and the drop is retried every second. Grenades drop one item each.
