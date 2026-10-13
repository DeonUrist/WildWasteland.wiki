# Coyote Merchants

| Field | Value |
|---|---|
| Module | Patrols |
| Framework | Merchants |
| Status | Testing |
| F6 toggle | `[Patrols] Merchants` |
| F7 tools | Merchants → Merchants, Merchant item placement |
| Source | Apocapatrol 2.14.4 (MerchantModel.cs, MerchantRuntime.cs, MerchantGuards.cs, TrafficMerchants.cs) |
| Since | 0.1.0 |

## What it does
With world traffic on, Coyote trader buses travel the map and park: General, Mechanic and Organic shops with stock, prices and wanted lists that are saved, guards with more health. Stop a loaded merchant near you with Alt+Q (30 m) or the car horn (100 m) for 5 minutes. Setup buses spawned from the editor stay parked for layout work.

## How to use
Automatic with world traffic; shop types and rosters in the patrol editor's MERCHANTS tab.

## Settings
| Where | Setting | Default | Meaning |
|---|---|---|---|
| F6 | `[Patrols] Merchants` | true | Off = no automatic merchant routes. |
| F6 | `[Patrols / Merchants] Max merchants, Merchant spawn chance, Merchant check interval (minutes)` | 3, 100, 5 | Population. |
