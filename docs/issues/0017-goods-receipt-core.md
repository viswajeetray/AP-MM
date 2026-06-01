# 0017 — Goods Receipt core (staged GRN, QC, batch/serial, valuation, putaway)

- **Type:** AFK
- **Source:** `docs/prd/material-management-system-prd.md` (module: GoodsReceipt, core)
- **ADRs:** [0002](../adr/0002-stock-state-is-storage-location.md), [0007](../adr/0007-inventory-valuation-moving-average-default.md)
- **User stories:** 69–74.

## What to build

The happy-path inbound WMS flow against a vendor PO. Staged GRN with no stage skipped and a configurable actor per stage: Gate Entry → Dock Assignment → Physical Receipt → Quarantine (on books, blocked from MO consumption) → QC Inspection (Accept / Reject / Hold; Hold escalates to Quality Manager) → QC Sign-off → GRN Posting (PO line received-qty update + valuation hit at current method via Movement 101) → Handling Unit → Putaway (suggest bin + confirm/override; **1-bin=1-SKU hard rule**, same-SKU-multi-batch allowed, nearest-empty spillover flagged for consolidation) → Available. Batch + SerialNo created when product flags require. Demo: receive a PO, pass QC, post GRN, putaway, and see stock Available with correct valuation.

## Acceptance criteria

- [ ] Stages run in order; none can be skipped; each stage has a configurable actor.
- [ ] Quarantined stock is on the books but blocked from MO consumption.
- [ ] QC Hold escalates to the Quality Manager; Accept/Reject recorded per lot/unit.
- [ ] GRN posting updates PO line received qty and posts valuation at the current method.
- [ ] Putaway honors 1-bin=1-SKU; spillover flagged for consolidation; bin recorded matches placement.
- [ ] Batch/SerialNo created per product flags.
- [ ] External-behaviour tests cover stage ordering, quarantine block, QC Hold escalation, valuation post, bin rules.

## Blocked by

- 0013 — Procurement backbone (strict per-source)
- 0002 — Stock-ledger tracer bullet
