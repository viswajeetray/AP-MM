# 0010 — Sales-Order intake Silo 1 (Excel → draft SO) + lifecycle

- **Type:** AFK
- **Source:** `docs/prd/material-management-system-prd.md` (module: SOIntake, Silo 1)
- **ADRs:** [0008](../adr/0008-sell-prices-not-mastered.md), [0010](../adr/0010-customer-po-to-so-one-to-one.md), [0011](../adr/0011-master-data-first-intake.md), [0012](../adr/0012-two-silo-so-intake.md), [0016](../adr/0016-so-amendments-out-of-scope.md)
- **User stories:** 19, 21, 24–33.

## What to build

The workhorse SO intake path. Upload a standard Autoplant Excel (already in Autoplant codes) → staging → validation → commit to a draft SalesOrder + SOItems. **Master-data-first hard-stop**: a missing customer/product blocks intake (no inline create). Prices taken verbatim from the sheet (no price-master lookup, no mismatch check); GST/discount/freight as PricingCondition rows. One PO → one SO with one ship-to; PartnerFunction snapshots freeze ship-to/bill-to addresses; GST keyed off ship-to state. SO header lifecycle (DRAFT → CONFIRMED → IN_PROGRESS → READY_FOR_DISPATCH → DISPATCHED → CLOSED) with independent per-line states by line type. **No amendment workflow.** Demo: upload a valid sheet → draft SO; upload one referencing a missing product → hard-stop.

## Acceptance criteria

- [ ] Valid Excel commits a draft SO with line items, pricing conditions, and partner functions.
- [ ] Missing customer/product hard-stops intake (no inline creation).
- [ ] Unit prices come verbatim from the sheet; no price-master lookup or mismatch check.
- [ ] GST treatment derived from ship-to vs Autoplant plant state; addresses frozen on the SO.
- [ ] One PO maps to one SO with a single ship-to.
- [ ] Header rolls up; per-line states differ by line type; no amendment path exists.
- [ ] External-behaviour tests cover commit, hard-stop, price passthrough, GST-by-ship-to, address freeze.

## Blocked by

- 0008 — Customer & Vendor masters + auto virtual parking-spot
