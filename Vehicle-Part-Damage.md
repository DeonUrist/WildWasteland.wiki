# Vehicle Part Damage

| Field | Value |
|---|---|
| Module | Guns |
| Framework | Tracers |
| Status | Testing |
| F6 toggle | `[Guns / Projectiles] VehicleDamage` |
| F7 tools | Weapons & HUD → Tracers & projectiles |
| Source | Gunplay 1.3.0 (Tracers.cs: HitWorld, Penetrates, PopOff) |
| Since | 0.1.0 |

## What it does
Bullets take condition off the vehicle part they hit: `VehicleDamagePer1` bullet damage = 1 % condition, wheels and tyres `WheelDamageMultiplier` times more. A wheel shot to 0 condition jumps off its car (`WheelPopOff`). Bullets can go through glass and grid windshields, doors, hoods, trunks and bolted metal plates (the chance depends on the gun: rifles and snipers punch through more) and hit whoever is behind with less damage; at most two parts per bullet. Engines, radiators, bumpers, wheels and frames stop every bullet. Loose objects are pushed by hits.

## How to use
Automatic; shoot the wheels to stop a car.

## Settings
| Where | Setting | Default | Meaning |
|---|---|---|---|
| F6 | `[Guns / Projectiles] VehicleDamage` | true | Off = the game's own rule (bullet damage straight off condition). |
| F6 | `[Guns / Projectiles] WheelPopOff` | true | Wheels at 0 condition jump off. |
| F7 | `[Guns / Ballistics] VehicleDamagePer1` | 20 | Bullet damage per 1 % condition. |
| F7 | `[Guns / Ballistics] WheelDamageMultiplier` | 5 | Wheels take this many times more (bullets and melee). |

## Notes
Needs `[Guns] Projectiles`. A popped wheel gets the wrench's detach treatment (layer Item, tag vehPartRemoved); if the game does not free it within 30 frames it is freed by hand. Works with Patrols crews.
