# ADR 0016: Sales-Order Amendments Are Out of Scope (Cancel + New PO Only)

- **Status:** Accepted
- **Date:** 2026-05-29
- **Deciders:** Single owner / business stakeholder (Autoplant)

---

## Context

Many ERPs invest heavily in mid-flight SO amendment workflows: quantity bumps up/down, delivery-date pull-forward, line additions, ship-to changes, line-level partial cancellation. Each amendment path has to unwind or re-trigger downstream reservations, vendor POs, and budget obligations, which is a large surface area. The system must decide whether Autoplant's business actually needs these.

## Decision

**Mid-flight amendments to a confirmed Sales Order are not part of Autoplant's business flow and are not modelled.**

Only two real scenarios exist:

1. **Customer cancels the PO** → the SO is cancelled; downstream cleanup (reservations released, vendor POs cancelled or absorbed) follows the cancellation handler (see SO cancellation rules).
2. **Customer wants additional quantity** → the customer issues a **brand-new PO**, producing a brand-new SO through the standard intake → allocation → procurement flow. There is no "amend the original SO".

Consequently the system does **not** implement amendment workflows, partial cancellation, line-edit-after-confirm, or line-level ship-to splits.

## Alternatives Considered

### Alternative A — Full amendment workflow (qty/date/line edits after confirm) (rejected)

- **Pro:** flexible; matches big-ERP feature lists.
- **Con:** Autoplant does not operate this way; building amendment unwinding/re-triggering for reservations, vendor POs, and budget obligations is large, bug-prone surface area for scenarios that never occur. Cancel-and-new-PO covers the real cases cleanly.

### Alternative B — Support quantity-increase amendments only (rejected)

- **Con:** even a single amendment path requires mid-flight re-allocation and re-procurement logic; the customer-issues-a-new-PO route already handles "more quantity" without touching the original SO.

## Consequences

### Positive

- **Large workflow surface eliminated** — no amend/unwind/re-trigger logic to build or test.
- **Each SO is immutable after confirm** (sales-side), simplifying allocation, procurement, and audit reasoning.
- **Aligns with address snapshotting** ([ADR 0010](0010-customer-po-to-so-one-to-one.md)) — documents don't mutate after creation.

### Negative

- **A customer change-of-mind requires a full cancel + re-intake cycle** rather than an in-place edit — accepted, because it matches how Autoplant actually transacts.

### Neutral

- "Additional quantity" SOs are independent — they do not link back to or discount against the original SO.

## References

- `CONTEXT.md` → "Sales Order amendments — out of scope"
- Related: [ADR 0010](0010-customer-po-to-so-one-to-one.md)
