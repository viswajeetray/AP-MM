# ADR 0009: Virtual Parking Spots & the "Every Unit Lives Somewhere" Invariant

- **Status:** Accepted
- **Date:** 2026-05-29
- **Deciders:** Single owner / business stakeholder (Autoplant)

---

## Context

Stock is not always physically inside an Autoplant warehouse: goods may still be at a vendor (not yet delivered), at a subcontractor (being worked on), or already dispatched to a customer (not yet acknowledged as received). The core stock invariant (see [ADR 0002](0002-stock-state-is-storage-location.md)) requires that **every unit lives somewhere at every instant — never null, never lost.** The system needs somewhere to "park" stock that has left or not yet entered a physical Autoplant location.

## Decision

**Every vendor and every customer has exactly one Virtual Parking Spot — a pretend storage location that holds stock not physically inside an Autoplant warehouse.**

- **Auto-created as a side-effect** of saving the vendor/customer master record. There is no separate "create parking spot" step.
- **Never deleted.** When a vendor/customer is retired they are marked inactive (so they drop out of new-transaction pickers), but the parking spot remains so historical documents stay readable.
- **No lightweight/ephemeral mode** — one-off or rarely-used vendors and customers get the same treatment.
- Parking spots are virtual warehouses in the single-location model: goods in-transit from a vendor, at a subcontractor (e.g. SL-VEN-METALFAB), or dispatched-but-not-yet-acknowledged by a customer live here, preserving both quantity and provenance.

This is what makes movement postings honest: Movement 541 (components to subcontractor), Movement 542 (output back), and Movement 601 (dispatch to customer) all move stock *between* real and virtual warehouses rather than letting it vanish. Dropship records two near-simultaneous paper movements through Autoplant's books (vendor spot → Autoplant → customer spot) without any physical Airoli movement.

## Alternatives Considered

### Alternative A — Null/in-transit flag instead of a parking location (rejected)

- **Con:** breaks the "never null" invariant; in-transit stock loses its provenance and location; reconciliation and audit become guesswork.

### Alternative B — One shared "external" parking warehouse for all vendors/customers (rejected)

- **Con:** loses per-party attribution (which vendor still owes us this stock; which customer hasn't acknowledged); reconciliation against a specific vendor PO or customer DN becomes a filter over a giant commingled bucket.

### Alternative C — Lazily create parking spots only when first needed (rejected)

- **Con:** introduces a "does the spot exist yet?" branch on every movement; auto-creating at master-save makes the spot an invariant guarantee, not a runtime check.

## Consequences

### Positive

- **The stock invariant holds end-to-end** — in-transit and at-subcontractor goods are tracked with full provenance.
- **Movement postings and the audit trail stay honest** (541 / 542 / 601, dropship double-move).
- **Per-party reconciliation is a simple filter** on that party's spot.

### Negative

- **Master tables carry an always-present spot** even for one-off parties — a small storage cost accepted for invariant simplicity.

### Neutral

- Distinct from Vendor-Short WH and internal Short WH (those track shortages/loss, not in-transit custody) — see [ADR 0002](0002-stock-state-is-storage-location.md).

## References

- `CONTEXT.md` → "Virtual Parking Spot"
- `CONTEXT.md` → "Dropship (direct vendor-to-customer shipment)"
- Related: [ADR 0002](0002-stock-state-is-storage-location.md)
