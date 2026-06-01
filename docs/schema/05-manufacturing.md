# Schema Suggestions — Layer 5: Manufacturing & subcontracting

**Consumed by issues:** [0015](../issues/0015-manufacturing-order-in-house.md), [0016](../issues/0016-subcontracting.md)
**ADRs:** [0003](../adr/0003-manufacturing-always-bts-driven.md), [0013](../adr/0013-bom-versioning.md), [0014](../adr/0014-generic-manufacturing-order-two-execution-paths.md)

---

## ManufacturingOrder + MOComponent — `KEEP` + `CHANGE` ownership

- **KEEP** the generic MO with `productionType ∈ {IN_HOUSE, SUBCONTRACT}` ([ADR 0014](../adr/0014-generic-manufacturing-order-two-execution-paths.md)) and `bomIdSnapshot` (recipe locked at creation, [ADR 0013](../adr/0013-bom-versioning.md)).
- **CHANGE (service, [ADR 0003](../adr/0003-manufacturing-always-bts-driven.md)):** an MO's `AccountAssignment` always points at a **`BuildToStockPlanItem`**, never an `SOItem`. A customer SO never spawns an MO. (Pairs with dropping `SOItem.manufacturingOrderId` — [03-demand.md](03-demand.md).)
- **KEEP** `statusCode` lifecycle `PLANNED → SUBMITTED → MATERIAL_ISSUED → IN_PROCESS → COMPLETED → CANCELLED`. Closure at yield-declaration is **final** — **do not** add a `REWORK`/`reopened` state ([ADR 0014](../adr/0014-generic-manufacturing-order-two-execution-paths.md)).
- **Invariant (DB-enforced):** `MOComponent @@unique([moId, lineNo])`; `bomIdSnapshot` is set and immutable once production starts.
- **Invariant (service-enforced):** in-flight MO never re-explodes; good-yield units become FERT with serial + **as-built BOM snapshot**; failed units + consumed components are written off via Inventory Stock Adjustment (`reason=production-loss`, [08](08-exceptions-and-special-lines.md)).
- **TDD anchors:** model the MO as a **state machine** and extract `nextMoState(current, event) → state | error` — red-test legal/illegal transitions and that COMPLETED is terminal. Extract `splitYield(planned, goodCount) → {goodFert, lossUnits}`; red-test imperfect yield (60 planned/55 good/5 loss). Assert `createMO` rejects an `SOItem` source.

## MaterialIssue / MaterialIssueItem / MaterialIssueSerial — `KEEP`

- **KEEP** issue header with `purpose` (`MO_CONSUMPTION` / `SUBCONTRACT_DISPATCH` / …), from/to location, serials.
- **Invariant (service-enforced):** issue posts **Movement 261** (IN_HOUSE: MAIN→WIP) or **Movement 541** (SUBCONTRACT: MAIN→vendor parking spot) behind a configurable approval gate (default Inventory Head, [ADR 0005](../adr/0005-configurable-approver-roles.md)).
- **TDD anchors:** assert the correct movement code per `productionType`; assert the issue blocks until approval (fake approval engine). The actual posting is delegated to `postMovement` ([01-spine.md](01-spine.md)) — fake that port and assert it's called with 261/541.

---

## SubcontractingOrder / SubcontractingReceipt — `KEEP` + leftover reconciliation

- **KEEP** `SCO` (vendor, MO ref, `jobworkRate`, payment schedule) and `SCR` (receipt qty).
- **ADD** a leftover-return movement-type seed row (code **TBD** — [CONTEXT.md] notes it) and the reconciliation: `sentQty − consumedInOutput − scrap = leftoverReturned`.
- **Invariant (service-enforced, [ADR 0014](../adr/0014-generic-manufacturing-order-two-execution-paths.md)):** Movement 541 blocks until the SCO **advance** is PAID (mirrors vendor-PO advance gating); output returns via **Movement 542**; **scrap stays at the vendor** (yield loss accepted — large discrepancies flagged, not blocked); usable leftover returns to MAIN.
- **TDD anchors:** extract `reconcileLeftover(sent, consumed, scrap) → {leftoverExpected, discrepancy}` pure fn; red-test exact balance, allowed scrap, and a large-discrepancy flag (warn, not throw). Assert 541 is gated on advance-PAID (fake payment + movement ports).

---

### Net deltas this layer makes

CHANGE: MO `AccountAssignment` is BTS-only (never SOItem); no rework state. ADD: leftover-return movement code + reconciliation; advance-gated 541. KEEP everything else.
