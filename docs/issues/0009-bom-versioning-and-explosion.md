# 0009 — BOM versioning, explosion, default-flip gate & as-built snapshot

- **Type:** AFK
- **Source:** `docs/prd/material-management-system-prd.md` (module: BOM)
- **ADRs:** [0013](../adr/0013-bom-versioning.md)
- **User stories:** 58, 59, 60, 61.

## What to build

Multiple coexisting BOMs per product with exactly one default (BomDefaultPointer). `explode(bomId, qty)` recursively breaks a recipe into components classified by supply type (STOCK / PROCURE / ASSEMBLY / SUBCONTRACT / SERVICE). `setDefault(bomId)` is gated by **dual R&D + Finance approval** (via the Approval engine). Old BOMs are retained; rolled-back ones are marked deprecated and are not re-selectable. Snapshot helpers fix the recipe at MO creation and the as-built recipe permanently per produced unit. Trading goods (HAWA) carry no BOM. Demo: create two BOMs, flip default through the dual gate, explode one, and snapshot it.

## Acceptance criteria

- [ ] Multiple BOMs coexist; exactly one default at a time; old BOMs never deleted.
- [ ] Default flip requires both R&D and Finance approval (operators cannot flip).
- [ ] Explosion classifies each component by supply type and recurses through sub-BOMs.
- [ ] As-built snapshot is permanent and never updates.
- [ ] Deprecated BOMs are retained but not re-selectable for new MOs.
- [ ] External-behaviour tests cover coexistence, dual-gate flip, recursion, and snapshot immutability.

## Blocked by

- 0005 — Approval engine
- 0007 — Org hierarchy + product / UOM / material-type masters
