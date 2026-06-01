# ADR 0004: Manual Stock Allocation Gate (No Auto-Reservation, No SO-to-SO Race)

- **Status:** Accepted
- **Date:** 2026-05-29
- **Deciders:** Single owner / business stakeholder (Autoplant)

---

## Context

When an SO is confirmed, the system must decide which existing stock units (if any) are committed to it and what is sent to procurement. The textbook ERP pattern reserves stock automatically at confirm time, often FIFO or by a priority-customer field, inside the same transaction that spawns PRs and MOs.

Autoplant wants a deliberate human in this loop. Stock is scarce and demand tracks compete (real SOs, ISOs, forecasts, BTS). An automatic race would commit stock without operational judgment and would make `confirmSO()` a heavy side-effecting transaction.

## Decision

**Stock allocation is a manual gate, not automatic at SO confirm. There is no FIFO race, no priority-customer field, no embedded auto-reservation policy.**

- After an SO is CONFIRMED it enters a **manual allocation gate**. An admin / inventory-executive explicitly assigns from-stock vs to-be-procured per line. Only after this human step may the SO proceed into RFQ, budgeting, and procurement.
- **`confirmSO()` does NOT spawn StockReservation + PR + MO in one transaction.** Those spawn *after* the allocation gate, driven by the inventory executive's decisions.
- **Inventory never rejects an SO.** The gate may push out the delivery date (late delivery is acceptable) but never refuses an SO for low stock or long lead time. There is no CANNOT_FULFILL state.
- **Approved Sales Forecasts do NOT pass through the allocation gate.** A forecast is speculative — no real stock is reserved against it. An approved forecast goes **directly to budgeting/procurement**: PaymentObligation estimates pre-load for Finance, and PRs spawn for the full forecast quantity. Nothing earmarks against on-hand stock and no MO auto-spawns.
- **Internal SOs (all types, incl. SURESH_PO) DO pass through the same gate** as real SOs — real stock *can* be reserved against a verbal commitment (Autoplant accepts the speculation risk; the Ghost-ISO mechanism releases it if the paper PO never arrives).

## Alternatives Considered

### Alternative A — Auto-reserve at confirm (FIFO / priority field) (rejected)

- **Pro:** zero human latency; standard ERP.
- **Con:** commits scarce stock without operational judgment; `confirmSO()` becomes a heavy multi-entity transaction; an SO-to-SO race makes allocation outcomes depend on confirm-order timing rather than business priority.

### Alternative B — Auto-reserve but allow manual override (rejected)

- **Con:** the override becomes the norm in a stock-scarce shop, so the auto-reservation is wasted work that must constantly be unwound; the StockReservation churn pollutes the audit trail.

## Consequences

### Positive

- **Human judgment governs scarce stock**; competing demand tracks are reconciled deliberately.
- **`confirmSO()` is lightweight** — a sales-side commit, not a procurement/manufacturing trigger.
- **Forecast vs SO are cleanly separated** — speculative demand never sterilises real on-hand stock.

### Negative

- **A manual step adds latency** between confirm and procurement; throughput depends on the inventory executive working the queue.
- **Allocation-gate UI/queue mechanics are non-trivial** (partial fulfilment capture, splits across SOs, when the BTS pool is pulled in) — explicitly deferred for later design.

### Neutral

- Forecast → real-SO cutover hinges on **budget approval** as the pivot: before budget approval the forecast is superseded and the SO runs its normal cycle; after budget approval the procurement train has left and the system appends the SO/PO refs onto the existing forecast-anchored records.

## References

- `CONTEXT.md` → "Stock Allocation — manual gate, no SO-to-SO race"
- `CONTEXT.md` → "Inventory Stock Adjustment ... Approved InternalSOs ... go through the same allocation gate"
- Related: [ADR 0003](0003-manufacturing-always-bts-driven.md), [ADR 0019](0019-invoice-fires-at-dispatch-hard-gate.md)
