# 0016 — Subcontracting (Movement 541/542 + leftover reconciliation)

- **Type:** AFK
- **Source:** `docs/prd/material-management-system-prd.md` (modules: ManufacturingOrder SUBCONTRACT path, Subcontracting)
- **ADRs:** [0014](../adr/0014-generic-manufacturing-order-two-execution-paths.md)
- **User stories:** 63, 66, 67.

## What to build

The SUBCONTRACT execution path on the generic MO plus the SubcontractingOrder (SCO). `issueMaterials` for a SUBCONTRACT MO posts Movement 541 (components → vendor virtual SLoc) at truck-loading, behind the same configurable approval gate, **blocked until the SCO advance is PAID** (mirrors vendor-PO advance gating). `receiveOutput` posts Movement 542 (finished output → SL-MAIN). Leftover reconciliation: `sent − consumed − scrap = leftover returned` — scrap stays at the vendor (yield loss accepted; large discrepancies flagged, not blocked), usable leftover returns. SCO carries its own payment schedule and jobwork charge. Demo: create a SUBCONTRACT MO + SCO, pay advance, issue via 541, receive via 542, reconcile leftover.

## Acceptance criteria

- [ ] SUBCONTRACT MO issues via Movement 541; blocked until SCO advance is PAID.
- [ ] Output received via Movement 542 into SL-MAIN.
- [ ] Leftover reconciliation balances (sent − consumed − scrap = leftover returned); scrap stays at vendor.
- [ ] Large return-vs-sent discrepancies are flagged, not blocked.
- [ ] SCO has its own payment schedule + jobwork charge (vendor-PO payment pattern).
- [ ] External-behaviour tests cover 541 advance gate, 542 receipt, leftover reconciliation, discrepancy flag.

## Blocked by

- 0015 — Manufacturing Order (in-house path)
- 0008 — Customer & Vendor masters + auto virtual parking-spot
