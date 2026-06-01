# ADR 0007: Inventory Valuation — Moving Average Default, Standard Cost Configurable

- **Status:** Accepted
- **Date:** 2026-05-29
- **Deciders:** Single owner / business stakeholder (Autoplant)

---

## Context

Stock sitting in any storage location carries a rupee value, used for write-offs, return-to-vendor refund reconciliation, MO consumption costing, and financial reports. The system must pick a valuation method. The common choices in Indian SMB accounting are Moving Average (Tally's default) and Standard Cost + variance.

## Decision

**Default valuation is Moving Average; Standard Cost + variance is a configurable, system-wide alternative.**

- **Moving Average (default):** every receipt re-averages the on-hand unit cost. All consumption (MO material-issue, dispatch, write-off) is valued at the current moving-average cost. This matches Tally's default behaviour, familiar to Indian SMB accounting.
- **Standard Cost (configurable alternative):** Finance can switch the system (in Settings) to standard-cost valuation, where Finance sets a per-product standard cost and the variance between actual purchase and standard is tracked in a separate variance ledger.
- **Switching method is a deliberate system-wide Settings change, not a per-product choice.**

This sits alongside the broader cost-price scope: vendor purchase prices (per-vendor-per-product), BOM cost rollup for manufactured FERTs, and inventory valuation. (Sell prices are explicitly out of scope — see [ADR 0008](0008-sell-prices-not-mastered.md).)

## Alternatives Considered

### Alternative A — FIFO / specific-lot valuation (rejected)

- **Pro:** precise lot-level cost.
- **Con:** unfamiliar to Autoplant's Tally-based accounting; heavier lot-tracking burden; the moving-average + serial/batch provenance already gives enough traceability for write-offs and refunds.

### Alternative B — Per-product choice of method (rejected)

- **Con:** mixing methods across products complicates consolidated financial reporting and reconciliation; a single system-wide method keeps the P&L coherent.

## Consequences

### Positive

- **Familiar to Autoplant's accountants** (Tally-aligned), reducing reconciliation friction.
- **Write-offs and return-to-vendor refunds get an automatic rupee impact** (`qty × current valuation`); refund expectation can be auto-computed from the original PO price.
- **Configurable escape hatch** to Standard Cost without a per-product migration.

### Negative

- **Moving-average re-computation on every receipt** must be transactionally correct under concurrent GRNs; a race could corrupt the average.
- **Method switch is heavy** — changing system-wide valuation mid-life requires a controlled cutover and variance-ledger initialisation.

### Neutral

- Inventory Stock Adjustment write-offs and diversions both read the current valuation; no separate valuation path is needed for those modules.

## References

- `CONTEXT.md` → "Sell Prices — not mastered in this system" (Cost prices ARE in scope, item 3: Inventory valuation)
- Related: [ADR 0008](0008-sell-prices-not-mastered.md), [ADR 0020](0020-inventory-stock-adjustment-sole-manual-qty-path.md)
