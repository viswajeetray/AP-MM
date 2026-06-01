# Schema Suggestions — Layer 6: Inbound (GRN, QC, batch/serial, discrepancy)

**Consumed by issues:** [0017](../issues/0017-goods-receipt-core.md), [0018](../issues/0018-grn-discrepancy-debit-note-rtv-3way-match.md)
**ADRs:** [0002](../adr/0002-stock-state-is-storage-location.md), [0007](../adr/0007-inventory-valuation-moving-average-default.md)

---

## GRN + GRNItem — `KEEP` + `ADD` staged lifecycle

Old `GRN`/`GRNItem` is sound (PO ref, received/accepted/rejected qty, dest/rejected location, rate/tax snapshot). Add the multi-stage WMS lifecycle as `statusCode` transitions (no stage skipped, configurable actor per stage — [CONTEXT.md] Goods Receipt).

- **ADD seed statuses + transitions:** `GATE_ENTRY → DOCK → PHYSICAL_RECEIPT → QUARANTINE → QC → QC_SIGNOFF → POSTED → (DISCREPANCY) → HANDLING_UNIT → PUTAWAY → AVAILABLE → AP_MATCH → SETTLED`.
- **CHANGE:** quarantined stock lands in the `QUARANTINE` **StorageLocation** (state-is-location, [ADR 0002](../adr/0002-stock-state-is-storage-location.md)) — **not** a `QI` stock-type. It is on the books but blocked from MO consumption *by virtue of its location*, not a flag.
- **Invariant (service-enforced):** stages run in order; GRN **posting** updates `POItem.receivedQty` and posts the valuation hit (Movement 101) at the current method ([ADR 0007](../adr/0007-inventory-valuation-moving-average-default.md)); rejected qty routes to a rejected/return location (Movement 101_REJ).
- **TDD anchors:** extract `canEnterStage(current, target, transitions) → bool`; red-test that a skip is rejected. Test "MO consumption cannot draw from QUARANTINE location" (fake stock query by location). Valuation post delegates to `postMovement`/`ValuationService` — fake and assert.

## QualityInspection + QualityInspectionResult — `KEEP`

- **KEEP** per-parameter pass/fail; `result ∈ {PENDING, PASS, FAIL, CONDITIONAL}`; `Hold` escalates to Quality Manager.
- **Invariant (service-enforced):** a `Hold` keeps the lot in QUARANTINE indefinitely until the (configurable) Quality Manager resolves it.
- **TDD anchors:** extract `lotOutcome(results[]) → PASS | FAIL | HOLD` from per-parameter results; red-test all-pass, any-fail, ambiguous→hold.

## Batch + SerialNo — `KEEP` + as-built snapshot

- **KEEP** `Batch` and `SerialNo` (status, current location, warranty/AMC expiry, customer trace).
- **CHANGE `SerialNo.currentStatus` to ride the location model:** status reflects lifecycle (IN_STOCK/ALLOCATED/DISPATCHED/DELIVERED/RETURNED/SCRAPPED) but the authoritative *where* is `currentStorageLocId`. Keep them consistent — location is truth.
- **ADD:** store the **as-built BOM snapshot** + source ref (MO for made FERT, PO for purchased, SO/DN for customer-returned) on the unit ([ADR 0013](../adr/0013-bom-versioning.md), [ADR 0002](../adr/0002-stock-state-is-storage-location.md) provenance) — permanent.
- **ADD:** a **production-completion** marker on the FERT serial (passed assembly→firmware→test) that Dispatch's pick gate checks ([07-outbound-finance.md](07-outbound-finance.md)).
- **Invariant (DB-enforced):** `SerialNo.serialNumber` unique; one current location.
- **TDD anchors:** assert a made-FERT serial carries its MO + as-built BOM after MO completion; assert provenance survives a move to DAMAGED.

---

## Short-receipt, Debit Note, RTV, 3-way match (issue 0018) — `ADD`

Old schema handles vendor return via `StockTransfer(RETURN_TO_VENDOR)` (Movement 122) but has no first-class Debit Note / Discrepancy Note / Delivery Challan.

- **ADD `DebitNote`** (against the vendor invoice/PO; reduces what Autoplant owes), **`DiscrepancyNote`** (or a flag on GRN), and **`DeliveryChallan`** (physical return doc). Reuse `StockTransfer`/Movement 122 for the physical RTV.
- **Invariant (service-enforced):** distinguish **partial GRN** (vendor will deliver balance → PO line stays open `qtyReceived/qtyPending`, **no** debit note) from **permanent short-receipt** (vendor won't fulfil → Discrepancy Note + Debit Note + Delivery Challan, PO line closes at usable qty). AP **3-way match** (PO + GRN + debit notes) pauses settlement on mismatch.
- **TDD anchors:** extract `classifyShort(orderedQty, receivedQty, vendorWillFulfilBalance) → PARTIAL | PERMANENT` pure fn; red-test both branches. Extract `threeWayMatch(po, grn, debitNotes) → {matched | varianceList}`; red-test a clean match and a quantity/price variance that pauses settlement.

---

### Net deltas this layer makes

ADD: staged GRN lifecycle seed, DebitNote/DiscrepancyNote/DeliveryChallan, as-built snapshot + production-completion marker on units. CHANGE: quarantine/QC as *locations* not stock-types. KEEP GRN/QI/Batch/Serial core.
