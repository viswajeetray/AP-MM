# 0014 — Budget cycle + PaymentObligation fanout / reanchor / advance gating

- **Type:** AFK
- **Source:** `docs/prd/material-management-system-prd.md` (modules: Budget, CashflowObligation)
- **ADRs:** [0015](../adr/0015-annual-budget-cycle.md), [0018](../adr/0018-single-plant-org-boundary.md)
- **User stories:** 86–91.

## What to build

The annual budget + cashflow-obligation engine. `BudgetService`: 12 monthly CAP buckets per FY, Finance drafts / CFO locks, no carry-forward, **company-level** cap; current bucket state visible at PO-raise with a worst-bucket straddle warning; CAP **not** auto-released on cancellation (manual Finance release). `CashflowObligationService`: on PO submit, fan out a PaymentObligation per instalment (status ESTIMATED→PROJECTED→CONFIRMED→PAID); `reanchorOnEvent` re-times balance obligations to actual GRN date; vendor production blocks until the advance obligation is PAID. Freight (DispatchCost) is a first-class obligation in the planned-dispatch month. Demo: submit a PO with 30/70 terms → two obligations in the right buckets; mark advance PAID to release production; straddle a PO and see the warning.

## Acceptance criteria

- [ ] Buckets set once per FY, CFO-locked, no carry-forward; cap is company-level.
- [ ] PO submit fans out one obligation per instalment with correct trigger/bucket.
- [ ] Advance gate blocks vendor production until the advance obligation is PAID.
- [ ] Balance obligations re-anchor to actual GRN date.
- [ ] PO cancellation does not auto-release CAP (surfaced for manual release).
- [ ] Straddle simulation warns of the worst-hit bucket at PO-raise.
- [ ] External-behaviour tests cover fanout, reanchor, advance gate, no-carry-forward, no-auto-release.

## Blocked by

- 0013 — Procurement backbone (strict per-source)
