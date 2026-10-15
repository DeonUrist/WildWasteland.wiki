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

Experimental vanilla runtime, PlayMaker, game-logic, rendering and world optimizations share the WW scheduler. The F3 Performance page offers the enable switch, Vanilla/Low/Balanced/Max presets and frame-time information, ending with Reset counters / Write census file. From RC24, all individual modes, feature statistics, shadow diagnostics and tuning overrides are in Developer, which requires Enable Debug in F6 and Developer mode in F3 Debug. Balanced is the fresh default; retain existing choices.

Vehicle construction is paced through the shared build queue and NPC rig attachment is queued. Native Unity work can still cause indivisible spikes. No general performance gain or completed gameplay verification is claimed. Compare the same save and situation with features off before accepting an optimization; use Shadow only where offered.

## Verification

Denis performs normal startup, save/load, gameplay, rendering and frame-time comparisons. Some runtime hooks have targeted copied-save evidence recorded in the source repository's `notes/perf-handover.md`; this does not verify unrelated visual or gameplay behavior. See [[Performance]] for the measurement procedure. Status remains Testing.
