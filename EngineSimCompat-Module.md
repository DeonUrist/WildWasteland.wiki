# Engine Sim compatibility

| Field | Value |
|---|---|
| Module | EngineSimCompat |
| Framework | - |
| Status | Testing |
| F6 toggle | - (module switch in F3 Modules) |
| F7 tools | Modules → Engine Sim compatibility; Performance |
| Source | Optional Engine Sim 1.7.0 bridge (12d196d) |
| Since | 0.1.13 |

Feature: [Optional Engine Sim bridge](Engine-Sim-Compatibility).

Install [Engine Sim 1.7.0](https://github.com/Wad67/Apocalypter-enginesim/releases/tag/v1.7.0) separately with its native library and impulse responses. WW schedules its manager callbacks and caches engine/listener discovery. The original mod retains simulation/audio threads, engine selection, settings, native vehicle physics, and config/data ownership. The WW archive does not include Engine Sim. Without it, the bridge remains idle.

With Engine Sim's experimental simulated drivetrain enabled, the existing Ignition action supports short click to toggle the key and hold beyond 0.25 s to crank. Original dashboard mouse use remains available. The existing vehicle hints and CleanHUD engine-status icon follow coupled engine state; no new instrument panel is added. Patrol/merchant startup, restart and stop requests go through the simulated key and starter.

`[EngineSimCompat] Enabled=true` is the only new entry in WW's settings.cfg. Disable it in Modules to restore standalone callbacks. Other Engine Sim settings stay in its own Apocasetter page and cfg files. No save keys/formats change.

Performance jobs: Engine Sim frame, Engine Sim physics, Engine Sim world cache. Scene-boundary seeds include inactive sounds. Vehicle/sound enable events update the registry, with vehicle subtree discovery in 500 microsecond slices and destroyed-entry pruning twice a second. Native worker CPU and unchanged source first-use operations are outside the slice budget; no measured speedup is claimed. Engine Sim VerboseLog also triggers a full FSM dump 20 s after scene load, so leave it off for timing comparisons.

Verify audio with the experimental drivetrain off, then test primary/alternate ignition bindings, mouse, pause/focus, cold start/stall, vehicle/exhaust swaps, crew startup/stopping, save/load, range changes and module off/on with it enabled. Expect `Engine Sim 1.7.0 scheduled; 500 us world cache, player/crew ignition bridge ready` in the WW log and the source `Simulating ...` lines, with no failed hooks or disabled jobs. Runtime/performance validation remains with Denis. Detailed steps are in the repository's notes/compat-EngineSim.md.
