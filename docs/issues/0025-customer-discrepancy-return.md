# 0025 — Customer Discrepancy Return (4 types, universal Sales-Manager gate)

- **Type:** AFK
- **Source:** `docs/prd/material-management-system-prd.md` (module: CustomerDiscrepancyReturn)
- **ADRs:** [0002](../adr/0002-stock-state-is-storage-location.md), [0007](../adr/0007-inventory-valuation-moving-average-default.md), [0019](../adr/0019-invoice-fires-at-dispatch-hard-gate.md), [0020](../adr/0020-inventory-stock-adjustment-sole-manual-qty-path.md)
- **User stories:** 94–100.

## What to build

One `CustomerDiscrepancyReturn` document opened against the original SO/DN, with `type ∈ {SHORT_RECEIPT, DAMAGE_AT_RECEIPT, WRONG_ITEM, FULL_REFUSAL}`. **Universal Sales-Manager approval before any sub-track fires** (explicit exception to value-cliff tiering; configurable role). Sub-tracks orchestrate existing services: short-receipt Path A (re-open + re-dispatch) / Path B (Credit Note for missing qty, original invoice untouched); damage (Damaged WH with provenance → CN on arrival → replacement → new value-bearing invoice netting to zero); wrong-item (two parallel sub-tracks: short-receipt of correct product + non-invoiced wrong-product return to Quarantine, plus an automatic `WRONG_PICK_DISPATCH_CORRECTION` adjustment); full-refusal (full-value CN, e-Way-Bill cancel/reverse, SO→CANCELLED, upstream POs to per-PO queue). **No `faultAttribution` field** — customer-fault claims are refused at intake. Demo: each of the 4 types end-to-end against mocks for CN/movement/adjustment.

## Acceptance criteria

- [ ] Opening a return is PENDING_APPROVAL and fires nothing; approval fires the configured sub-tracks; rejection fires nothing.
- [ ] Each of the 4 types routes to the correct sub-flow.
- [ ] Wrong-item fires both sub-tracks and an automatic `WRONG_PICK_DISPATCH_CORRECTION` via Inventory Stock Adjustment.
- [ ] CNs use original SO unit price; original invoices never edited; CN + replacement-invoice net to zero where applicable.
- [ ] Returned stock lands in the correct warehouse-as-state (Damaged / Quarantine) with provenance.
- [ ] Sales-Manager approver resolves from config; no `faultAttribution` field exists.
- [ ] External-behaviour tests cover the approval gate, all 4 type routings, auto-adjustment, and CN-via-service.

## Blocked by

- 0020 — Invoice-at-dispatch hard gate
- 0021 — Credit Note + e-Way-Bill cancel/reverse
- 0023 — Inventory Stock Adjustment
