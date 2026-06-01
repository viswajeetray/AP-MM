# ADR 0019: Invoice Fires at Dispatch as a Hard Gate (Goods Lines)

- **Status:** Accepted
- **Date:** 2026-05-29
- **Deciders:** Single owner / business stakeholder (Autoplant)

---

## Context

The outbound flow runs through a fixed staging sequence (Pick → Pack → Out-check → Delivery Note → … → Load + Gate-Exit/Movement 601 → Customer acknowledgment). A key question is *when* the Sales Invoice fires for goods lines — at dispatch, at customer acknowledgment, or in parallel — and whether invoicing blocks the physical movement. This determines the revenue-recognition trigger and the dispatch control flow.

## Decision

**For goods lines, Finance must generate the Sales Invoice before the truck is permitted to leave — invoicing is a hard, blocking gate at dispatch.**

- The invoice fires **at dispatch**, not at customer acknowledgment and not in parallel. Dispatch **waits on Finance** at this stage; the truck does not move until the invoice exists.
- **e-Way Bill rule (Autoplant's stated practice):** an e-Way Bill is generated **only when the item is a capex item AND the invoice value exceeds ₹50,000** (threshold configurable). Non-capex dispatches never get one; capex dispatches at or below ₹50k don't either. When required, the e-Way Bill is part of the same hard gate (truck blocked until generated). *This is narrower than strict Indian GST (which keys e-Way Bills off consignment value regardless of capex/consumable) — recorded as Autoplant's deliberate practice, not a compliance recommendation.*
- **Delivery granularity:** default is **single-shot dispatch** (all lines together when all are READY_FOR_DISPATCH); **partial dispatch is allowed but gated** on explicit Dispatch Head approval. The customer-master `acceptsPartialShipments` field is secondary to this approval gate.
- **Once fired, the invoice is locked** — reductions only happen via separate Credit Note documents, never in-place edits (this underpins all the customer-discrepancy financials: CN + new invoice that net to zero, never an edited original).

**Scope:** this resolves the invoice trigger **for goods lines only**. Genuinely-billed service lines (paid Installation/AMC at completion) and mixed goods+service SOs (combined vs split invoice; service GST recognised at completion, not dispatch) remain **open** — see CONTEXT.md Deferred questions. On-site assembly is non-billable and does not feature here.

## Alternatives Considered

### Alternative A — Invoice at customer acknowledgment (rejected)

- **Con:** delays revenue recognition until an event Autoplant doesn't control; goods would leave un-invoiced, weakening the GST/e-Way-Bill paper trail at the checkpost. Invoicing before the truck leaves keeps the documents traveling with the goods.

### Alternative B — Invoice in parallel (non-blocking) with dispatch (rejected)

- **Con:** a truck could leave before the invoice/e-Way Bill exists, creating a compliance and reconciliation gap. The hard gate guarantees the document precedes the movement.

### Alternative C — Editable/cancellable original invoice for corrections (rejected)

- **Con:** in-place invoice edits break GST reconciliation and audit immutability. The Credit-Note mechanism (original stays, CN adjusts) is GST-clean and is relied on throughout the discrepancy-return design.

## Consequences

### Positive

- **Clear revenue-recognition trigger** for goods (at dispatch) and a guaranteed document-before-movement paper trail.
- **Locked invoices** give a clean, GST-compliant basis for all discrepancy/return adjustments via Credit Notes.
- **Dispatch control flow is simple** — a single blocking checkpoint at stage 5.

### Negative

- **Dispatch throughput depends on Finance** being responsive at the gate; a Finance backlog stalls trucks.
- **The narrowed e-Way Bill rule diverges from strict GST** — a deliberate Autoplant practice that must be revisited if compliance posture changes.

### Neutral

- Staging timing (lazy default vs eager pre-pick) is a separate per-SO coordinator choice, independent of this gate.

## References

- `CONTEXT.md` → "Dispatch staging sequence (outbound WMS)" (stage 5)
- `CONTEXT.md` → "Sales Order Lifecycle" (dispatch granularity), "Customer-side discrepancy at receipt"
- Related: [ADR 0004](0004-manual-stock-allocation-gate.md), [ADR 0020](0020-inventory-stock-adjustment-sole-manual-qty-path.md)
