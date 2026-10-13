# War Rig Storm Shelter

| Field | Value |
|---|---|
| Module | Patrols |
| Framework | WarRig |
| Status | Testing |
| F6 toggle | - |
| F7 tools | Patrols & vehicles → War Rig |
| Source | War Rig 1.1.3 (NativeStormProtection.cs, DustStormBridge.cs) |
| Since | 0.1.0 |

## What it does
Inside the tank you are sheltered from the game's sandstorms: no storm damage, tornado suction, radial force or dust on the screen. With the DustStorms mod installed, the tank is a full shelter (safe sleep) there too.

## How to use
Climb into the tank.

## Settings
| Where | Setting | Default | Meaning |
|---|---|---|---|
| - | `(none)` | - | Always on while a War Rig is loaded. |

## Notes
The storm hooks (SendEvent, SetFsmFloat via Core dispatchers; Explosion, Tornado, PlayMakerFSM.OnEnable as module patches) return at once while no War Rig is loaded.
