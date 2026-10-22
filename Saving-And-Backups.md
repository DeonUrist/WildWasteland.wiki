# Named saves, screenshots and backups

The save library lets you keep named snapshots beyond the game's native ten-slot list. It shows screenshot previews, world names, dates and travelled distance, with search and separate **Manual**, **Autosave** and **Backups** views.

## Save and load

Open **SAVE GAME** or **LOAD GAME** from the menu. You can also reach save management from **F3 → SYSTEM → MANAGE SAVES**.

- To keep a new point in your journey, enter a name and make a new save.
- To replace an existing manual snapshot, select it and use **OVERWRITE SELECTED**. The previous version is backed up first.
- To load a snapshot, select it and use **LOAD SAVE**. Loading from an active game asks you to confirm losing unsaved progress.
- **Continue** selects the newest published single-player snapshot.

Native legacy saves remain available. They may lack a screenshot or some library details if those were never recorded.

## Vehicles

Manual and exit saves work while seated. When loading a seated snapshot, the vehicle is parked and braked, then you are placed upright beside it when terrain and standing space are ready. The on-foot camera is restored. You do not resume already driving at the saved speed.

## Restore or delete

Select a save and choose **SAVE HISTORY** to see earlier versions. The Backups view also includes recoverable deleted saves. Restore a version after checking its name and date; current files are backed up before restoration.

Deleting a save removes it from the ordinary list while retaining a recoverable backup. The active world's current save cannot be deleted from under the running session. Overwriting, deletion and restoration have confirmation steps.

## What belongs to a snapshot

Wild Wasteland 1.0.10 fixes Windows error 1175 when publishing fog-of-war exploration files. The MP counterpart, 0.1.54 / RC18, covers personal and shared exploration. Save formats are unchanged. After an already failed transaction, reload the last good snapshot before saving again. Repeated save/overwrite and save-and-exit/reload verification remains Testing.

Saving includes supported patrol/crew state, enemy knowledge, quests, exploration and other world data. Keep the complete set of companion files when moving or backing up a world. Copying only the main world file can omit mod progress.

Interrupted-save recovery and previous-version backups are included. If recovery cannot finish, use the displayed recovery controls or an intact backup rather than continuing to overwrite the affected snapshot. These workflows remain under in-game testing across different setups; keep an independent backup of a valued world.

See [Autosaves](Autosaves) and [Updating and old saves](Updating-And-Old-Saves).
