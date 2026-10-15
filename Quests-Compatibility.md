# Quest compatibility

| Field | Value |
|---|---|
| Module | QuestsCompat |
| Framework | Compatibility |
| Status | Testing |
| F6 toggle | `[QuestsCompat] Enabled` in settings.cfg; F3 Modules switch |
| F7 tools | Modules → Performance |
| Source | Apocatalker 2.0.0 / Apocalypter Quests 1.8.0, external DLLs |
| Since | 0.1.7 |

## What it does

Adds a CleanHUD conversation window while preserving original dialogue and quest buttons. The native M map and compass display flags for all quest phases, including returns, colored to match each quest's tracker bar; a moving giver carries their turn-in marker. Immersive Map keeps its original integration when installed. Hired followers retain Quests' following and seating logic while using WW weapon animations, shot/reload clips and explicit passenger targets.

## Installation and controls

Install Apocatalker 2.0.0 and Apocalypter Quests 1.8.0 separately under BepInEx/plugins, including their original dialogue, quest, faction, theme and voice files. Keep both enabled. WW's optional dependencies load them before the bridge. No extra quest assets are included in the WW release.

RC23 warns and attempts integration with Quests versions other than the tested 1.8.0 baseline, including installed 1.8.2; it no longer rejects the version number alone. Missing runtime hooks still fail normally. Test dialogue, tracker, journal, notifications and follower behavior with the installed version before declaring it verified.

Use the original Talk key (default F), quest log key (J) and hire controls. CleanHUD HUD off or module off restores the source dialogue and journal windows. The compatibility switch and timings are in F3 Modules. Original Talk/Quests config files retain their settings.

## Saves and performance

Quest progress retains the `ApocalypterQuests` ES3 key and original fallback-backup rules. Saves run after the native flush through SaveBus. Talk's default shared `ApocalypterTalk.story.txt` and optional manual StoryProfile files remain unchanged; the bridge does not automatically separate dialogue flags by save slot.

Source update/pose/GUI work runs through named WW scheduler jobs. World discovery uses a 500 microsecond slice and quest logic runs every 0.5 seconds. Individual source callbacks, rendering, spawning and voice decoding cannot be preempted; in-game performance remains unmeasured.

## Verification and limitations

Confirm startup messages `Follower bridge ready` and `Apocatalker dialogue bridge ready`. Test conversation/quest buttons, CleanHUD fallback, objective/turn-in markers, hired gunner following and magazine reloads, shooting from cars, exiting and dismissal, save/load and autosave. Check Performance for World cache and Quest frame/logic costs.

The bridge retains the managed dialogue model when the game destroys native BepInEx components during scene changes. If those components have already been destroyed, restart the game to compare fully standalone behaviour after disabling the bridge. Full test steps are in [the release's compatibility notes](https://github.com/DeonUrist/WildWasteland/blob/v0.1.8/notes/compat-Talk-Quests.md). Status remains Testing until Denis verifies it in game.

## RC5 fixes (0.1.8, Testing)

The follower hook now binds the actual Hire.TryMount method. RC4 used Mount, which failed initialization and left the source NPCAI/Convoys requirement active. Confirm Follower bridge ready at startup, then test hiring, following, gun animations/reloads and passenger shooting with WW NPC and Patrols enabled.

Dialogue answer rows are compact and gold/yellow, with smaller line height and spacing. Quest notifications use the CleanHUD message log. Map markers show icons only, without names beside them; ambiguous mode shows question marks. Original dialogue and notifications return when CleanHUD is disabled. [RC5 test steps](https://github.com/DeonUrist/WildWasteland/blob/v0.1.8/notes/patch-map-hiring-dialogue.md).
Active objectives, distance and time also use the CleanHUD font, warm white text, gold accents and shadows in the top right. From RC8, the tracker clears the compass bottom edge by 24 scaled pixels regardless of Insanity visibility. Each quest has a stable color shared by its tracker bar and map/compass flags. Each active quest has its own stacked row; long lines wrap. The original ShowTracker setting and quest-log visibility are respected. CleanHUD off restores the original tracker. Verify several active quests, changing Insanity visibility, long objectives and no duplicate tracker.
## Delivery recovery (RC7 and RC8, Testing)

Distant camps remain eligible. At a ready destination with no recipient, a fresh NPC scan and 15 seconds of active play within 30 m change the quest to return its goods and explain that nobody was there. Known-cleared destination camps fail immediately. Missing/dead return givers or ready but empty return points fail the return; unloaded or still-spawning camps do not count as empty. Original deadlines and saved quest fields are retained. [Delivery test steps](https://github.com/DeonUrist/WildWasteland/blob/v0.1.11/notes/release-0.1.10-RC7.md).

## Crew restrictions (0.1.12 RC9, Testing)

Seated vehicle crew cannot be hired or offer new quests. Former crew on foot can be hired under the original rules but cannot offer new quests. Existing turn-ins and follower dismissal remain available; cached acceptance and scripted quest.give are guarded too.

Bailout and turret survivors retain their existing numbered native names in a per-slot `QuestsCompat/Saves/<slot>.crew.txt` sidecar, saved after the native flush. Save-time capture includes crew that have not been spoken to. New worlds clear the history; pre-patch survivors whose origin tags were already lost cannot be reconstructed. No NPC is renamed, retained or respawned by this history. [Behavior and test steps](https://github.com/DeonUrist/WildWasteland/blob/v0.1.12/notes/patch-crew-quest-restrictions.md).

## CleanHUD journal (0.1.17 RC14, Testing)

The J journal uses CleanHUD's panel and atlas font, gold quest headings, the source completed count and full journal text, including reputation, rewards, objectives, directions, deadlines and giver names. Scroll long journals with the mouse wheel. The source quest-log key and its rebinding still open and close it; the game continues running as before. Disabling Clean HUD or its module restores the original journal. No config entries or save data are added.

Confirm `Quest journal bridge ready` at startup. Test opening/closing, long-journal scrolling, live objective/deadline updates, pause/load hiding and CleanHUD off/on without duplicate windows. [RC14 test steps](https://github.com/DeonUrist/WildWasteland/blob/v0.1.17/notes/release-0.1.17-RC14.md). Status remains Testing until Denis verifies it in game.
