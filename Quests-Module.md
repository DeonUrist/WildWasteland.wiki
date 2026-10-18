# Quests & hiring

| Field | Value |
|---|---|
| Module | Quests |
| Framework | - |
| Status | Testing |
| F6 toggle | [Quests] Enabled |
| F7 tools | Quests & hiring; Modules; Performance |
| Source | Apocalypter Quests 1.8.2 supplied source |
| Since | 0.1.36 RC33 |

Native Apocalypter Quests 1.8.2: authored/generated jobs, deliveries, factions/reputation, takeovers, voices and hired followers. Standalone Quests must be disabled; Apocatalker is optional content.

See [Native quests and followers](Native-Quests-And-Followers). Player settings and J/F/Delete bindings live in WW settings.cfg, tuning in tools.cfg. Missing entries migrate from the original cfg; existing WW values win. Custom text and voices import only missing files into plugins/WildWasteland/Quests before embedded defaults. Voices credit LostSilver666 and Soldier96.

Core Services.Quests/QuestUi provide typed presentation; Services.Npc, Animation, FollowerVehicles, Camps, Map and Compass provide integration. ES3 ApocalypterQuests/AQ1 and old fallback backups/crew-history paths remain intact. No standalone DLL dependency. Gameplay/performance acceptance remains pending.
