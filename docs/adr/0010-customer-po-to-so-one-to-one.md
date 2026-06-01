# ADR 0010: Customer PO ↔ Sales Order Is One-to-One, Single Ship-To

- **Status:** Accepted
- **Date:** 2026-05-29
- **Deciders:** Single owner / business stakeholder (Autoplant)

---

## Context

The SO header must carry shipping and billing addresses and drive GST treatment (IGST vs CGST+SGST). The shape depends on whether one customer PO can fan out to multiple receiving plants, and on which address governs the tax split. Address data also changes over time in the customer master, raising the question of whether historical documents should reflect later edits.

## Decision

**A customer PO maps one-to-one to a Sales Order, and a single PO is always for one ship-to plant.**

- Customers raise **separate POs per receiving plant** — they never raise one PO asking Autoplant to ship to multiple of their plants.
- The SO header carries **one ship-to address** (the customer's receiving plant) and **one bill-to address** (typically corporate HQ, which may be a different city / state / GSTIN).
- **GST treatment is decided by comparing Autoplant's plant state to the ship-to plant's state** — *not* the bill-to state. (IGST when states differ; CGST+SGST when same.)
- **Address snapshots:** when an SO is created, ship-to and bill-to addresses are **frozen onto the document**. Later edits to the customer master never propagate backwards to existing documents.

This pairs with [ADR 0016](0016-so-amendments-out-of-scope.md) (no mid-flight amendments) and the master-data-first intake rule ([ADR 0011](0011-master-data-first-intake.md)).

## Alternatives Considered

### Alternative A — One PO fanning out to multiple ship-to plants (multi-line ship-to) (rejected)

- **Con:** Autoplant's customers do not operate this way; modelling per-line ship-to would add splitting logic, multi-destination freight, and GST-per-line complexity for a case that never occurs. The one-PO-per-plant reality keeps the header clean.

### Alternative B — GST keyed off bill-to state (rejected)

- **Con:** GST place-of-supply for goods follows the ship-to (delivery) location; keying off bill-to would mis-compute IGST/CGST+SGST when HQ and the receiving plant are in different states.

### Alternative C — Live address references (no snapshot) (rejected)

- **Con:** a later master edit would silently rewrite historical invoices and DNs, breaking audit and GST reconciliation. Snapshots preserve document immutability.

## Consequences

### Positive

- **Clean one-address SO header**; no multi-destination splitting.
- **Correct GST place-of-supply** via ship-to state comparison.
- **Historical documents are immutable** — master edits never rewrite the past.

### Negative

- **A genuinely multi-plant customer order requires multiple POs/SOs** — handled upstream by the customer raising separate POs, not by the system.

### Neutral

- The bill-to address (and its GSTIN) is still captured for invoicing, just not used for the tax-split decision.

## References

- `CONTEXT.md` → "Customer PO ↔ Sales Order shape"
- Related: [ADR 0011](0011-master-data-first-intake.md), [ADR 0016](0016-so-amendments-out-of-scope.md)
