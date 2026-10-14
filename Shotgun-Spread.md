# Shotgun Spread

| Field | Value |
|---|---|
| Module | Guns |
| Framework | Tracers |
| Status | Testing |
| F6 toggle | `[Guns] Projectiles` |
| F7 tools | Weapons & HUD → Tracers & projectiles |
| Source | Wild Wasteland 0.1.3 (Tracers.cs) |
| Since | 0.1.3 |

## What it does
Shotgun pellets use a circular spread. Separate player and NPC accuracy settings control whether pellets favour the centre or the rim; full spread remains possible at every setting.

## How to use
Automatic while Guns projectiles are enabled. Change the accuracy values in F7 to adjust the distribution.

## Settings
| Where | Setting | Default | Meaning |
|---|---|---|---|
| F7 | `[Guns / Ballistics] PlayerAccuracy` | 100 | Player pellet distribution: 0 favours the rim, 50 is uniform over the circle, 100 favours the centre. |
| F7 | `[Guns / Ballistics] NpcAccuracy` | 50 | NPC pellet distribution, with the same scale. |
