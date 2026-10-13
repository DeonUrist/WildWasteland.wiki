# Architecture Overview

For Denis and for AI sessions working on the code. The repo's `AGENTS.md` is the binding rule set; this page is the map.

## One plugin, five modules, one Core

```
WildWasteland.dll  (GUID com.denis.apocalypter.wildwasteland, 0.1.0)
  Plugin (BaseUnityPlugin)  - Awake only: config, modules, runner, patches, summary
  Core/                     - everything shared (namespace WildWasteland.Core)
    ModuleHost    lifecycle, conflict check, runtime on/off, error isolation, startup summary
    ModuleBase    the contract every module implements
    Scheduler     the only update loop (jobs with phases, timing, per-job error isolation)
    Runner        the hidden GameObject with Early / normal / Late MonoBehaviours
    Hooks         shared Harmony dispatchers (one patch per target, modules subscribe)
    Patches       the only code that creates Harmony instances (one id per module)
    Services      cross-module interfaces + events
    GameRefs      cached Player / camera / FSMs / lists; InGame / InPlay
    SaveBus       watches the game's SaveLoadGame FSM, raises save / load / world-ready
    SaveTypes     maps old saved component type names to the new namespaces
    Origin        floating-origin tracking -> OnOriginShift
    Hotkeys       all top-level hotkeys ([Keys] in F6), conflict check
    ModuleConfig  F6 (main cfg) vs F7 (tools.cfg) binding + first-run migration
    Assets, Log, ApocasetterBridge
    UI/           ToolWindow (F7), ToolPage / ConfigPage / ActionPage, CorePages, EditorSession, Skin, Ledger
  Modules/PlayerBody/   ex Apocaplayer 2.3.9 (+ Apocaclimber)    namespace WildWasteland.Modules.PlayerBody
  Modules/NPC/          ex NPC Overhaul 1.9.15                   WildWasteland.Modules.NPC
  Modules/Guns/         ex Gunplay 1.3.0 (+ Apocaunloader)       WildWasteland.Modules.Guns
  Modules/HUD/          ex Gunplay HUD 1.2.2                     WildWasteland.Modules.HUD
  Modules/Patrols/      ex Apocapatrol 2.14.4 + War Rig 1.1.3    WildWasteland.Modules.Patrols (+ .Motorcycles, .WarRig)
```

Inside a module the subfolders are its **frameworks** (NPC: Detection, Navigation, Brain, Animals, Hazards, Debug; Patrols: Spawning, Vehicles, Crews, Traffic, Merchants, Editor, Persistence, WarRig; ...). Folders do not change the namespace. Every class keeps the name and nesting it had in the source mod (saves store component type names).

## Startup

`Plugin.Awake` -> `Assets.Init`, `Skin.Init`, first-run flags (does the main cfg / tools.cfg exist?) -> Core entries (`[General] Apocasetter`, `[Keys] Tool window`) -> `RegisterModules()` in init order PlayerBody, NPC, Guns, HUD, Patrols (providers before consumers; also the F6 page order) -> `ModuleHost.BindAll` (every module's `BindConfig`, enabled or not; `Enabled` bound first per section) -> `[Debug] VerboseLog`, `[Core] Frame budget` -> `Runner.Ensure` -> the `Core.Frame` job (EditorSession, SaveBus, Hotkeys ticks) -> `SaveTypes.Install` -> `ToolWindow.Init` (Core pages, F7 key) -> `ModuleHost.StartAll`: per module the conflict check (`ConflictsWith` GUIDs in `Chainloader.PluginInfos` -> stays `OffConflict`), `Enabled` (-> `OffByConfig`), else `Init()` -> `Hooks.ApplyUsed()` (patch every dispatcher that got a subscriber) -> `Hotkeys.CheckConflicts()` -> the startup summary.

On every scene load: runner re-created if destroyed, GameRefs / Origin / SaveBus / EditorSession / log rate limits reset, then every running module's `OnSceneLoaded`.

## Runtime

- The three runner MonoBehaviours call `Scheduler.Run(phase)`; the scheduler runs every job of that phase in registration order, times it, isolates its exceptions ([[Scheduler-And-Frame-Budget]]).
- Game events reach modules through the shared Harmony dispatchers ([[Harmony-Hooks]]), through `SaveBus` (save / load / world ready), `Origin` (origin shift) and `Hotkeys`.
- Modules talk to each other only through `Core.Services` ([[Core-Services]]).
- Settings: F6 = player-facing (the plugin's cfg, shown by Apocasetter), F7 = technical (`tools.cfg`, the tool window) ([[Config-And-Tools]]).
- A module can be switched off and on at runtime: `Shutdown()` undoes its game-state changes, Core removes its jobs, hooks, hotkeys and patches (its own Harmony id); `Init()` is re-runnable.
- Error isolation: a job that throws 20 times in 10 s is switched off alone; 40 hook / lifecycle errors in 10 s disable the module (`DisabledAfterErrors`); a failed Init runs Shutdown and can be retried from the toggle.

## Where things are on disk

```
BepInEx\plugins\WildWasteland\WildWasteland.dll, theme\, <Module>\...          assets
BepInEx\config\com.denis.apocalypter.wildwasteland.cfg                        F6
BepInEx\config\WildWasteland\tools.cfg                                        F7
BepInEx\config\WildWasteland\<Module>\...                                     data, sidecars
```

## Documents

- Repo: `AGENTS.md` (rules), `docs/PORTING.md` (how a mod becomes a module - [[Adding-A-Module]]), `docs/modules.md` (modules, services, migrations), `docs/harmony.md` (every patch), `docs/decisions.md`, `docs/perf-log.md`, `verification/README.md`, `docs/WIKI-FORMAT.md`.
- Wiki: this folder; module pages [[PlayerBody-Module]], [[NPC-Module]], [[Guns-Module]], [[HUD-Module]], [[Patrols-Module]]; the generated [[Feature-Status]].
