# 0002 — Stock-ledger tracer bullet (movement posting + valuation + on-hand query)

- **Type:** AFK
- **Source:** `docs/prd/material-management-system-prd.md` (modules: NumberRange, MovementPosting, Valuation)
- **ADRs:** [0002](../adr/0002-stock-state-is-storage-location.md), [0007](../adr/0007-inventory-valuation-moving-average-default.md)
- **User stories:** valuation/stock core underpinning 44–48, 69–85.

## What to build

The end-to-end bullet that proves the whole stack wires up: a single unit of stock can be posted into a location and queried. Minimal real schema (ProductMaster stub, StorageLocation, MovementType config rows, StockLedgerEntry, ProductWarehouseStock, NumberRange), a `MovementPostingService.postMovement(movementTypeCode, product, fromLocation, toLocation, qty, …)` that writes a **balanced bilateral ledger pair** and updates per-location on-hand, and a `ValuationService` implementing Moving Average (default) with a Standard-Cost seam. Demo via a script or thin route: post an opening balance (Movement 901), then query on-hand and value.

## Acceptance criteria

- [ ] Posting any movement writes exactly two balanced ledger rows (−qty source, +qty dest) and updates `ProductWarehouseStock` for both locations.
- [ ] Every unit always has a non-null location; no path can null or lose quantity (Hard-limit invariant).
- [ ] Moving-average rate re-computes correctly on receipt; consumption is valued at current rate; concurrent receipts serialize the re-average.
- [ ] Valuation method is read from Settings with a Standard-Cost alternative seam in place (full Standard-Cost can land later).
- [ ] On-hand + value queryable per product per location via a public query.
- [ ] External-behaviour tests cover balanced posting, location-never-null, and moving-average math.

## Blocked by

- 0001 — Tech-stack & architecture decisions
