# ADR 0015: Annual Budget Cycle With Locked CAP Buckets (No Carry-Forward, Manual Release)

- **Status:** Accepted
- **Date:** 2026-05-29
- **Deciders:** Single owner / business stakeholder (Autoplant)

---

## Context

Procurement spend must be governed against a cash-outflow budget. The system needs a budgeting model: what period the buckets cover, who sets and locks them, what happens to unspent amounts, and how a cancelled PO's reserved budget is handled. Autoplant runs one bank account (see [ADR 0018](0018-single-plant-org-boundary.md)), so the budget is company-level, not plant-level.

## Decision

**The budget cycle is an annual exercise: twelve monthly CAP buckets per fiscal year, set once at FY start (April 1), company-level.**

- **Set once at FY start** with CAP amounts decided by Finance + CFO. CAPs may be revised, but only as part of the next year-end planning round — not casually mid-year.
- **No carry-forward** — unspent March CAP does not roll into the new April. Each FY is a clean slate.
- **Authority:** Finance Manager drafts CAPs (DRAFT); CFO approves and locks (LOCKED). Once LOCKED, only the CFO can re-open via an explicit "unlock with reason" action; procurement and ops can never edit CAPs.
- **PO straddling buckets:** when a PO's payment-term schedule spans multiple months, the system simulates **all** affected buckets at PO-raise time and surfaces the worst-hit one as a warning.
- **PO cancellation does NOT auto-release locked CAP.** The system surfaces the cancelled PO's releasable amount to Finance, who **manually** releases it back to the bucket — because cancellations sometimes involve already-paid advances that should not return automatically.
- **Visibility:** procurement sees current bucket state (used vs CAP) at PO-raise time to plan around the constraint.
- **Over-CAP escalation bands** exist but specific thresholds are deferred to Settings configuration.

## Alternatives Considered

### Alternative A — Rolling monthly re-budgeting (rejected)

- **Con:** continuous re-planning is heavier governance than Autoplant wants; the annual set-and-lock with CFO control matches their actual Finance rhythm.

### Alternative B — Auto-release CAP on PO cancellation (rejected)

- **Con:** a cancelled PO may have a non-refundable already-paid advance; auto-releasing the full reserved amount would overstate available budget. Manual Finance reconciliation is required to handle the paid-advance case correctly.

### Alternative C — Plant-level budgets (rejected)

- **Con:** Autoplant has one bank account and one plant ([ADR 0018](0018-single-plant-org-boundary.md)); a per-plant cap would be a fiction. A PO's draw can still be *attributed* to a plant for reporting if multi-plant ever happens, but the cap itself is company-wide.

## Consequences

### Positive

- **Matches Autoplant's Finance rhythm** (annual plan, CFO-locked).
- **Cancellation handling is correct** for already-paid advances (manual release, no false budget restoration).
- **Procurement plans around real constraints** via at-raise bucket visibility and straddle warnings.

### Negative

- **No carry-forward can strand unspent year-end budget** — accepted as a deliberate clean-slate policy.
- **Manual CAP release adds Finance workload** on every cancellation.

### Neutral

- Stock diversion that pushes a destination bucket over CAP is **not blocked** — it proceeds and is flagged for retroactive Finance reconciliation (a deliberate exception, more permissive than fresh procurement).

## References

- `CONTEXT.md` → "Budget Cycle (annual cash-outflow buckets)"
- `CONTEXT.md` → "Vendor advance payments", "Stock diversion ... 5a. Budget-bucket overflow"
- Related: [ADR 0018](0018-single-plant-org-boundary.md)
