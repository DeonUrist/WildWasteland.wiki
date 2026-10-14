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
