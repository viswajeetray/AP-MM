# 0018 — GRN discrepancy: short-receipt, Debit Note / RTV, 3-way match

- **Type:** AFK
- **Source:** `docs/prd/material-management-system-prd.md` (module: GoodsReceipt, discrepancy)
- **ADRs:** [0002](../adr/0002-stock-state-is-storage-location.md)
- **User stories:** 75, 76.

## What to build

The exception side of inbound, on top of the GRN core. Distinguish the two short-receipt situations: **partial GRN** (vendor will deliver the balance later → PO line stays partially open, `qtyReceived/qtyPending`, no debit note) vs **permanent short-receipt** (vendor won't fulfil → Discrepancy Note + Debit Note against the vendor invoice + Delivery Challan for physical return; PO line closes at usable qty). Rejected-at-QC stock routes to a rejected/return location and returns to the vendor (Movement 122). AP 3-way match (PO + GRN + debit notes) pauses settlement on mismatch and routes to AP. Demo: receive 80 of 100 as partial (PO stays open) vs as permanent short (debit note + challan, PO closes); run a 3-way match with a mismatch.

## Acceptance criteria

- [ ] Partial GRN keeps the PO line open with pending qty and no debit note.
- [ ] Permanent short-receipt generates Discrepancy Note + Debit Note + Delivery Challan and closes the line at usable qty.
- [ ] Rejected stock returns to vendor via Movement 122 with provenance.
- [ ] 3-way match pauses settlement on PO/GRN/debit-note differences and routes to AP.
- [ ] External-behaviour tests cover partial-vs-permanent branch, debit-note/RTV, and 3-way-match mismatch.

## Blocked by

- 0017 — Goods Receipt core
