# CleanHUD Menus

| Field | Value |
|---|---|
| Module | CleanHUD |
| Framework | Menu |
| Status | Testing |
| F6 toggle | - |
| F7 tools | F3 Debug → Clean menus; title/ESC → WILD WASTELAND; F3 accent swatches |
| Source | CleanHUD 1.5.1 / 119a2f8 (Menu.cs, Keys.cs, GlyphText.cs) |
| Since | 0.1.4 |

## Current loading artwork and save menus — 1.0

The package includes all 18 numbered loading images and their matching tips, plus BG_MAIN for title/pause menus. Loading/saving retains progress reporting, with gentle unscaled image movement and image/tip changes every ten seconds. Existing custom files survive missing-only extraction; added default tip entries fill gaps in an older custom screens.json. Preserve customized external artwork when updating.

Save and Load open the integrated screenshot library, with separate Manual, Autosave and Backups views, search and explicit confirmations. Saving controls live on SYSTEM. See [[Saves-And-Compatibility]] for snapshot/backup behavior and vehicle loads. Main settings use PLAYER, WORLD and HUD; map-fog controls are in Debug. Optional recommendation popups default off; required restart/conflict notices remain independent. Status remains Testing.

## What it does

Restyles title and pause menus with the CleanHUD font/panels. Native button FSM events still handle new/load/save/quit. Settings cover graphics, audio, gameplay, player/car and controls; cheats appear only with EnableCheats. Controls include game bindings and loaded mods' configurable and hardcoded keys, with duplicate warnings.

RC31 (0.1.34) uses the game's font by default throughout the styled UI. **CleanFont** immediately after **Clean menus** in F3 Debug selects the previous CleanHUD font; it defaults off and updates the UI immediately.

RC35 (0.1.38, Testing) locks the COLOR GRADING graphics row OFF. Core also forces the exact native color-grading volume, bool and toggle off independently of Clean menus and Performance presets. Other post effects retain their settings. Verify title/ESC graphics with Clean menus on/off and Performance Vanilla.

## How to use

Enable Clean menus in F3 Debug. Menus use mouse hover. In Controls, click a key then press its replacement; Backspace clears, Escape cancels. Escape returns from sub-screens/dialogs without resuming gameplay. Menus yield input to WW editors and Apocasetter.

DLL key discovery is asynchronous; it never waits on the worker. If Controls opens before discovery completes, reopen it when discovery finishes. Scene keys are discovered in scheduler slices and cached for the title screen. Verify title/pause settings, save slots, native MODS access, key rebinding and off/on restoration in game.

From 0.1.16 RC13, the title menu shows UPDATE AVAILABLE in the top right, labeled WILD WASTELAND, when this mod's GitHub releases contain a newer version than the installed build. Clicking opens that release page. The asynchronous check runs once per game launch, includes experimental prereleases, and does not depend on the Apocasetter index or installer. The button follows Clean menus and hides in settings, confirmation dialogs and the pause menu. Network/API failures leave it hidden and log a `WW update check:` warning. Status remains Testing: check the matching-version log `WW update check: installed 0.1.16; no newer release`, then restart after a newer release to verify the notice and link. No config entries or save formats change.

## Menu controls and links (0.1.18 RC15, Testing)

Controls uses a draggable scrollbar and mouse-wheel scrolling, with background dragging disabled. Duplicate counts and conflicting bindings remain in Controls; the main screen no longer displays the red duplicate-key warning. UPDATE AVAILABLE uses a dark weapon-info-style panel behind its existing notice and mod label.

Smaller framed DISCORD and GITHUB buttons stack vertically at the bottom right of the title/pause main screens, above MODS. They open https://discord.gg/f56btNbPg and https://github.com/DeonUrist/WildWasteland. Settings and confirmation dialogs hide them, and disabling Clean menus restores the native menus. No config entries or save formats change. Test scrollbar/track/wheel behavior, stationary background dragging, both links, visibility and Controls-only duplicate warnings. [RC15 test steps](https://github.com/DeonUrist/WildWasteland/blob/v0.1.18/notes/release-0.1.18-RC15.md). Status remains Testing.

## F3 settings (0.1.27 RC24, Testing)

The config uses the shared CleanHUD panel and atlas for every label, value and wrapped description, matching the menu scale and 54-unit setting rows. Boolean controls have right-side boxes, choices use text, key bindings use frames and sliders use filled gradient bars. Eight live swatches color the controls and headings. A fixed gold WILD WASTELAND entry immediately above SETTINGS opens config from title/ESC menus; Back/Escape returns to the menu without resuming paused gameplay. Graphics has an explicit Apply Display button. In-game verification remains Testing.

