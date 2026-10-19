# Troubleshooting and reporting a problem

Start by checking the installed version, the affected feature group and any overlapping standalone mod.

## Common questions

| Problem | What to check |
| --- | --- |
| Settings are missing | Open WILD WASTELAND from the title/pause menu or use F3. F6 belongs to optional Apocasetter; old F7 instructions are obsolete. Check your rebound settings key. |
| A feature is off | Open Modules and look for a disabled feature group or a conflicting standalone plugin. Resolve the overlap and restart when requested. |
| Models, icons or sounds are missing | Install the full release ZIP and asset folders, rather than copying only the DLL. |
| New defaults did not change my game | Updates preserve saved choices. Review the relevant settings; RESET affects several pages, so read its scope first. |
| I cannot stand after crawling | Move somewhere with enough headroom, then press Crawl again. |
| A gun has a different ammo count | Each physical gun has its own magazine. Check which one you drew. |
| A merchant will not leave | A signalled merchant waits at least five minutes and keeps waiting while you stay within about 100 m. |
| Quest dialogue is silent | Authored quest voice playback is temporarily disabled in 1.0. Text, choices and rewards remain available. |
| No new abandoned rig appeared | New POI affects newly generated areas and is chance based. Check the POI and Patrols groups, then explore farther. |
| Loading a car save put me outside | This is the intended 1.0 behavior: the car is parked and you are restored beside it. |
| An old world has missing mod objects | Keep the relevant feature groups and all save companions. The base game cannot recreate a mod-created motorcycle or War Rig on its own. |

## Save problems

Use the save library's **SAVE HISTORY** or **Backups** view to find an earlier version. SYSTEM can open the backup folder. If interrupted-save recovery reports a problem, preserve the files and use the displayed recovery options before making more changes. See [Saving and backups](Saving-And-Backups).

## Report a bug

Open an [issue](https://github.com/DeonUrist/WildWasteland/issues) with:

- The Wild Wasteland version and relevant optional mod versions.
- What you did, what happened and what you expected.
- Whether it happens in an existing world, a new world or both.
- Your game's `BepInEx/LogOutput.log` and relevant settings.

Enable detailed logging when collecting a requested trace, then turn it off for ordinary play. New visual, save-recovery and performance behavior remains subject to testing across different setups; a release does not establish that every combination has been verified.
