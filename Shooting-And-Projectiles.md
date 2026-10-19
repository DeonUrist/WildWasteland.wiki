# Shooting, range and projectiles

Shots travel from the weapon through the world. Bullets and crossbow bolts take time to reach a target, so moving targets require a lead. NPC gunmen also estimate movement, with varying accuracy rather than a perfect prediction.

## What changes in a fight

- Shots hit obstacles and can damage vehicle parts. A visible tracer shows bullet flight when tracers are enabled; crossbow bolts remain visible.
- Damage is strongest at closer range and falls toward zero at the weapon's maximum range. Different gun types have different effective ranges.
- Headshots receive a damage bonus. The supplied 1.0 setting is **1.5×** with this projectile feature enabled.
- Shotguns fire multiple pellets in a circular spread. More pellets on the target means more total damage.
- Third-person shots leave the visible weapon, so a wall beside your shoulder can block a shot even when the camera can see past it.

Crossbow bolts remain visible when they land. Bolts stuck in a human carry over to the corpse. The loaded bolt on your carried crossbow reflects whether it has ammunition.

## Cover and monster attacks

Walls, terrain, objects and vehicles also stop supported monster projectiles. Vehicle glass, grilles and some panels can let a projectile through; solid heavy parts provide different protection. See [Damaging vehicles](Melee-And-Vehicle-Damage).

Gunplay, tracers, damage and range tuning can be changed independently in the advanced weapon settings. Turning a feature off changes the associated combat rules, so do not assume an older saved settings file matches the supplied defaults.
