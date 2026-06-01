# ADR 0020: Inventory Stock Adjustment as the Sole Manual Quantity-Correction Path

- **Status:** Accepted
- **Date:** 2026-05-29
- **Deciders:** Single owner / business stakeholder (Autoplant)

---

## Context

`qtyOnHand` changes through normal goods movements (GRN, dispatch, MO consumption). But real warehouses also need manual corrections: stock-take discrepancies, write-offs of damaged/expired units, and returns to vendors for refund. The system must decide whether these manual changes are scattered ad-hoc edits or funneled through a single controlled module — and how financial side-effects (some reasons move cash, some don't) are handled.

## Decision

**A single Inventory Stock Adjustment module is the only legitimate path to change `qtyOnHand` outside normal goods-movement postings.** Every adjustment carries a reason code, an approval, and a permanent audit record.

- **Triggering reasons** (each configured; some carry cashflow side-effects):
  - **Return to vendor** — surplus/unwanted stock sent back; vendor issues credit note/refund. **Cashflow side-effect:** the system tracks expected cash-in against the original PO and recognises it when Finance confirms receipt.
  - **Write-off / scrap** — damaged/expired/unusable units removed at zero book value. P&L hit, no cashflow.
  - **Physical count correction** — stock-take reconciliation. No cashflow.
  - **Production-loss, mo-cancellation-loss, wrong-pick-dispatch-correction, warranty-loss**, etc. — additional reason codes added in Settings as needs arise.
- **Approval on every adjustment** before posting; authority depends on reason and value (the same value-cliff framework, [ADR 0006](0006-value-cliff-approval-thresholds.md)). Cashflow-bearing adjustments route additionally through Finance.
- **Audit trail:** every adjustment records who, when, why (reason + free-text), before/after quantities, financial impact, and the linked reference doc. **Adjustments are non-deletable** — a wrong adjustment is corrected by a new adjustment entry.
- **Cashflow tracking:** refund-bearing reasons create a **reverse-direction PaymentObligation** (vendor → Autoplant), re-anchored to the actual receipt date when Finance confirms the credit hit the bank.
- **Financial impact is automatic** via current valuation (`qty × moving-average cost`, see [ADR 0007](0007-inventory-valuation-moving-average-default.md)).

This module is the convergence point for many flows: production loss and MO-cancellation loss, the wrong-pick stock-record correction on discrepancy returns, the damaged/short/scrap resolutions out of the virtual warehouses ([ADR 0002](0002-stock-state-is-storage-location.md)), and surplus disposal after forecast/ISO collapse.

## Alternatives Considered

### Alternative A — Ad-hoc inline quantity edits on the stock record (rejected)

- **Con:** no reason capture, no approval, no audit; financial side-effects (write-off P&L hit, refund cash-in) would be missed or hand-recorded; impossible to reconcile. A single controlled module is the only auditable approach.

### Alternative B — Separate modules per reason (write-off vs return vs count) (rejected)

- **Con:** duplicates the common machinery (approval, audit, valuation impact, reference linking) three-plus times and fragments the audit trail. One module with reason codes keeps adjustments uniform and centrally auditable.

### Alternative C — Allow deletion/editing of a wrong adjustment (rejected)

- **Con:** mutable financial-impacting records destroy the audit trail and GST/ledger reconciliation. Append-only correction (a new adjustment) preserves history.

## Consequences

### Positive

- **One auditable, approval-gated path** for all manual quantity corrections.
- **Financial side-effects are handled uniformly** (auto valuation impact; reverse PaymentObligation for refunds).
- **Append-only history** is reconciliation- and audit-friendly.

### Negative

- **Every manual correction incurs the approval+audit overhead** — even a small stock-take fix is a governed act, not a quick edit (accepted for traceability).

### Neutral

- The detailed mechanics of some upstream allocation/MO-side flows that *feed* adjustments (e.g. SO-cancellation MO handling after assembly start) remain TBD in CONTEXT.md.

## References

- `CONTEXT.md` → "Inventory Stock Adjustment (manual quantity correction with reason + approval)"
- Related: [ADR 0002](0002-stock-state-is-storage-location.md), [ADR 0006](0006-value-cliff-approval-thresholds.md), [ADR 0007](0007-inventory-valuation-moving-average-default.md)
