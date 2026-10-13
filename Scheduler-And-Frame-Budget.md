# Scheduler And Frame Budget

`src/Core/Scheduler.cs`, `Runner.cs`. The only update loop of the mod. No module has a MonoBehaviour with `Update` / `LateUpdate` / `FixedUpdate` / `OnGUI` on the runner; the exceptions are per-object components that must live on a game object (raider crews, pilots, riders, suspension, War Rig units, the camera cutaway, step-up contacts) - they gate on their module's `Running` flag and are destroyed or stop on Shutdown.

## The runner

`WildWasteland.Runner` GameObject (`HideAndDontSave` + `DontDestroyOnLoad`), re-created on scene load if the game destroyed it, with three components:

| Component | Execution order | Phases it runs |
|---|---|---|
| `EarlyRunner` | -1000 | `EarlyUpdate` (Update), `EarlyFixedUpdate` (FixedUpdate) |
| `Runner` | default | `Update`, `LateUpdate`, `FixedUpdate`, `Gui` (OnGUI; also draws the F7 window), `OnApplicationQuit` -> `ModuleHost.Quit` |
| `LateRunner` | 20000 | `LateUpdateLast` |

Phases map to the old mods' loops: `EarlyUpdate` = the `[DefaultExecutionOrder(-1000)]` runners (PlayerBody climbing), `LateUpdateLast` = after every game script's LateUpdate, `Gui` = draw jobs (keep `GUI.depth >= 0`; Apocasetter's window owns -1000, F7 draws at -900).

## Jobs

```csharp
Scheduler.EveryFrame(this, "NPC.Brain", Brain.Tick, Phase.Update);
Scheduler.Interval(this, "HUD.Crosshair", 0.25f, Crosshair.Tick);          // unscaled time, random initial phase; job.RunNow() forces the next tick
Scheduler.Interval(this, "NPC.Ambush", 0.5f, Ambush.Tick, Phase.Update, scaledTime: true);   // pauses with the game
Scheduler.Sliced(this, "NPC.Nav.Bake", 1000, Nav.Step);                     // Step() while it returns true, <= 1000 us per frame and within the frame budget
Scheduler.Gui(this, "Patrols.Overlay", Patrol.Gui);
Scheduler.StartCoroutine(routine); Scheduler.StopCoroutine(c);             // on the Core runner
```

- Jobs run in **registration order** within a phase = module init order (PlayerBody, NPC, Guns, HUD, Patrols) and, inside a module, the order its old runner called things. That is how each source mod's internal ordering survived the port.
- `Job.Enabled` can be toggled (the NPC overlay is a Gui job enabled only while `ShowNavigation` is on). `Job.Remove()` removes it; `Scheduler.RemoveAll(module)` is called by Core on Shutdown.
- Names: `<Module>.<Thing>`; the tick is a named method (ModProfiler Focus captures show method names; lambdas would show as `<>c.<Init>b__12_0`).

## Timing

Every job call is wrapped in one shared `Stopwatch`: `Calls`, `LastMs`, `TotalMs`, `MaxMs`, `Exceptions`. `Scheduler.FrameMs` accumulates all jobs of the current frame (reset in `EarlyUpdate`); `AvgFrameMs`, `MaxFrameMs`, `Frames` for the whole mod; `ResetStats()` from the F7 Performance page. Per-module sums are computed by the page from the jobs.

**Budget**: average <= 0.5 ms/frame, worst <= 2 ms (whole mod). `FrameBudgetMs` (`[Core] Frame budget (ms)` in tools.cfg, default 2, range 0.5-8) is the point at which **sliced** jobs stop for the frame: a `Sliced` job's loop breaks when its own microsecond budget is spent or when `FrameMs` would exceed `FrameBudgetMs`. Every-frame and interval jobs are not cut off (they are expected to be cheap).

Not timed by the scheduler: Harmony handler bodies (dispatchers / module patches), per-object MonoBehaviours, coroutines, camera callbacks, `Core.Frame` content beyond its own row. ModProfiler sees all of it as one `WildWasteland.dll` row ([[Performance]]).

## Error isolation

| Where the exception happens | Rule | Effect |
|---|---|---|
| Inside a job (`Tick` / `Step`) | 20 exceptions in 10 s (per job) | That **job** is switched off (`Enabled = false`), logged once: `[<Module>] job 'X' threw 20 times in 10 s - job DISABLED for this session`; "(off)" on the Performance page. The module keeps running. Counted and logged per module (first 5 with stack) but never disables the module. Off -> on of the module registers fresh jobs. |
| Inside a Hooks handler, a hotkey action or a lifecycle hook (`OnSceneLoaded`, `OnWorldReady`, `OnSave*`, `OnLoadBegin`, `OnOriginShift`, `Shutdown`) | 40 in 10 s (per module) | `[<Module>] 40 errors in 10 s - module DISABLED for this session`: `Stop(DisabledAfterErrors)` = Shutdown + Cleanup. Re-enable from F6 / F7 to retry. |
| Inside `Init` | once | `InitFailed`: Shutdown is run (safe after a partial Init), then Cleanup; retry from the Enabled toggle. |

Why two rules: with ~15 every-frame jobs per module, one benign exception in the main menu (before the Player exists) used to disable whole modules within a second; the source mods' runners wrapped each subsystem's tick and went on. Hook handlers run inside the game's FSM loop, where a cascade is dangerous, so they keep the stricter module-level rule.

## Rules for new code

- `EveryFrame` only for what is visibly wrong otherwise (camera, held-item pose, projectiles); interval-gated loops become `Interval`; heavy one-off work (bakes, prefab scans, texture decodes) is `Sliced` (~1 ms/frame) or done at startup.
- Scale think intervals with load (NPCAI precedent: 0.1 s for <= 5 agents, 0.2 s <= 10, 0.3 s <= 20, 0.5 s above).
- No allocations in per-frame paths (reused buffers, caches keyed by instance id swept on scene load, no LINQ / string building / closures capturing locals).
- Shared scans (same raycast / lookup in two modules) move to Core and share the result.
