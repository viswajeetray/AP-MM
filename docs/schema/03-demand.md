# Schema Suggestions — Layer 3: Demand & allocation

**Consumed by issues:** [0010](../issues/0010-so-intake-silo-1.md), [0011](../issues/0011-manual-allocation-gate.md), [0012](../issues/0012-demand-tracks-forecast-iso-bts.md)
**ADRs:** [0002](../adr/0002-stock-state-is-storage-location.md), [0003](../adr/0003-manufacturing-always-bts-driven.md), [0004](../adr/0004-manual-stock-allocation-gate.md), [0008](../adr/0008-sell-prices-not-mastered.md), [0010](../adr/0010-customer-po-to-so-one-to-one.md), [0011](../adr/0011-master-data-first-intake.md), [0012](../adr/0012-two-silo-so-intake.md), [0016](../adr/0016-so-amendments-out-of-scope.md)

---

## SalesOrder + SOItem — `KEEP` header, `CHANGE` fulfilment semantics

Keep the header (one customer, one plant, customer-PO fields) and `SOItem` lines. The deltas are about *how lines get fulfilled* and *where price comes from*.

- **KEEP** `customerPONumber/Date/DueDate`, `executionSource`, `forecastId`, `assuredFromInternalSOId`. **One PO → one SO, one ship-to** ([ADR 0010](../adr/0010-customer-po-to-so-one-to-one.md)).
- **CHANGE `SOItem.fulfillmentRoute` semantics:** for a **manufactured FERT**, the route is **`STOCK_ALLOCATION`** (allocate from stock) and the shortfall goes to a per-line **`ON_HOLD`** state — it must **not** resolve to `MANUFACTURING` ([ADR 0003](../adr/0003-manufacturing-always-bts-driven.md): a SO never spawns an MO). **DROP `SOItem.manufacturingOrderId`** — the BTS-stock→SO link is via allocation, not MO ownership. `MANUFACTURING`/`SUBCONTRACT` remain valid routes only for BTS-MO-driven lines, never SO lines.
- **CHANGE pricing:** unit prices come **verbatim from the customer PO / Excel** ([ADR 0008](../adr/0008-sell-prices-not-mastered.md)); record them as `PricingCondition` rows (P6) on the `SOItem` — there is **no price-master lookup and no mismatch check**.
- **KEEP `PartnerFunction`** with **frozen address snapshots** ([ADR 0010](../adr/0010-customer-po-to-so-one-to-one.md)): SOLD_TO/SHIP_TO/BILL_TO/PAYER; GST keyed off **ship-to** state vs Autoplant plant state.
- **CHANGE lifecycle:** header `DRAFT → CONFIRMED → IN_PROGRESS → READY_FOR_DISPATCH → DISPATCHED → CLOSED`; per-line states by type incl. `ON_HOLD` (FERT shortfall), `ALLOCATION_PENDING`, `PROCURING`, `DIRECT_INVOICE` (service). **No amendment workflow** ([ADR 0016](../adr/0016-so-amendments-out-of-scope.md)) — a change is a cancel or a new PO; do not add amend/partial-edit columns.
- **Invariant (DB-enforced):** `SOItem @@unique([salesOrderId, lineNo])`; addresses captured on `PartnerFunction` are immutable snapshots.
- **Invariant (service-enforced):** intake hard-stops on a missing customer/product — no inline create ([ADR 0011](../adr/0011-master-data-first-intake.md)); `confirmSO()` has **no** procurement/manufacturing side-effects ([ADR 0004](../adr/0004-manual-stock-allocation-gate.md)).
- **TDD anchors:** extract `gstSplit(autoplantState, shipToState) → {igst | cgst+sgst}` — pure, red-test same-state vs cross-state. Extract `rollupHeaderState(lineStates[]) → headerState` — pure, red-test "all ready", "some pending", "all dispatched". Test intake hard-stop and price-passthrough against in-memory master + SO repos.

### SO intake staging (`SOUploadBatch` / `SOStagingRow`) — `KEEP`

Keep for Silo 1 (Excel). For Silo 2 (AI, issue 0028) the staging rows hold the AI cross-check + per-row review status; **no silent precedence** — every deviation is a manual-confirm row.

---

## SalesForecast + ForecastItem — `KEEP`, `CHANGE` post-approval behaviour

