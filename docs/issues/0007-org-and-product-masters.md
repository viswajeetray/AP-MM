# 0007 — Org hierarchy + product / UOM / material-type masters

- **Type:** AFK
- **Source:** `docs/prd/material-management-system-prd.md` (module: MasterData, part 1)
- **ADRs:** [0018](../adr/0018-single-plant-org-boundary.md), [0021](../adr/0021-configurability-as-a-first-class-architectural-principle.md)
- **User stories:** 14, 15, 16, 20.

## What to build

The product side of master data plus the org hierarchy. Company → Plant → StorageLocation (physical + virtual types) → StorageBin. ProductMaster (material type ROH/HALB/FERT/HAWA/DIEN/ERSA/VERP/UNBW/NLAG) with per-plant ProductPlantData/SalesData/PurchaseData/Valuation, UOM + conversions, ItemGroup. Behaviour (purchasable/sellable/stock-managed/BOM-explodable) derives from material type. The plant dimension is present on all data but **no multi-plant features** are built. Product MOQ and capex/opex and batch/serial flags captured. Custom fields available via CustomFieldService. Demo: create the org tree and a few products of different material types; assert derived behaviour flags.

## Acceptance criteria

- [ ] Company/Plant/StorageLocation/StorageBin creatable; storage locations carry a physical/virtual type.
- [ ] Products created with material type; purchasable/sellable/stock-managed/BOM-explodable derive from type.
- [ ] Per-plant planning/sales/purchase/valuation data attached; plant dimension present on all rows.
- [ ] Product MOQ, capex/opex, batch/serial flags captured.
- [ ] No multi-plant feature surface (single plant degenerate case).
- [ ] External-behaviour tests cover derived material-type behaviour and org-tree creation.

## Blocked by

- 0002 — Stock-ledger tracer bullet
- 0003 — Settings, config-as-data registry & audit
