# 0020 — Invoice-at-dispatch hard gate + e-Way-Bill rule

- **Type:** AFK
- **Source:** `docs/prd/material-management-system-prd.md` (module: Invoice)
- **ADRs:** [0019](../adr/0019-invoice-fires-at-dispatch-hard-gate.md)
- **User stories:** 80, 81; 112 (NLAG).

## What to build

The blocking invoice gate inside dispatch. Finance must generate the Sales Invoice **before the truck is permitted to leave** — dispatch waits here. The invoice is **locked once fired** (Hard limit); reductions only ever via separate Credit Notes (0021). e-Way Bill generated **only when the item is capex AND invoice value > ₹50,000** (threshold configurable), as part of the same hard gate. `fireReplacementInvoice` tags a REPLACEMENT_INVOICE linked to original + CN for GST grouping. Software-licence (NLAG) lines invoice off SO confirm rather than dispatch. Demo: try to gate-exit before invoice (blocked); fire invoice (truck released); capex >₹50k generates an e-Way Bill, non-capex does not.

## Acceptance criteria

- [ ] Truck/gate-exit is blocked until the Sales Invoice is fired.
- [ ] Invoice is immutable once fired (no in-place edits).
- [ ] e-Way Bill generated only when capex AND value > ₹50k (threshold from Settings); part of the hard gate.
- [ ] Replacement invoices are tagged + linked to original + CN.
- [ ] NLAG lines invoice at SO confirm.
- [ ] External-behaviour tests cover the blocking gate, immutability, e-Way-Bill rule, NLAG timing.

## Blocked by

- 0019 — Dispatch staging
