# Apocatalker content compatibility

| Field | Value |
|---|---|
| Module | QuestsCompat |
| Framework | - |
| Status | Testing |
| F6 toggle | [QuestsCompat] Enabled |
| F7 tools | Quests & hiring; Modules; Performance |
| Source | Apocatalker 2.0.0; optional external DLL |
| Since | 0.1.7; native cutover 2026-10-18 |

Schedules optional Apocatalker callbacks through WW and retains its modal/cursor and managed callback lifetime. Keep Talk installed separately if its original stories/chatter are wanted. Native [Quests & hiring](Quests-Module) works without Talk or this scheduling adapter.

The stable QuestsCompat identity preserves the existing enable preference. Native quest Open/Close callbacks belong to Quests independently. Talk settings, story flags and shared/manual profiles remain original; they are not automatically separated by save slot. See [Optional Talk content](Quests-Compatibility).
