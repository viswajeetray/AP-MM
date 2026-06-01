# Schema Suggestions — Layer 8: Exceptions & special line types

**Consumed by issues:** [0023](../issues/0023-inventory-stock-adjustment.md), [0024](../issues/0024-stock-diversion.md), [0025](../issues/0025-customer-discrepancy-return.md), [0026](../issues/0026-warranty-repair.md), [0027](../issues/0027-special-line-types.md)
**ADRs:** [0002](../adr/0002-stock-state-is-storage-location.md), [0007](../adr/0007-inventory-valuation-moving-average-default.md), [0017](../adr/0017-stock-diversion-distinct-document.md), [0019](../adr/0019-invoice-fires-at-dispatch-hard-gate.md), [0020](../adr/0020-inventory-stock-adjustment-sole-manual-qty-path.md)

---

## Inventory Stock Adjustment (issue 0023) — `CHANGE` `WarehouseAdjustment`

Old `WarehouseAdjustment` + `AdjustmentReason {STOCK_COUNT, DAMAGE, EXPIRY, THEFT, SHRINKAGE, CYCLE_COUNT, RECONCILIATION}` is the right home but under-scoped. [ADR 0020](../adr/0020-inventory-stock-adjustment-sole-manual-qty-path.md) makes it the **sole** manual qty path.

- **EXTEND `AdjustmentReason`:** add `RETURN_TO_VENDOR`, `WRITE_OFF`/`SCRAP`, `PHYSICAL_COUNT`, `PRODUCTION_LOSS`, `MO_CANCELLATION_LOSS`, `WRONG_PICK_DISPATCH_CORRECTION`, `WARRANTY_LOSS`. Make reasons **config rows** (Settings-extensible), each with a `hasCashflowEffect` flag.
- **ADD:** `referenceDocType`/`referenceDocId` (e.g. original PO for RTV), `financialImpact` (auto = qty × current valuation, [ADR 0007](../adr/0007-inventory-valuation-moving-average-default.md)), and a link to a **reverse-direction `PaymentObligation`** for refund reasons.
- **Invariant (DB-enforced):** **append-only** — no update/delete path; a correction is a *new* adjustment referencing the wrong one.
- **Invariant (service-enforced):** every adjustment needs approval (value-cliff, [ADR 0006](../adr/0006-value-cliff-approval-thresholds.md)); cashflow reasons also route Finance; all manual qty changes elsewhere route **through this module** (never a direct `ProductWarehouseStock` write).
- **TDD anchors:** extract `adjustmentImpact(qtyDelta, valuationRate) → value` and `needsFinance(reason) → bool` (pure). Assert a wrong-pick correction in [0025] is filed **via this service** (spy the adjustment port, not a stock-table mutation). Assert append-only (edit attempt throws).

---

## StockDiversion (issue 0024) — `KEEP` + configurable chain & rules

Old `StockDiversion` already exists with source/dest, obligation/transport deltas, `cascadeBatchId`, approval ref — good. Align to [ADR 0017](../adr/0017-stock-diversion-distinct-document.md).

- **KEEP** the document + `ObligationShiftEvent` audit. **ADD** the mandatory **new freight for the target** at initiation and the configurable `initiator_roles` / `approver_chain` / `approval_threshold_pct` (Settings).
- **Invariant (service-enforced, [ADR 0017](../adr/0017-stock-diversion-distinct-document.md)):** never a silent edit — always this doc; below-threshold auto-passes; on approve → AccountAssignment **re-tag** (row-split for partial, single-source preserved — [03-demand.md](03-demand.md)), two-sided budget re-map, source line returns to its upstream wait-state (FERT→ON_HOLD, trading→ALLOCATION_PENDING), quote-validity-aware re-procurement; over-CAP on target **proceeds + flags** (not blocked); **blocked after Movement 601**, for service lines, and for upstream artefacts (PR/PO/SCO/WIP).
- **TDD anchors:** extract `diversionAllowed(line, dispatchState, lineType) → bool` (false after 601 / service / upstream) — pure, red-test each block. Extract `splitObligations(obligations, divertQty, totalQty) → {sourceShare, targetShare}` — pure, red-test partial split. Assert re-tag never creates a second source on a PO.

---

## CustomerDiscrepancyReturn (issue 0025) — `ADD`

Not in old schema. One doc, four types, universal gate.

