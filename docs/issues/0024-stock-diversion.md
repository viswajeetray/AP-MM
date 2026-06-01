# 0024 — Stock Diversion (distinct audited document)

- **Type:** AFK
- **Source:** `docs/prd/material-management-system-prd.md` (module: StockDiversion)
- **ADRs:** [0017](../adr/0017-stock-diversion-distinct-document.md), [0015](../adr/0015-annual-budget-cycle.md)
- **User stories:** 103–107.

## What to build

Re-routing allocated stock from SO-A to a more-urgent SO-B as a first-class `StockDiversionRequest` document — never a silent edit. Carries source, target, **mandatory new freight for B**, reason, and the approval trail. Configurable initiator roles + approver chain + `approval_threshold_pct` (below-threshold auto-passes). On approval: AccountAssignment re-tag (row-split for partial), two-sided budget re-mapping (release A's unpaid obligations, re-debit B with new freight/incremental cost), A's line returns to its upstream wait-state (FERT→ON_HOLD, trading→ALLOCATION_PENDING), quote-validity-aware re-procurement, and a customer-delay flag on A. Over-CAP on B proceeds and is flagged for retroactive reconciliation. Blocked after Movement 601, for service lines, and for upstream artefacts (PRs/POs/SCOs/WIP). Demo: divert part of A's allocation to B through the chain; assert re-tag, budget remap, A back to upstream; attempt a post-601 diversion (blocked).

## Acceptance criteria

- [ ] Diversion is always a document with mandatory new freight + reason + approval trail.
- [ ] Initiator roles, approver chain, and threshold-% are configurable; below-threshold auto-passes.
- [ ] AccountAssignment re-tag supports partial row-split; two-sided budget re-mapping runs.
- [ ] A's line returns to its correct upstream wait-state; quote-validity-aware re-procurement triggers.
- [ ] Over-CAP on B proceeds + is flagged; diversion blocked after 601 / for services / for upstream artefacts.
- [ ] External-behaviour tests cover the document gate, re-tag/split, budget remap, upstream-return, and the hard NO-diversion rules.

## Blocked by

- 0014 — Budget cycle + PaymentObligation
- 0019 — Dispatch staging
- 0023 — Inventory Stock Adjustment