- **KEEP** the header/line + approval chain.
- **CHANGE (service):** an approved forecast goes **straight to budgeting/procurement** — **no allocation gate, no `StockReservation`, no MO** ([ADR 0004](../adr/0004-manual-stock-allocation-gate.md)). PRs spawn for the full forecast qty; obligations pre-load as ESTIMATED.
- **CHANGE:** forecast→real-SO cutover pivots on **budget approval**: before approval the forecast is superseded (SO runs its own cycle); after approval the system **appends** SO/PO refs onto the existing forecast-anchored `AccountAssignment` records.
- **TDD anchors:** test "approve forecast ⇒ zero reservations created, PRs created for full qty" against fakes (assert the reservation port was never called). Extract `cutover(forecastBudgetApproved, soQty, forecastQty) → {supersede | append, shortfallQty}` pure fn for the quantity-mismatch (shortfall/surplus) rules.

---

## InternalSalesOrder + InternalSOItem — `KEEP` + `ADD` ghost-ISO fields

- **KEEP** `type` (incl. `ASSURED_PO`/`SURESH_PO`), `convertedToSOId`, `InternalSOTypeMaster`.
- **ADD** `verbalCommitDate`, `promiseDate` (ghost-ISO management) and a recorded **variance-acknowledgment** on promotion ([CONTEXT.md] ISO section).
- **Invariant (service-enforced):** ISO is **dispatch-hard-gated** until promoted to a real SO; **every** promotion requires a recorded Sales-Manager variance ack (no threshold fly-through); at `promiseDate + 30d` force extend-or-fail. Internal SOs pass the **same allocation gate** as real SOs ([ADR 0004](../adr/0004-manual-stock-allocation-gate.md)).
- **TDD anchors:** extract `ghostIsoDecisionDue(promiseDate, today, graceDays=30) → bool` pure fn; red-test the boundary. Test the dispatch gate by asserting a dispatch attempt on an unpromoted ISO is rejected (fake dispatch service).

---

## BuildToStockPlan + BuildToStockPlanItem — `KEEP` + signals

- **KEEP** plan/line with `qtyTarget`/`qtyProduced`. **ADD** a `reserveLevel` and the configurable `shortfallTriggerPct` (default 40%, from Settings).
- **Invariant (service-enforced, [ADR 0003](../adr/0003-manufacturing-always-bts-driven.md)):** the BTS user **manually** creates each MO (no auto-spawn); qty rounds up to product MOQ; refill nudge fires only when `shortfall ≥ shortfallTriggerPct × productMOQ`; two approvals (Production-Head's-superior + Finance) before budgeting.
- **TDD anchors:** extract `refillSuggested(currentStock, reserveLevel, productMOQ, triggerPct) → bool` and `roundToMOQ(qty, productMOQ) → qty` — pure, red-test the threshold boundary and rounding. The three dashboard signals are read-models tested as projections.

---

## AccountAssignment — `CHANGE` (drop the split/pool capability)

This is the [ADR 0001](../adr/0001-strict-po-per-source-demand.md) delta on the demand side.

- **KEEP** the polymorphic *demand-ref* shape (`refTable/refId` → SOItem | ForecastItem | InternalSOItem | BuildToStockPlanItem) — it cleanly answers "this doc exists because of that demand".
- **DROP `costSharePct`** and any multi-row-per-parent splitting. A procurement parent (PR/RFQ/PO/GRN line) has **exactly one** source assignment.
- **Invariant (DB-enforced):** for procurement parents, `@@unique([parentTable, parentId])` (one source per parent), not just the old `(parentTable,parentId,refTable,refId)` tuple.
- **Invariant (service-enforced):** re-tag (ISO→SO promotion, diversion) repoints `refId` but never creates a second source on the same PO ([ADR 0001](../adr/0001-strict-po-per-source-demand.md)).
- **TDD anchors:** test `traceSourceForDoc(doc) → exactly one source` and that attempting to attach a second source to a PO throws. Re-tag is tested in diversion ([08](08-exceptions-and-special-lines.md)).

### Manual allocation gate (issue 0011) — behaviour over a `StockReservation` row

No new table beyond `StockReservation` ([01-spine.md](01-spine.md)). The gate is a **service**: assign from-stock (claim-tag) vs to-procure per line; FERT shortfall → `ON_HOLD`, trading-good shortfall → direct PR; inventory never rejects an SO.

- **TDD anchors:** extract `planAllocation(line, onHand) → {allocateQty, shortfallQty, shortfallRoute}` pure fn (FERT→ON_HOLD vs trading→PR); red-test each line type. Assert `confirmSO` triggers none of this (the gate does).

---

### Net deltas this layer makes

DROP: `SOItem.manufacturingOrderId`, `AccountAssignment.costSharePct`, amendment columns, price-master lookups. CHANGE: fulfilment-route semantics for FERT (→ ON_HOLD, never SO-spawned MO), forecast-skips-gate, reservation-at-gate-not-confirm. ADD: `ON_HOLD` line state, ghost-ISO dates + variance-ack, BTS `reserveLevel`/`shortfallTriggerPct`, one-source-per-parent uniqueness.
