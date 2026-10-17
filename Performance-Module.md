# Performance Module

| Field | Value |
|---|---|
| Module | Performance |
| Framework | - |
| Status | Testing |
| F6 toggle | `[Performance] Enabled` in settings.cfg |
| F7 tools | F3 Performance: presets and measurements; Developer: individual modes, stats and tuning |
| Source | Wild Wasteland 0.1.26, issue 133 |
| Since | 0.1.26 |

## What it does

Experimental vanilla runtime, PlayMaker, game-logic, rendering and world optimizations share the WW scheduler. The F3 Performance page offers the enable switch, PERFORMANCE / BALANCED / VISUALS / VANILLA presets and frame-time information, ending with Reset counters / Write census file. From RC24, all individual modes, feature statistics, shadow diagnostics and tuning overrides are in Developer, which requires Enable Debug in F6 and Developer mode in F3 Debug. From RC30 (0.1.33), Vanilla is the fresh default; existing saved Low/Balanced/Max/Vanilla values remain compatible and retain their choices.

From RC31 (0.1.34), **Performance and jobs** is at the bottom of Performance, below Measurements. It shows WW average/worst frame time, per-module timings, individual job calls/errors and Reset statistics. Modules contains module switches only. Close settings and reopen after playing to read live timings; the settings window pauses the game.

Vanilla disables preset-dependent changes to visuals and simulation, plus CT1 sliced item cleanup, and restores captured settings even when tuning overrides exist. Exact optimizations remain active. F3 Game > RESET also restores the Performance master, preset and tuning defaults. Verify switching away and back restores original settings; no new performance gain is claimed.

Vehicle construction is paced through the shared build queue and NPC rig attachment is queued. Native Unity work can still cause indivisible spikes. No general performance gain or completed gameplay verification is claimed. Compare the same save and situation with features off before accepting an optimization; use Shadow only where offered.

## Verification

RC29 (0.1.32) removes the additional RC3 distance limits from Item, Food and Weapon layers as an authorized mitigation for reported contents of vehicle-mounted boxes disappearing while driving. Original camera distances apply to these layers; car, NPC and hinge limits and static scenery LODs remain. More distant loose items may render, potentially affecting FPS. The cargo cause remains unconfirmed and the mitigation is Testing. Compare the same loaded boxes, route, preset and camera before accepting it. RC29 also resolves the ten reviewed compiler warnings without changing config keys/defaults or save formats.

Denis performs normal startup, save/load, gameplay, rendering and frame-time comparisons. Some runtime hooks have targeted copied-save evidence recorded in the source repository's `notes/perf-handover.md`; this does not verify unrelated visual or gameplay behavior. See [[Performance]] for the measurement procedure. Status remains Testing.
