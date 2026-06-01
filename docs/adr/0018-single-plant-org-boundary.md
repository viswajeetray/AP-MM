# ADR 0018: Single-Plant Org Boundary (Schema-Ready, Multi-Plant Deferred)

- **Status:** Accepted
- **Date:** 2026-05-29
- **Deciders:** Single owner / business stakeholder (Autoplant)

---

## Context

Autoplant runs from one legal entity, one plant (Mumbai HO + Airoli warehouse), one bank account, with no expansion planned in the foreseeable future. ERP platforms often build multi-plant capability (inter-plant transfers, consolidated reports, plant-specific UIs) up front. The system must decide whether to build that now, ignore the dimension entirely, or preserve it cheaply for the future.

## Decision

**Build for a single plant; preserve the plant dimension in the schema as future-insurance but do not build any multi-plant features in v1.**

- The **plant dimension stays in the schema** where the model already says so, uniformly applied even though only one plant exists.
- **No multi-plant features are built:** no inter-plant transfers, no consolidated cross-plant reports, no plant-specific UIs.
- The **budget cycle is company-level**, not plant-level — one bank account = one CAP ceiling (see [ADR 0015](0015-annual-budget-cycle.md)). A PO's draw *can* be attributed to a plant for reporting later if multi-plant ever happens, but the cap itself is company-wide.
- **User roles stay plant-scoped from day one**; "plant scope" simply degenerates to "the single Mumbai plant" in v1.

## Alternatives Considered

### Alternative A — Full multi-plant capability now (rejected)

- **Con:** inter-plant transfers, consolidated reporting, and plant-scoped UIs are substantial build/test surface for a business with no expansion plan; speculative complexity that may never pay off.

### Alternative B — Drop the plant dimension entirely (rejected)

- **Con:** retro-fitting a plant dimension into a live transactional schema later would be a painful migration touching every stock, document, and role table. Keeping the (degenerate) dimension now is nearly free and avoids that.

## Consequences

### Positive

- **v1 stays lean** — no multi-plant feature cost.
- **Future expansion is not blocked at the data level** — the plant dimension already exists to build on.
- **Company-level budget matches the single-bank reality.**

### Negative

- **A latent, always-"Mumbai" plant field** adds minor schema noise that contributes nothing in v1 — accepted as cheap future-insurance.

### Neutral

- If multi-plant ever happens, a follow-up effort adds the transfer/report/UI features and may revisit company-vs-plant budgeting.

## References

- `CONTEXT.md` → "Org Boundary (single-plant, single-bank, no expansion planned)"
- Related: [ADR 0015](0015-annual-budget-cycle.md)
