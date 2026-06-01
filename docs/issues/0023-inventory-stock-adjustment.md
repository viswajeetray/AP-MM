# 0023 — Inventory Stock Adjustment (sole manual qty-correction path)

- **Type:** AFK
- **Source:** `docs/prd/material-management-system-prd.md` (module: InventoryStockAdjustment)
- **ADRs:** [0020](../adr/0020-inventory-stock-adjustment-sole-manual-qty-path.md), [0007](../adr/0007-inventory-valuation-moving-average-default.md)
- **User stories:** 108, 109, 110.

## What to build

The single legitimate path to change `qtyOnHand` outside goods movements. Reason codes (return-to-vendor [cashflow], write-off/scrap, physical-count, production-loss, mo-cancellation-loss, wrong-pick-correction, warranty-loss; extensible via Settings). Every adjustment requires approval (value-cliff framework; cashflow reasons additionally route through Finance). Financial impact auto-computed at current valuation (`qty × moving-average cost`). Return-to-vendor (and other refund reasons) create a **reverse-direction PaymentObligation** (vendor → Autoplant) re-anchored to actual receipt. **Append-only**: a wrong adjustment is corrected by a new adjustment, never edited/deleted. Other modules (MO write-off, discrepancy wrong-pick, diversion surplus) route their manual qty changes here. Demo: post a write-off (approval + valuation hit) and a return-to-vendor (reverse obligation); attempt an edit (rejected).

## Acceptance criteria

- [ ] All manual qty changes route through this module (no direct stock-record edits elsewhere).
- [ ] Each adjustment has a reason code + approval; cashflow reasons route through Finance.
- [ ] Financial impact auto-computed at current valuation.
- [ ] Return-to-vendor creates a reverse-direction obligation re-anchored to receipt.
- [ ] Adjustments are append-only; corrections are new entries; full who/when/why/before-after audit.
- [ ] External-behaviour tests cover reason+approval, valuation impact, reverse obligation, append-only.

## Blocked by

- 0002 — Stock-ledger tracer bullet
- 0005 — Approval engine
