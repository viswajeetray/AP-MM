# ADR 0017: Stock Diversion as a Distinct Audited Document

- **Status:** Accepted
- **Date:** 2026-05-29
- **Deciders:** Single owner / business stakeholder (Autoplant)

---

## Context

Diverting stock already allocated to Customer A's SO over to Customer B's more-urgent SO is a real operational reality. The system must decide whether this is a silent in-place edit of allocation rows or a first-class, audited act — and how approval, budget re-mapping, freight, and re-procurement of A's now-unfulfilled line are handled.

## Decision

**Every diversion is a distinct `StockDiversionRequest` document — never a silent in-place edit of `AccountAssignment` rows.**

The record carries: source SO/line + qty, target SO/line, **new freight cost for the target destination (mandatory at initiation)**, reason, and the initiator/approver/decision/timestamp trail. It reuses the patterns settled elsewhere:

- **Configurable initiator + approver chain** (per [ADR 0005](0005-configurable-approver-roles.md)): `STOCK_DIVERSION.initiator_roles` (default Sales Manager) and `STOCK_DIVERSION.approver_chain` (default Sales Head + Finance Manager + Inventory Head), admin-overridable.
- **Threshold-driven approval skip:** `STOCK_DIVERSION.approval_threshold_pct` — `0` means every diversion needs the full chain; a higher value auto-passes diversions below the threshold.
- **On approval/auto-pass:** (a) `AccountAssignment` re-tag (polymorphic FK repoint, row-split for partials); (b) two-sided budget re-mapping (release A's diverted-portion obligations — paid ones shift attribution to B, unpaid ones release; re-debit B with new freight + incremental cost); (c) A's line returns upstream (FERT→ON_HOLD, trading→ALLOCATION_PENDING); (d) quote-expiry / re-RFQ trigger when A re-enters procurement; (e) A's customer-delay communication flagged.
- **Cascade allowed** (B→C), full chain kept in the trace; no hard cap, multi-diversion SOs surfaced for review.
- **Budget-bucket overflow on diversion is NOT a blocker** — it proceeds and is flagged for retroactive Finance reconciliation (more permissive than fresh procurement, to preserve an existing customer commitment).
- **Hard NO-diversion rules:** after Movement 601 (truck left — it's now return + re-ship, not diversion); service-type lines; upstream artefacts (in-flight PRs, vendor POs, SCOs, in-transit components, WIP — components are general-pool inventory, so no component-level diversion workflow is needed).

## Alternatives Considered

### Alternative A — Silent in-place re-tag of allocation rows (rejected)

- **Con:** no audit trail of who diverted what, when, and why; no place to capture the mandatory new freight or the approval decision; budget re-mapping would happen invisibly. A diversion moves money and customer commitments — it must be a recorded act.

### Alternative B — Block diversion when the target bucket exceeds CAP (rejected)

- **Con:** would strand stock away from the customer who needs it for a budget-math reason; Autoplant prefers stock to move and CAP excess to be reconciled at month-end. (Distinct from fresh procurement, which does face over-CAP escalation.)

## Consequences

### Positive

- **Full audit trail** for every diversion (initiator, approvers, reason, freight, budget impact).
- **Consistent with existing patterns** (configurable approvers, value thresholds, polymorphic re-tag).
- **A's unfulfilled line cleanly re-enters its upstream wait-state** with quote-validity-aware re-procurement.

### Negative

- **Diversion is heavier than an in-place edit** — a document, an approval chain (unless below threshold), and a two-sided budget event per act.

### Neutral

- Remaining diversion specifics (exact partial-split UX, cascade-review dashboard) are noted as follow-ups in CONTEXT.md.

## References

- `CONTEXT.md` → "Stock diversion — design recommendation (configurable, threshold-driven, audit-trailed)"
- `CONTEXT.md` → "Transportation / freight cost ... On stock diversion"
- Related: [ADR 0005](0005-configurable-approver-roles.md), [ADR 0015](0015-annual-budget-cycle.md), [ADR 0019](0019-invoice-fires-at-dispatch-hard-gate.md)
