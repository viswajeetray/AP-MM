# 0015 — Manufacturing Order (in-house path), BTS-driven

- **Type:** AFK
- **Source:** `docs/prd/material-management-system-prd.md` (module: ManufacturingOrder)
- **ADRs:** [0003](../adr/0003-manufacturing-always-bts-driven.md), [0013](../adr/0013-bom-versioning.md), [0014](../adr/0014-generic-manufacturing-order-two-execution-paths.md)
- **User stories:** 58, 62, 64, 65, 68.

## What to build

The generic Manufacturing Order with the IN_HOUSE execution path. `createMO` locks the default BOM at creation (operator-overridable); AccountAssignment always points at the BTS pool (`BuildToStockPlanItem`), **never** an SOItem. `issueMaterials` posts Movement 261 (SL-MAIN → WIP) behind a configurable approval gate (default Inventory Head). `completeMO(goodYield)` posts Movement 101_PROD for good units (FERT with serial + as-built BOM snapshot) and writes off failed units + their consumed components as production loss (via Inventory Stock Adjustment once 0023 lands; until then via a clearly-marked write-off path). Mid-flight and partial cancellation with per-unit handling. A customer SO never spawns an MO. Demo: create a BTS MO, issue materials through the gate, complete with imperfect yield, and assert FERT serials + production-loss write-off.

## Acceptance criteria

- [ ] MO carries `productionType=IN_HOUSE`; BOM locked at creation, operator-overridable; in-flight MO never re-explodes.
- [ ] AccountAssignment is always the BTS pool, never SOItem.
- [ ] Material issue posts Movement 261 behind a configurable approval gate.
- [ ] Completion records good yield as FERT (serial + BOM snapshot) and writes off failures; closure is final (no rework state).
- [ ] Mid-flight/partial cancellation handles completed / disassemblable / non-disassemblable units distinctly.
- [ ] External-behaviour tests cover BOM lock, BTS-only assignment, issue gate, imperfect-yield closure, cancellation.

## Blocked by

- 0009 — BOM versioning & explosion
- 0013 — Procurement backbone (strict per-source)
- 0002 — Stock-ledger tracer bullet
