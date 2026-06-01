# 0022 — Payments (entry/allocation, obligation settle) + credit-limit enforcement

- **Type:** AFK
- **Source:** `docs/prd/material-management-system-prd.md` (module: Payment; credit-limit)
- **ADRs:** [0015](../adr/0015-annual-budget-cycle.md)
- **User stories:** 92, 93.

## What to build

Recording money in/out and enforcing customer credit. `PaymentService`: PaymentEntry (INCOMING/OUTGOING) + PaymentReference allocation (1-to-1, 1-to-many, partial), marking PaymentObligation/PaymentSchedule PAID; vendor advance/balance settlement; reverse-direction obligation for return-to-vendor refunds. The IMS records payments only — bank transfers are out-of-band. **Customer credit-limit enforcement at SO confirm**: current exposure = confirmed-not-invoiced + invoiced-not-paid; tiny configurable overshoot auto-passes; larger overshoot blocks pending CEO override (logged + tagged `credit-override`); payment counts against exposure only when Finance confirms receipt. Demo: allocate a partial customer payment; confirm an over-limit SO → blocked → CEO override → proceeds with tag.

## Acceptance criteria

- [ ] Payment allocation supports 1-to-1, 1-to-many, and partial; obligations flip to PAID.
- [ ] Vendor advance/balance settlement and return-to-vendor reverse obligations work.
- [ ] Credit exposure computed as confirmed-not-invoiced + invoiced-not-paid; drafts/cancelled excluded.
- [ ] Tiny overshoot auto-passes; larger overshoot blocks pending CEO override; override logged + tagged.
- [ ] Payment reduces exposure only on Finance-confirmed receipt (no "pending payment" state).
- [ ] External-behaviour tests cover allocation modes, obligation settle, and the credit-limit gate + override.

## Blocked by

- 0014 — Budget cycle + PaymentObligation
- 0020 — Invoice-at-dispatch hard gate
