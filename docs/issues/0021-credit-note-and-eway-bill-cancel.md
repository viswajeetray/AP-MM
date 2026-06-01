# 0021 — Credit Note + e-Way-Bill cancel/reverse (GST-portal encapsulation)

- **Type:** AFK
- **Source:** `docs/prd/material-management-system-prd.md` (module: CreditNote)
- **ADRs:** [0019](../adr/0019-invoice-fires-at-dispatch-hard-gate.md)
- **User stories:** financial parts of 96–99.

## What to build

The credit-note engine that all return/discrepancy flows call into (rather than touching GST APIs directly). `createCreditNote(againstInvoiceId, lines|full, reason)` + `postCreditNote`; **never modifies or cancels the original invoice** (Hard limit) — always a separate CN against it. CN value uses the **original SO unit price**, not inventory valuation. `cancelEWayBillForReturn(originalInvoiceId)` handles the within-24h portal cancel and the reverse-e-Way-Bill case outside that window. GST-portal interaction is encapsulated here (mocked at this stage). Demo: post a partial CN and a full CN against a fired invoice; assert the original is untouched; exercise both e-Way-Bill cancellation paths against a mock.

## Acceptance criteria

- [ ] CN posts against an original invoice without modifying or cancelling it.
- [ ] CN value uses the original SO unit price, not valuation.
- [ ] Within-24h e-Way-Bill cancellation vs reverse-generation handled correctly (mock).
- [ ] GST-portal calls are encapsulated in this module; other modules call this service, not GST APIs.
- [ ] External-behaviour tests cover partial/full CN, original-untouched, and both e-Way-Bill paths.

## Blocked by

- 0020 — Invoice-at-dispatch hard gate
