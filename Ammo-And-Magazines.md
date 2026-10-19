# Ammunition, magazines and unloading

Each physical gun keeps its own loaded rounds and chamber state. Carrying two guns of the same model no longer gives them one shared magazine. Switching slots, dropping a gun and picking it up again preserve the tracked load, which is included in saves.

## Reload or unload

**Tap Reload** to reload on release. **Hold Reload** to unload the gun in your hands; the normal hold threshold is **0.35 seconds**. It plays a reload movement and returns the recovered rounds to your carried ammunition. Ammunition that cannot fit drops into the world as an ammo box.

This makes it possible to recover rounds from a spare weapon before leaving it behind. Check the weapon display after changing guns, because each one may have a different number of loaded rounds.

## Changing backpacks

Removing a backpack or switching to one with less capacity drops excess ammunition instead of silently deleting it. The dropped box belongs to the relevant ammunition type and can be picked up again if you have room. Removing a backpack restores your normal base capacity.

The replacement inventory can also drop a chosen amount of ammunition without emptying the whole reserve. See [Inventory and supplies](Inventory-And-Supplies).

Keep the magazine feature enabled when saving and loading if you want per-gun state to continue. Switching it off returns to the game's shared ammunition behavior; switching it off and back on starts fresh tracking.
