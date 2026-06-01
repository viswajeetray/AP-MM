# ADR 0011: Master-Data-First Intake (No Inline Master Creation)

- **Status:** Accepted
- **Date:** 2026-05-29
- **Deciders:** Single owner / business stakeholder (Autoplant)

---

## Context

When a customer PO is uploaded, its lines reference a customer and a set of products. Some ERPs let the intake screen create missing customers/products inline ("quick-create") so the order can be captured without leaving the screen. That convenience comes at the cost of half-populated master records and partial-commit edge cases on the intake row.

## Decision

**Intake assumes all referenced master data (customer, product) already exists. The intake screen does not allow inline creation; missing masters hard-stop the upload.**

- **Missing customer:** intake is hard-stopped. The sales user completes the dedicated customer-master creation flow (name, GSTIN, addresses, payment terms, etc.), then returns to upload the PO. Saving the customer auto-creates its Virtual Parking Spot (see [ADR 0009](0009-virtual-parking-spots-and-stock-invariant.md)).
- **Missing product** (a PO line's part code maps to no product even after AI matching): the sales/admin user first adds the product to the master with full fields (material type, BOM if FERT, vendor sources, etc.), then re-runs intake.
- **By design the intake screen never "skips" or "partial-commits" a row** — every customer line resolves to a known product before commit is attempted.
- The rule **assumes the case "PO references a product we genuinely don't sell and won't add" never arises** — Autoplant's CRM discipline ensures customers only send POs for agreed items. If it ever arose, sales handles it via CRM (substitute / decline), not through this IMS.

## Alternatives Considered

### Alternative A — Inline quick-create of customer/product at intake (rejected)

- **Pro:** fewer screen switches; faster capture.
- **Con:** produces half-populated master records (missing GSTIN, payment terms, BOM, vendor sources); forces the intake screen to handle partial-commit and skip-row states; pushes master-data governance into a transactional screen.

### Alternative B — Allow skip-row / partial commit, resolve later (rejected)

- **Con:** an SO with unresolved lines carries ambiguous demand downstream (allocation, procurement); the deferred resolution becomes a hidden backlog. Hard-stop keeps every committed SO fully resolved.

## Consequences

### Positive

- **Every committed SO is fully resolved** — clean demand for allocation and procurement.
- **Master records are always complete** (created through their proper flows with full fields).
- **The intake screen is simple** — no skip/partial-commit branches.

### Negative

- **A missing master interrupts intake** with a context switch to the master-creation flow before the user can proceed.

### Neutral

- **Authority for customer-master creation** (any sales user vs admin/sales-manager only) is deferred — see CONTEXT.md Deferred questions.

## References

- `CONTEXT.md` → "Master-data-first rule for intake"
- Related: [ADR 0009](0009-virtual-parking-spots-and-stock-invariant.md), [ADR 0012](0012-two-silo-so-intake.md)
