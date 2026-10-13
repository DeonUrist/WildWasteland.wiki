# Merchant Item Placement

| Field | Value |
|---|---|
| Module | Patrols |
| Framework | Editor |
| Status | Testing |
| F6 toggle | - |
| F7 tools | Merchants → Merchant item placement |
| Source | debug MerchantSpotter 1.0.2 (Plugin.cs MerchantEditor), Apocapatrol MerchantApi |
| Since | 0.1.0 |

## What it does
A numpad editor for the shop objects of the nearest merchant bus: box, board, names, prices and sale items. The bus is held still while you edit; saving writes `MerchantLayouts.json` (shared by all shop types of that template).

## How to use
F7 → Merchants → Merchant item placement: switch it on, close F7, stand near a merchant bus. Num/ object type, Num0 next object, Num8/2 4/6 7/9 move (Shift x5, Num+/- step), Ctrl + keys rotate, Num5 save. The page shows the selection and has buttons for next type / object, hold the bus and save.

## Settings
| Where | Setting | Default | Meaning |
|---|---|---|---|
| F7 | `[Patrols / Debug] Merchant item editor` | false | On/off (old MerchantSpotter `[Debug] Enabled`). |
| F6 | `[Keys] Merchant item editor` | None | Toggle key. |

## Notes
Disable the turret spot editor while using it (both use the numpad). Numpad edits are ignored while the game is paused.
