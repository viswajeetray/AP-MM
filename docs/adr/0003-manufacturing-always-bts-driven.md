# ADR 0003: Manufacturing Is Always BTS-Driven, Never Directly SO-Driven

- **Status:** Accepted
- **Date:** 2026-05-29
- **Deciders:** Single owner / business stakeholder (Autoplant)

---

## Context

A customer SO line may reference a manufactured FERT (e.g. GPS-100). When on-hand finished-goods stock is insufficient to fulfil that line, the system must decide what happens to the shortfall. The default ERP pattern is make-to-order: `confirmSO()` automatically explodes the BOM and spawns a Manufacturing Order (and its component PRs) tied to that SO.

Autoplant's real operation does not work this way. Manufacturing runs are planned and batched by a Build-to-Stock (BTS) user (Production Head in practice) against an aggregate shortfall pool, deliberately mixing real-SO demand with buffer-refill in a single run. Tying an MO to one SO would fragment production into uneconomic per-order runs and break the MOQ-rounding economics.

This decision determines where the `AccountAssignment` polymorphic FK on a Manufacturing Order points, and whether SO confirmation has manufacturing side-effects.

## Decision

**A customer SO never spawns a Manufacturing Order. Manufacturing is always BTS-driven.**

- For a manufactured-FERT SO line, the SO can only **allocate from existing finished-goods stock** at the allocation gate. If on-hand is insufficient, the line is parked in **ON_HOLD** — it does **not** spawn a PR or MO.
- The **BTS user** sees the aggregate manufactured-FERT shortfall pool (every ON_HOLD line, with required-by date and qty, grouped by product) and **manually creates a BTS order** for a quantity that may be larger, smaller, or equal to the pool. That BTS order spawns the MO, which follows the normal flow (BOM explosion → component PRs → RFQ → vendor POs → GRN → MO consumes components → FERT lands in stock).
- Once fresh FERTs are in stock, the BTS user **manually picks which ON_HOLD SO lines receive how much**. There is no automatic FIFO or required-by-date allocation.
- **The MO's `AccountAssignment` FK always points at the BTS-pool record** (`refTable = BuildToStockPlanItem`), never at `SOItem` for manufactured products. The link from BTS-stock → SO is via allocation, not via MO ownership.

**Trading goods (HAWA) and services are exempt:** a trading-good SO line shortfall still spawns a direct PR through normal procurement; service lines go to direct-invoice with no procurement.

## Alternatives Considered

### Alternative A — Make-to-order: SO shortfall auto-spawns an MO (rejected)

- **Pro:** standard ERP; direct SO→MO traceability; automatic.
- **Con:** fragments production into per-SO runs, defeating MOQ batching; cannot mix real demand with buffer refill in one run; `AccountAssignment` on the MO becomes polymorphic-shared the moment one MO serves several SOs.

### Alternative B — Hybrid: small SOs allocate from BTS, large SOs spawn dedicated MOs (rejected)

- **Con:** two manufacturing-trigger models in parallel; routing logic by SO size; doubles the testing surface; splits the operator mental model.

## Consequences

### Positive

- **MO ownership is unambiguous** — always the BTS pool, a flat FK, never a per-SO polymorphic tangle.
- **Production economics are preserved** — runs are batched at MOQ, mixing demand sources freely.
- **SO confirmation has no manufacturing side-effects** — `confirmSO()` does not spawn StockReservation + PR + MO in one transaction (see [ADR 0004](0004-manual-stock-allocation-gate.md)).

### Negative

- **No system-enforced delivery promise** on a manufactured-FERT SO line — if the pool clears slowly, the SO sits ON_HOLD. Sales manages the customer relationship offline; the system stores nothing forward-looking in v1.
- **Delivery-date estimation is manual** (vendor lead times + in-house dispatch estimate), communicated offline.

### Neutral

- Components procured for BTS MOs are general-purpose inventory; any MO can consume them.
- Future SLA-based stage tracking can layer on top via StatusHistory per-stage timestamps without restructuring.

## References

- `CONTEXT.md` → "Manufacturing is always BTS-driven — never directly customer-SO-driven"
- `CONTEXT.md` → "Build-to-Stock (BTS) plan — target setting and refill rules"
- Related: [ADR 0004](0004-manual-stock-allocation-gate.md), [ADR 0014](0014-generic-manufacturing-order-two-execution-paths.md)
