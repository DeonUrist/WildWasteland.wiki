# Monster Projectiles

| Field | Value |
|---|---|
| Module | Guns |
| Framework | Tracers |
| Status | Testing |
| F6 toggle | `[Guns] MonsterProjectilesHitWalls` |
| F7 tools | Weapons & HUD → Bosses & orbs |
| Source | Gunplay 1.3.0 (Orbs.cs) |
| Since | 0.1.0 |

## What it does
Projectiles of monsters without guns (Arachnid, Teacher and the like) are stopped by walls, terrain, items and vehicles instead of flying through everything. Car glass, grids, doors and plates let them through as often as a pistol bullet, and car parts take condition damage. Bodies are still hit by the game's own trigger, so damage and effects stay vanilla.

## How to use
Automatic.

## Settings
| Where | Setting | Default | Meaning |
|---|---|---|---|
| F6 | `[Guns] MonsterProjectilesHitWalls` | true | Off = the game's own projectiles. |

## Notes
Needs `[Guns] Projectiles`. Costs one short sphere cast per orb per physics step, nothing when no orb is in flight. Turning the module off lets orbs already in flight continue the vanilla way.
