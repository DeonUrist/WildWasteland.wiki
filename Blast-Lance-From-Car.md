# Blast Lance From Car

| Field | Value |
|---|---|
| Module | PlayerBody |
| Framework | Body |
| Status | Testing |
| F6 toggle | `[PlayerBody / Vehicles] LanceIgnoresOwnCar` |
| F7 tools | - |
| Source | Apocaplayer 2.3.9 (Projectiles.cs) |
| Since | 0.1.0 |

## What it does
A blast lance thrown from the driver's seat starts inside your own car; without this fix it blew up on the car's body or doors. The lance now ignores your car and you, and only hits the world.

## How to use
Automatic while driving.

## Settings
| Where | Setting | Default | Meaning |
|---|---|---|---|
| F6 | `[PlayerBody / Vehicles] LanceIgnoresOwnCar` | true | The thrown lance ignores your own car's colliders. |
