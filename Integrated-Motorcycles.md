# Integrated Motorcycles

| Field | Value |
|---|---|
| Module | Patrols |
| Framework | Vehicles |
| Status | Testing |
| F6 toggle | - |
| F7 tools | - |
| Source | Apocapatrol 2.14.4 (Motorcycles/Factory.cs, Motorcycles/MotorcycleBalance.cs, MotorcycleIntegration.cs) |
| Since | 0.1.0 |

## What it does
A real two-wheel motorcycle chassis (derived from the Crossbreed: rear geometry and mounts removed, a balance controller) used by the bike templates. It is an ES3 prefab with the fixed id 735710202610050001, so saved motorcycles load again. When the standalone MotorcycleMod is installed its chassis and save identity are shared (and its rear fender colliders trimmed).

## How to use
Automatic (bike templates).

## Settings
| Where | Setting | Default | Meaning |
|---|---|---|---|
| - | `(none)` | - | Not separable: saved motorcycles need the module running. |

## Notes
The ES3 prefab lookup goes through the shared Core `GetPrefab` dispatcher (keyed by id).
