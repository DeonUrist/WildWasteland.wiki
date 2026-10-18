# Optional Talk content

| Field | Value |
|---|---|
| Module | QuestsCompat |
| Framework | Compatibility |
| Status | Testing |
| F6 toggle | [QuestsCompat] Enabled |
| F7 tools | Quests & hiring; Modules; Performance |
| Source | Apocatalker 2.0.0 |
| Since | 0.1.7; native cutover 2026-10-18 |

Install Apocatalker separately with its complete content folders to retain its original conversations. Native [Quests & hiring](Quests-Module) adds quest/hire choices and scripted quest actions to that conversation; without Talk, native F interaction is available. Standalone Apocalypter Quests is replaced and must be disabled.

Talk owns its key, pause setting, dialogue content and story profiles. CleanHUD mirrors its original model; disabling Clean HUD restores Talk's source UI. The compatibility switch controls WW scheduling/modal integration; native Quests owns its optional Talk action callbacks. No missing-Talk dependency warning should appear when Talk is absent.

Check a single dialogue, original content, scripted quest give/complete/abandon, flags, choices after reopening, voices and turn-in rewards. Test CleanHUD off/on and compatibility off/on, save/load, Escape/focus loss and input restoration. Restart if comparing original standalone callbacks after the game's native plugin-component destruction. Gameplay/performance remain Testing.
