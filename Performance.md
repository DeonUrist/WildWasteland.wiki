# Performance

Wild Wasteland runs every module's periodic work through one scheduler so the whole mod has one frame budget, and it measures itself. 0.1.0 has **not been measured in the game yet**; the numbers in the repo's `docs/perf-log.md` are to be filled by the first in-game run.

## Settings (RC24)

F3 Performance keeps the optimization module switch, presets and overall measurement preview, including Reset counters / Write census file. Every individual feature mode, shadow result, feature statistic and tuning override below that preview is now in F3 Developer. Enable Debug in F6, then Developer mode at the bottom of F3 Debug to reveal it. Existing saved choices and defaults are preserved.

## The budget

- Managed time of the whole mod: average <= **0.5 ms per frame**, worst frame <= **2 ms**, in every scenario (idle, camp fight, driving across a tile boundary, loading a save, convoy with many vehicles).
- No garbage allocation per frame in steady state.
- After a save load the mod's work is spread over at least 10 frames; no single frame above 8 ms.
- Background work that can be sliced (camp map bakes, scene scans) stops for the frame once `[Core] Frame budget (ms)` (F7 -> Debug & performance -> Core settings, default 2) is used and continues next frame.

## F7 -> Debug & performance -> Performance

What the scheduler measures (a Stopwatch around every job):

- **Frames measured**, **WW average / worst frame (ms)**: the sum of all jobs of a frame.
- **Per module**: average ms per frame and the worst single job call.
- **Jobs**: one row per job (`Module.Name`), with average ms/frame, last call ms, worst call ms, calls, `ERR n` (exceptions so far) and `(off)` when the job was switched off after 20 errors in 10 s.
- **Reset statistics** restarts the counters.

How to read it: the window pauses the game, so the numbers are from before you opened it. Procedure: reach the situation, open F7, Reset statistics, close, play 30 s, reopen, read.

What it does **not** include: the Harmony handler bodies (the shared PlayMaker dispatchers and module patches), per-object components that keep their own Unity loops (raider crews and pilots, suspension tune, War Rig units, the camera cutaway), coroutines and the camera pre-cull callback. Those show up in ModProfiler only.

## ModProfiler

ModProfiler attributes time per DLL: Wild Wasteland is **one row, `WildWasteland.dll`** (runner updates + every coroutine + every patch body). Its F7 default key collides with WW's tool window: set ModProfiler's `ToggleWindow` to another key. A **Focus** capture on any WW method lists every method of the assembly separately, which is how you find a hot handler or component. ModProfiler adds its own prefix + finalizer to every WW patch body, including the hot PlayMaker dispatchers: compare with and without it. The realtime dump (`BepInEx\config\ModProfiler\Realtime\*-live.json`) has main-thread ms/frame, max frame ms and calls.

## What the port already reduced

Compared with the standalone mods (details per module in the repo's `docs/perf-log.md`):
- One cached lookup of the game's well-known objects (Player, camera, game manager, save FSM, item id, object lists) for all modules instead of `GameObject.Find` / `FindObjectsOfType` per module per frame or per spawn; `Camera.main` cached per frame.
- One per-frame read of the save FSM state for all modules (SaveBus) instead of one per mod.
- Shared Harmony dispatchers: a target patched once, handlers start with a static flag / reference compare / length gate before any string work (e.g. the War Rig storm handlers used to string-compare on every SendEvent / SetFsmFloat in the game; Gunplay's clamp prefixes allocated a closure on every IntClamp / FloatClamp call).
- Per-frame allocations removed in the hot paths (equipment inventory bridge compiled once, long-gun bounds cached, vehicle hint strings rebuilt only on change, dog lists reused, per-FSM classification caches in the button and sway hooks).
- Interval jobs instead of every-frame polls (ignition control, crosshair, bosses, pass-through, ambush, Rustliner doorway scan), the NPC overlay only while enabled, the headshot audio with no per-frame work, Gunplay's 5 s assembly scan gone.
- A dispatcher that no running module uses is not patched at all; a module switched off costs nothing.

## Levers if it is still slow

RC19 includes the 2026-10-15 performance pass across all local modules: map-camera/IMGUI gating, fewer compass layout updates, phased NPC work and sliced exit selection, cached navigation/traffic/follower lookups, and fixed-rate projectile simulation. These changes remain Testing; no in-game speedup is claimed. Compare the same camp-fight, driving, loading and convoy scenarios against RC18 using the Performance page and PlayerBody Perf log, including worst job times and GC counts.

- `[NPC / Pathfinding] ScaleWithActors` (think less often in big fights); `[NPC] EnableIdleBehavior` / `SpiderNests` off in crowded places.
- Patrols: lower `Max patrols`, `Max convoys`, `Max cars in event`, `PatrolSizePercent`; `World traffic` off; `Cleanup` on; DebugMap and the AI overlay off (F7).
- `[Guns / Tracers] MaxTracers` (F7), `PlayerGunTracers` off.
- PlayerBody `CameraCulling` off (extra renders), `BodyFirstPerson` off.
- `[Debug] VerboseLog` off (string building in the hot paths is gated by it, but file logging itself costs).

## Reporting

Send the F7 Performance page readings (top jobs, worst frame), the scenario, and a ModProfiler realtime JSON if you have one; the maintainers' procedure and the table to fill are in the repo's `docs/perf-log.md`.
