# CleanHUD Panels

| Field | Value |
|---|---|
| Module | CleanHUD |
| Framework | HUD |
| Status | Testing |
| F6 toggle | - |
| F7 tools | Game → HUD |
| Source | CleanHUD 1.5.1 / 119a2f8 (Hud.cs, Bindings.cs, Assets.cs) |
| Since | 0.1.4 |

## Inventory additions in 1.0

Click an ammo, grenade, flashlight-battery, Nuts, Bandages or First Aid row to open a quantity slider with minus/plus, Drop and Cancel. Choose part of the available stack and keep the remainder. Bandages and First Aid show their live x/3 counts. Equipment still drops through its existing native action; the portrait follows the selected one of eight player appearances. This is the single-player inventory and includes no multiplayer roster/reset controls. Status remains Testing.

## What it does

Shows HP/armor bottom left, bandage/first-aid/weapon slots bottom centre and current weapon, ammo and grenades bottom right. Weapon silhouettes use embedded images for vanilla items; other items get a cached generated silhouette. Native radiation, crosshair and interaction prompts remain native. Clean menus owns the loading/autosave screen.

## How to use

From 0.1.23 RC20, the native bolts balance appears above the top-left edge of HP/armor with a small gold bolt icon and black outlines. Replace `plugins/WildWasteland/CleanHUD/Icons/bolt.png` with white artwork on a transparent PNG and restart; 128x128 is suitable, and displayed size stays 26x26 HUD units. Vehicle Hints and Vehicle Icons have separate Off/On controls (default on). Gear/RPM/Speed Hud is the renamed ChaseCam HUD control, immediately under Vehicle Hints.

F7 → Game → HUD → Clean HUD enables the replacement. Needs adds water/food/sleep. HP and armor numbers adds bar values. Insanity appears top right while above zero. Vehicle ignition, handbrake and playing cassette/volume use matching vector icons to its left; hiding Insanity lets them pack against the right edge. Needs and HP/armor numbers are on by default in RC1. Scale ranges from 0.5 to 1.5 and grows each panel away from its screen edge. Switch Clean HUD off to restore native graphics.

Edit `config\WildWasteland\CleanHUD\layout.json` to reposition groups; it reloads within two seconds. Modded-item icons may initially be blank until their queued render finishes. Validate weapon switching/reloads, healing, F9 hide/show and module off/on in game.

From 0.1.19 RC16, water, food and sleep icons/numbers flash yellow at 80–90 and red above 90. Check both thresholds and that the regular colors return below 80; status remains Testing.

## Inventory sheet (0.1.23 RC20, Testing)

Tab/rebound Player Sheet opens a CleanHUD inventory with padded faction/day/time labels, a framed survivor portrait, equipment in its original positions and one ammo/supplies box including grenade/battery counts. It clears the HP/armor and weapon panels. Opening pauses, frees the mouse and blocks actions through the same modal session as F3. Click binoculars, armor, flashlight or backpack to drop them through the native item actions. Tab/Escape closes and restores input. Check all four equipment drops and capacity/effect changes, plus both needs layouts. [RC20 test steps](https://github.com/DeonUrist/WildWasteland/blob/v0.1.23/notes/release-0.1.23-RC20.md).

RC31 restores the bottom-right **DROP** hint when hovering equipped items with Apocasetter installed. Press and release over the same icon to drop it. Binoculars also drop correctly, including while raised, and the empty slot updates. Verify all four equipment types, the dropped world item and restored input after closing Tab. Status remains Testing.

## Apocapocket compatibility (0.1.6 RC3, Testing)

With optional Apocapocket 2.0.10 enabled, the slot row shows three to six logical inventory entries according to backpack capacity. Extra-slot weapons highlight their logical slot while retaining the original native-slot icons. Ordinary stored/held items use Apocapocket's icons and an ITEM presentation without weapon ammo fields. The row fits inside its existing area and key badges show the current primary bindings.

Apocapocket stays a separate plugin and owns its inventory, input and saves; no new Wild Wasteland config entries are required. Switching CleanHUD off restores the native pocket graphics. Without Apocapocket, the row retains three slots. Check backpack changes, extra-slot draw/holster, item retrieval, rebinding, save/load and module off/on; [detailed test steps](https://github.com/DeonUrist/WildWasteland/blob/v0.1.6/notes/compat-Apocapocket-CleanHUD.md). Status remains Testing.

## ChaseCamera compatibility (0.1.12 RC9, Testing)

With optional ApocaChaseCamera 0.2.5 installed separately, CleanHUD shows speed, RPM and current/total gears as smaller unboxed text above the weapon panel. The line was lowered by one font height from the initial text-only build. RPM turns red near the limiter; size, height and enable use ChaseCamera's own settings. The compass follows its rendered driving heading. Turning CleanHUD off restores ChaseCamera's original instruments.

The one-off disappearance reported during testing remains unexplained and could not be reproduced; ESC twice restored it. `ChaseCamera readout hidden:` diagnostics require WW global verbose logging and record snapshot age plus view/input/focus flags on a hide transition. No visibility workaround was added. [RC9 changes and tests](https://github.com/DeonUrist/WildWasteland/blob/v0.1.12/notes/release-0.1.12-RC9.md).

## Shared accent (0.1.25 RC22, Testing)

The title/ESC menu's bottom-centre swatches choose White, Gray, Red, Yellow, Green, Mint, Blue or Purple. [CleanHUD / Menu] Accent in settings.cfg saves the choice, default Yellow. It applies to CleanHUD's original yellow text and gold/beige borders, including HUD, inventory, dialogue, journal and map panels. Three owned embedded panel textures recolor in a bounded scheduler slice; disk assets, borrowed item textures and semantic warning/quest colors keep their own colors. Check changes in the gameplay HUD and inventory/map, then restart to verify persistence.
