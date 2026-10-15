# Performance Module

| Field | Value |
|---|---|
| Module | Performance |
| Framework | - |
| Status | Testing |
| F6 toggle | `[Performance] Enabled` in settings.cfg |
| F7 tools | Separate F3 Performance page |
| Source | Wild Wasteland 0.1.26, issue 133 |
| Since | 0.1.26 |

## What it does

Experimental vanilla runtime, PlayMaker, game-logic, rendering and world optimizations share the WW scheduler. A separate F3 Performance page offers Vanilla/Low/Balanced/Max presets, individual switches, frame-time information and diagnostics. Balanced is the fresh default; retain existing choices.

Vehicle construction is paced through the shared build queue and NPC rig attachment is queued. Native Unity work can still cause indivisible spikes. No general performance gain or completed gameplay verification is claimed. Compare the same save and situation with features off before accepting an optimization; use Shadow only where offered.

## Verification

Denis performs normal startup, save/load, gameplay, rendering and frame-time comparisons. Some runtime hooks have targeted copied-save evidence recorded in the source repository's `notes/perf-handover.md`; this does not verify unrelated visual or gameplay behavior. See [[Performance]] for the measurement procedure. Status remains Testing.
