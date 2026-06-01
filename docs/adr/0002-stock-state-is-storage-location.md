# ADR 0002: Stock State IS Storage Location (Single Flat Location Dimension)

- **Status:** Accepted
- **Date:** 2026-05-29
- **Deciders:** Single owner / business stakeholder (Autoplant)

---

## Context

Every unit of stock in AP-IMS must live *somewhere* at every instant — never null, never lost. The system needs to model not just sellable on-hand stock but also goods in QC, goods staged for dispatch, damaged units, units misplaced inside the warehouse, units physically at a vendor or subcontractor, and units already dispatched but not yet acknowledged by a customer.

Two structural designs were available:

1. **Two-layer model** — a `physicalState` axis (in-warehouse / damaged / in-transit) crossed with a `status` axis (available / quarantine / allocated / blocked). A unit is a `(state, status)` tuple.
2. **Single flat location dimension** — a unit sits in exactly one warehouse at any instant; the warehouse *is* the state. Some warehouses are physical, some are virtual (the stock isn't in an operable Autoplant location but is still on the books so quantity *and* provenance survive).

This decision determines how stock quantity, valuation, and provenance are queried everywhere in the system — GRN, MO consumption, dispatch, write-off, diversion, returns.

## Decision

**Autoplant adopts the single flat location dimension: a unit's stock state IS its storage location, mutually exclusive — a unit sits in exactly one warehouse at any instant.**

- **Physical (real) warehouses:** Main WH (sellable "Available"), Quarantine WH (inbound awaiting QC), Packing/Staging zone (picked & staged for outbound), Repair Zone (repair-inbound), Scrap WH (unrecoverable).
- **Virtual warehouses** (good not in an operable location but tracked so quantity + provenance survive): Damaged WH, Short WH (internally unfindable/misplaced), Vendor-Short WH (vendor-attributable shortage), and the vendor/customer Virtual Parking Spots (see [ADR 0009](0009-virtual-parking-spots-and-stock-invariant.md)).
- **Reservation is a claim-tag, NOT a location.** "Allocated" and "Blocked" do **not** move a unit into a virtual warehouse. A unit allocated to an SO stays physically in its Main WH bin and merely carries an `allocated-to-SOxxx` (or `blocked`) tag. **Location = where it physically is; claim = who it's promised to** — two separate axes. The unit only changes *location* when physically picked into the Staging zone.

## Alternatives Considered

### Alternative A — Two-layer (physicalState × status) model (rejected)

- **Pro:** matches some WMS textbooks; "allocated" and "damaged" are orthogonal in theory.
- **Con:** the cross-product produces nonsensical/never-used cells; quantity-by-location queries must aggregate across two axes; the model invites the bug where a bin reads empty while a unit physically sits in it (because "allocated" was modelled as a location move). Autoplant naturally reasons about stock as "which warehouse is it in," so the two-layer model fights the mental model.

### Alternative B — Reservation as a location move (rejected)

Move allocated/blocked units into an "Allocated WH". **Rejected** because it breaks the bin rules (1 SKU = 1 storage location, putaway/pick): the recorded location would stop matching where the unit physically sits, so a bin would read empty while the unit is still in it.

## Consequences

### Positive

- **One question to answer everywhere:** "which warehouse is this unit in?" — quantity, valuation, and provenance all key off a single dimension.
- **The invariant is enforceable:** every unit always has a non-null location; nothing is silently discarded. Damaged/short/lost units retain full provenance (as-built BOM snapshot, serial/batch, source MO/PO/SO ref) until an Inventory Stock Adjustment resolves them.
- **Bin rules stay honest:** recorded location always matches physical placement because reservation is a tag, not a move.

### Negative

- **Reservation lives on a second axis** (claim-tag), so "available to promise" must subtract tagged-but-still-in-Main-WH units — a join, not a single location filter.

### Neutral

- Virtual warehouses are first-class rows in the same warehouse table as physical ones; code does not special-case "virtual" except where physicality matters (bin assignment, picking).

## References

- `CONTEXT.md` → "Stock location model — every unit lives in a warehouse (real or virtual)"
- `CONTEXT.md` → "Virtual Parking Spot"
- Related: [ADR 0009](0009-virtual-parking-spots-and-stock-invariant.md), [ADR 0020](0020-inventory-stock-adjustment-sole-manual-qty-path.md)
