# War Rig

| Field | Value |
|---|---|
| Module | Patrols |
| Framework | WarRig |
| Status | Testing |
| F6 toggle | `[Patrols] War Rig spawns` |
| F7 tools | Patrols & vehicles → War Rig |
| Source | War Rig 1.1.3 (Factory.cs, Glb.cs, Layout.cs, Props.cs, WarRigUnit.cs, WorldSpawning.cs) |
| Since | 0.1.0 |

## What it does
A six-wheel tanker semi-trailer built at runtime from the game's Trailer_Big and the `WarRig.glb` model with convex hull colliders: it hitches only to the Rustchief, has a second parking leg, a furnished interior (18 game props) and a climbable hatch ladder. It spawns as a bare frame in the game's trailer spawners (`WarRigPercent` of the Scrapwagon picks; never in caves or on unsupported ground), appears in Apocaspawner's catalog when that mod is installed, and is the trailer of the Truck War Rig template.

## How to use
Automatic. F7 → War Rig: status, spawn one 14 m ahead, re-apply the layout or rebind the visuals of the nearest rig.

## Settings
| Where | Setting | Default | Meaning |
|---|---|---|---|
| F6 | `[Patrols] War Rig spawns` | true | New natural / catalog spawns; existing rigs unaffected. |
| F6 | `[Patrols / War Rig] WarRigPercent` | 50 | War Rig share of the trailer picks. |

## Notes
Models: `Patrols\WarRig\WarRig.glb` and `WarRig_colliders.glb` (copied from `plugins\WarRig\`; without the collider file boxes are used). Saved rigs keep the ES3 prefab id 735710202610090001 and deterministic local reference ids.

From RC32 (0.1.35), generated War Rig site markers use CleanHUD's diamond picture with map markers On. Ambiguous keeps the question mark; Clean HUD off or missing artwork retains the legacy fallback. Marker positions, detail controls and encounter state are unchanged. Check both marker modes and off/on restoration; status remains Testing.
