# CleanHUD Message Log

| Field | Value |
|---|---|
| Module | CleanHUD |
| Framework | MessageLog |
| Status | Testing |
| F6 toggle | - |
| F7 tools | Game → HUD → Clean HUD |
| Source | CleanHUD 1.5.1 / 119a2f8 (MessageLog.cs, Hud.cs) |
| Since | 0.1.4 |

## What it does

Shows timed messages such as Ammo Full, Armor Full, codex unlocks and Saving game in a top-left log. Repeated messages count up. The oldest line fades every three seconds, with up to eight visible lines. Interaction prompts remain native.

## Notes

Automatic while Clean HUD is enabled/visible. Uses the module-owned UiTextSetText postfix, cached timed-state classification and pooled line graphics. Edit the log group in the new layout.json to move it. Verify full-ammo/armor messages, codex unlocks and save notifications; module off restores native message text.

From 0.1.8 RC5, Apocalypter Quests 1.8.0 notifications such as NEW QUEST use this same message log. Messages received during dialogue appear when the HUD becomes visible again. Disabling CleanHUD restores the original quest popups. Test quest acceptance, completion and failure for one styled message without a centered duplicate.
Active quest objectives use a separate persistent tracker in the top right, below the compass regardless of Insanity visibility, with matching font/shadows and colored bars matching each quest's map/compass flag and one wrapped row per quest. This remains visible until quest progress changes or the quest ends; the message log is reserved for transient notifications.

From 0.1.36 RC33, quests and hiring are native to WW; standalone Quests must be disabled. With optional World Amp installed, the message log also announces OVERHEATING, POWER CUT and ENGINE SEIZED, LET IT COOL once per condition/active engine. Temperature remains on the vehicle gauges. Cooling rearms the notices; Clean HUD off restores World Amp's original numeric display. Its simulation/config remain unchanged. Test heating, seizure, cooling and switching cars; status remains Testing.