- **ADD `CustomerDiscrepancyReturn`**: `parentSOId`, `parentDNId`, `type ∈ {SHORT_RECEIPT, DAMAGE_AT_RECEIPT, WRONG_ITEM, FULL_REFUSAL}`, approval ref, sub-track outcome refs (CN id, replacement DN id, adjustment id). **No `faultAttribution` field** ([CONTEXT.md] — customer-fault claims refused at intake).
- **Invariant (service-enforced):** **universal Sales-Manager approval before any sub-track fires** — explicit exception to value-cliff tiering ([ADR 0006](../adr/0006-value-cliff-approval-thresholds.md)); approver role configurable. Sub-tracks orchestrate `CreditNoteService`, `postMovement` (Damaged/Quarantine **locations**, [ADR 0002](../adr/0002-stock-state-is-storage-location.md)), and `InventoryStockAdjustmentService` (`WRONG_PICK_DISPATCH_CORRECTION`). CN uses original SO price; original invoice never edited; CN + replacement-invoice net to zero.
- **TDD anchors:** extract `subTracksFor(type) → trackList` pure fn; red-test each of the 4 types. Assert open→PENDING fires nothing; approval fires the configured sub-tracks (spy the CN/movement/adjustment ports); wrong-item fires both sub-tracks + the auto-adjustment. Assert there is no faultAttribution input.

---

## WarrantyRepair / RepairPO (issue 0026) — `ADD`

Not in old schema.

- **ADD `RepairPO`**: customer ref, unit serial, original-sale link, defect, `pricingMode ∈ {WARRANTY, OUT_OF_WARRANTY}`, state field, outcome, capex charge-toggle. Inbound is **custody-only**: customer-owned, **no valuation**, **no bin**, **skips Quarantine/QC**, lands in **Repair Zone** location.
- **State machine (decision-encoding suggestion, from the PRD):**
  ```
  OPENED → DIAGNOSED
    → (OOW)      AWAITING_QUOTE_ACCEPT → IN_REPAIR
    → (WARRANTY) IN_REPAIR
  IN_REPAIR → completeRepair(REPAIRED) → AWAITING_OUTBOUND    → DISPATCHED → CLOSED
  IN_REPAIR → completeRepair(REPLACED) → AWAITING_REPLACEMENT → DISPATCHED → CLOSED
  # CAPEX + OOW: setCapexChargeToggle(charge) required before the dispatch gate.
  ```
- **Invariant (service-enforced):** WARRANTY repaired/replaced fire **no CN/invoice** (replacement books a warranty-loss P&L at current valuation, [ADR 0007](../adr/0007-inventory-valuation-moving-average-default.md)); OOW+OPEX always bills a Service Invoice at return; OOW+CAPEX requires the charge/absorb toggle (configurable approver) before the invoice gate; customer-owned units are never valuated while in custody.
- **Invariant (DB-enforced):** a Repair-Zone unit is either customer-owned (no valuation) or Autoplant-owned (valuated) — no ambiguity (Repair PO is external-only).
- **TDD anchors:** the state machine is the prime target — `nextRepairState(current, event, pricingMode, isCapex) → state | error`; red-test illegal transitions (acceptQuote when WARRANTY), capex-toggle-before-dispatch, both outcomes. Assert custody inbound posts no valuation.

---

## Special line types (issue 0027) — mostly `ItemCategory` config + flags

No heavy new entities — lean on `MaterialType`/`ItemCategory` config + line flags.

- **Service (DIEN):** `SOItem` carries `confirmedById`/`confirmedAt` + partial-completion qty; route `DIRECT_INVOICE`. No inventory.
- **Software (NLAG):** invoices at SO confirm (no issuance state).
- **Demo (UNBW):** central non-valuated pool; convert-to-sale flips UNBW→FERT at standard cost with Sales-Manager approval, **serial preserved**. Model the outcome as an adjustment/movement, not a new doc.
- **On-site assembly:** a **non-billable boolean flag** on the order — no service line, no price, no gate; interior serialized units still pass the production gate.
- **Dropship:** record **two paper movements** (vendor spot → Autoplant books → customer spot) and two GST sales; capture both legal seller/buyer state and physical ship-from/ship-to on the SO/PO line.
- **Invariant (service-enforced):** each behaves per its `MaterialType`-derived capabilities ([02-masters.md](02-masters.md)); dropship keeps the stock-always-somewhere invariant via the two movements.
- **TDD anchors:** extract `serviceLineComplete(confirmedById, deliveredQty, orderedQty) → {complete | partial}`; `demoOutcome(action) → {RETURN | WRITE_OFF | CONVERT}` effects. Assert dropship posts exactly two balanced movements (fake movement port) and the parking-spot invariant holds.

---

### Net deltas this layer makes

EXTEND: `AdjustmentReason` + cashflow flag + reverse-obligation + append-only. ADD: `CustomerDiscrepancyReturn` (no faultAttribution), `RepairPO` + state machine, dropship dual-movement, on-site flag. KEEP: `StockDiversion` (add configurable chain/threshold), demo/service/software via config.
