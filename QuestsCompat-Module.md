# Talk & Quests compatibility

| Field | Value |
|---|---|
| Module | QuestsCompat |
| Framework | - |
| Status | Testing |
| F6 toggle | - (module switch in F3 Modules) |
| F7 tools | Modules → Talk & Quests compatibility; Performance |
| Source | Optional bridge for Apocatalker 2.0.0 / Apocalypter Quests 1.8.0 |
| Since | 0.1.7 |

Supports the two installed standalone mods with WW scheduling, CleanHUD dialogue and native map/compass markers, plus hired-follower animations, reload holds and passenger combat. Keep both original mods and their complete data folders installed. They are not bundled, ported or replaced. Without them, this module is idle.

See [Quest compatibility](Quests-Compatibility) for installation, saves, fallback behaviour and test steps. All features remain Testing.

`[QuestsCompat] Enabled` defaults true in `BepInEx/config/WildWasteland/settings.cfg`. Original mod settings remain authoritative. Cross-module calls use Core.Services; Patrols owns the legacy type mapping, NPC yields hired-follower steering and animation, and CleanHUD owns its display resources.