## Loading and autosaves

RC30 (0.1.33) styles the Core title-menu Recommended mods notice with the shared CleanHUD panel, atlas and current accent. Plain mod names remain clickable links without the > NEXUS suffix. Only optional mods not active are listed. The shared scroll panel also holds standalone replacement/restart warnings and yields to menu modals, settings/editors and Apocasetter input blocking. Check appearance, accent changes, links and modal visibility in game; status remains Testing.

From 0.1.19 RC16, the stacked DISCORD/GITHUB buttons share one background so their plate margins do not overlap. Destinations, visibility and space for MODS remain unchanged. Status remains Testing.

Clean menus also owns the persistent loading screen. `plugins\WildWasteland\LoadingScreens\Screen1.png`, `Screen2.png`, etc. are selected randomly on each load/autosave (repeats allowed), with editable tips from `screens.json` (RC1 includes Screens 1–5). LOADING stays bottom left in the CleanHUD font through scene changes; the smaller tip is near top left. Apocasaver autosaves show AUTOSAVING until its presentation cleanup finishes. Changed images/tips apply on the next load/save; unchanged textures stay cached. Quit confirmation YES/NO labels are centered.

RC31 adds a long loading progress bar framed in the current UI accent. It covers native world loading and WW preparation, including cached patrol builds and saved crew restoration. The module-list text above the bar is removed. Recommended mods stays hidden throughout loading. Check new game, load and autosave presentation with both font choices; status remains Testing.

From 0.1.11 RC8, Clean menus also styles Apocasaver's save-name prompt with the CleanHUD panel, font and gold input. Its original 24-character limit, Enter guard, confirmation/cancel actions and save lifecycle are retained. Disabling Clean menus restores Apocasaver's original prompt.

## Tutorial, Codex and loading input (0.1.35 RC32, Testing)

RC33 (0.1.36) adds the same artwork and progress bar to manual saves with SAVING. Escape and pointer navigation remain blocked through native save completion and any active Apocasaver transaction, then restore. Autosaves retain AUTOSAVING and source-owned cleanup. Test manual save, save-and-quit and autosave with and without Apocasaver; status remains Testing.

ESC > TUTORIAL and CODEX now open CleanHUD panels instead of leaving the main menu over the native screens. Tutorial retains all seven pages of original text, pictures and live videos in a taller panel. Codex retains all 15 pages, native discovery locks, placeholder pictures and names; compact cards fit both rows without scrolling. Pictures/videos preserve their aspect ratios. Previous/Next follows the native page order, and Back/Escape returns to the paused main menu. Clean menus off restores the native screen. The startup tutorial image and arrow stay hidden while Clean menus is on.

F3 settings and F6/MODS cannot open while loading or autosave presentation is active. They work again after it ends, including rebound keys; the first-new-game Game settings waits for loading to finish. Test both menus during new/load/autosave screens and after handoff. No new config entries or save-format changes.

## Language picker and accents (0.1.25 RC22, Testing)

When optional ApocaLanguage is loaded and ShowLanguageButton is enabled, LANGUAGE opens a CleanHUD panel beside the main menu with the same top alignment. The language names are shown in English using the main menu font, including SIMPLIFIED CHINESE and TRADITIONAL CHINESE. Selecting one calls ApocaLanguage's existing SelectLanguage callback; X, Escape or clicking outside closes the picker. Native corner language buttons stay hidden while Clean menus is enabled and return when it is off. ApocaLanguage is not bundled.

Eight 24-pixel swatches share a frame at screen bottom-centre, raised to leave room for its shadow. Display order: White, Gray, Red, Yellow, Green, Mint, Blue, Purple. Green is a saturated phosphor tint and Mint is #00FF91. The choice persists in settings.cfg under [CleanHUD / Menu] Accent (default Yellow) and colors CleanHUD's yellow text and gold/beige borders throughout its menus and HUD. Swatch colors, item textures and semantic warning/quest colors remain independent. Existing saved choices are preserved when display order changes.

Check all language names and both panel tops on title/ESC screens, all eight accents, the bottom margin and persistence after restarting. Status remains Testing. [RC22 test steps](https://github.com/DeonUrist/WildWasteland/blob/v0.1.25/notes/release-0.1.25-RC22.md).
RC22 also hides Apocasetter's duplicate corner MODS button, including its persistent fallback canvas, while keeping the menu-list action and native-button restoration when Clean menus is off. The ESC distance readout uses brighter, slightly larger white text, a stronger shadow and a slim bar in the chosen accent color. Check both menu screens, MODS opening, off/on restoration and the distance bar after changing accents.
