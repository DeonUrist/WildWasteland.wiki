# Car Explosions And Wrecks

| Field | Value |
|---|---|
| Module | Patrols |
| Framework | Vehicles |
| Status | Testing |
| F6 toggle | `[Patrols] Always explode cars` |
| F7 tools | - |
| Source | Apocapatrol 2.14.4 (Explode.cs) |
| Since | 0.1.0 |

## What it does
When a raider car's driver is dead and every living passenger / turret has left, the car may explode (template `explodeChance`): the game's blast effect, a charred dead chassis, parts popped off with a condition roll (`ExplodedCarPartsPercent` keep their condition), truck wrecks stay lootable. A driver who bails out alive never blows the car; captured cars are protected.

## How to use
Automatic. Per-template chance in the patrol editor.

## Settings
| Where | Setting | Default | Meaning |
|---|---|---|---|
| F6 | `[Patrols] Always explode cars` | false | explodeChance 100 for every template. |
| F6 | `[Patrols / Balance] ExplodedCarPartsPercent` | 20 | Chance per part to stay usable. |

## Notes
Raises `Services.VehicleExploded(car)` (the NPC module reacts).
