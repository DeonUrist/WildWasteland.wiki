# Stew Pot

| Field | Value |
|---|---|
| Module | Survival |
| Framework | StewPot |
| Status | Testing |
| F6 toggle | `[Survival] Enabled` in settings.cfg |
| F7 tools | Debug → Switches → Survival → Allow stew pot spilling |
| Source | Stew Pot 0.1.1, fd48061 |
| Since | 0.1.26 |

## What it does

A 20-litre pot accepts water and meat, cooks raw nutrition over native fire, removes insanity while boiling and tracks staleness/spoilage. Native rebound Use drinks and Secondary use adds held meat. Filling and drinking remain available with spilling disabled.

## Settings

| Where | Setting | Default | Meaning |
|---|---|---|---|
| F3 Debug → Switches → Survival | Allow stew pot spilling | false | Enables tilt spills and pot-to-pot pouring; turning off stops an active stream. |
| tools.cfg | `[Survival / Model] Scale` | 0.2 | Model size; restart to apply. |
| tools.cfg | Nutrition conversion multiplier | 2 | Cooked nutrition per raw nutrition point. |
| tools.cfg | Cooking rate | 0.25 | Raw nutrition cooked per unpaused second. |
| tools.cfg | Insanity boilaway rate | 0.25 | Insanity removed per unpaused second over fire. |
| tools.cfg | Spoiling rate | 15/5760 | Spoiled nutrition accumulated per unpaused second. |

## Verification

Disable/restart the standalone replacement, spawn through optional Apocaspawner, then fill, drink, add meat, cook, save/reload and toggle Survival. Check no stream/content loss with spilling off, enable pouring, and disable during the stream. Detailed tests are in the source repository's `notes/port-Survival.md`. Status remains Testing.
