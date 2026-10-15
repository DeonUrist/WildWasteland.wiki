# Optional Engine Sim bridge

| Field | Value |
|---|---|
| Module | EngineSimCompat |
| Framework | Compatibility |
| Status | Testing |
| F6 toggle | - (module switch in F3 Modules) |
| F7 tools | Modules → Engine Sim compatibility; Performance |
| Source | Engine Sim 1.7.0 (12d196d), installed separately |
| Since | 0.1.13 |

Engine Sim is entirely optional. Without it, Wild Wasteland works normally and this bridge remains idle. When Engine Sim 1.7.0 is installed, WW schedules its manager, caches discovery, and connects player/crew ignition to its simulated drivetrain. Native simulation/audio threads and vehicle-part physics keep their source timing; the original settings remain authoritative. The WW download does not contain Engine Sim.

Existing vehicle hints and CleanHUD's engine-status icon are reused. Short click toggles the key, hold beyond 0.25 s cranks, and releasing ends cranking. Dashboard mouse use remains. No separate instrument panel or save format is added.

See [Engine Sim compatibility](EngineSimCompat-Module) for installation, module fallback, performance limits, expected log lines and in-game checks. Runtime/performance verification remains with Denis; #127 stays Testing.

The [0.1.24 RC21 release](https://github.com/DeonUrist/WildWasteland/releases/tag/v0.1.24) rebuilds the committed 1.7.0 bridge with the current CleanHUD assets and features. No new bridge settings or behavior changes are introduced in RC21; status remains Testing. [Release checks](https://github.com/DeonUrist/WildWasteland/blob/v0.1.24/notes/release-0.1.24-RC21.md).
