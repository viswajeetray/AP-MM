# ADR 0008: Sell Prices Are Not Mastered — Price Comes From the Customer PO

- **Status:** Accepted
- **Date:** 2026-05-29
- **Deciders:** Single owner / business stakeholder (Autoplant)

---

## Context

A typical ERP keeps a customer-facing price book: default list prices, per-customer negotiated tiers (PL-STANDARD-SELL, PL-ADANI-NEGOTIATED), and a price-mismatch check at order commit. The Phase 2 workflow guide assumed such a structure.

Autoplant's pricing strategy lives entirely outside the IMS — in the salesperson's head, in CRM, in offline negotiation. The system is the recorder of what was agreed, not the gatekeeper of it.

## Decision

**AP-IMS does not master sell prices. There is no list price, no per-customer price tier, no price master of any kind.**

- **Source of truth at SO commit:** the unit prices on an SO line come **directly from the customer's PO** (or, in Silo 1 Excel intake, whatever sales typed into the Excel — sales is committing to that figure).
- The system records the agreed price, computes GST / discounts / freight as separate line items off it, and stores the totals.
- **No price-mismatch check at SO commit** — there is no master to compare against, so no pricing override-approval flow exists.
- The `PricingCondition` table still exists, but it records the **agreed price on this SO** (with the tax / discount / freight breakdown), **not** lookups from a price master.
- The Phase 2 doc's "tier-priced GPS-100 picked ₹19,000 from PL-ADANI-NEGOTIATED instead of the Excel's ₹18,500" is **illustrative-only** and does not represent the design — the Excel/PO figure is what lands on the SO.

**Cost prices are in scope** (vendor purchase prices, BOM rollup, inventory valuation — see [ADR 0007](0007-inventory-valuation-moving-average-default.md)); only sell prices are excluded.

## Alternatives Considered

### Alternative A — Full price book with per-customer tiers and mismatch check (rejected)

- **Pro:** standard ERP; guards against under-pricing; enables automated quotes.
- **Con:** Autoplant negotiates offline in CRM; maintaining a parallel price master in the IMS would be perpetually stale and would create a spurious "mismatch" approval flow with no real master to anchor it. Whether a price is "fair" is a sales-management concern handled outside the system.

### Alternative B — Optional list price as a default, override-allowed (rejected)

- **Con:** even an advisory default invites drift and the temptation to add a mismatch gate later; cleaner to state plainly that the PO is the sole source.

## Consequences

### Positive

- **No stale price master to maintain**; the system can never disagree with the customer's PO.
- **No pricing override-approval flow** to build or operate.
- **GST/discount/freight remain computed line items**, derived off the agreed price.

### Negative

- **The system cannot detect under-pricing or pricing errors** — that risk is owned by sales management, outside the IMS.

### Neutral

- Credit-limit enforcement (see Customer Credit Limit) operates on agreed-price exposure totals, unaffected by the absence of a price master.

## References

- `CONTEXT.md` → "Sell Prices — not mastered in this system"
- Related: [ADR 0007](0007-inventory-valuation-moving-average-default.md)
