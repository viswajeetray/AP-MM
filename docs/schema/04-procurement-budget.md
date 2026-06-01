# Schema Suggestions — Layer 4: Procurement & budget

**Consumed by issues:** [0013](../issues/0013-procurement-backbone-strict-per-source.md), [0014](../issues/0014-budget-cycle-and-payment-obligations.md)
**ADRs:** [0001](../adr/0001-strict-po-per-source-demand.md), [0015](../adr/0015-annual-budget-cycle.md), [0018](../adr/0018-single-plant-org-boundary.md)

This layer carries the [ADR 0001](../adr/0001-strict-po-per-source-demand.md) backbone: **one source → one PR → one RFQ → one PO**. The old schema already has the entities; the delta is enforcing *singularity* and removing pooling/aggregation affordances.

---

## PurchaseRequisition + PRItem — `KEEP` + `ADD` single-source constraint

- **KEEP** `PR`/`PRItem` with `purpose`, `requiredBy`, `AccountAssignment`.
- **CHANGE:** every `PRItem` has **exactly one** source via `AccountAssignment` ([03-demand.md](03-demand.md)). The old `RFQItem.aggregatedDemandJson` (pooling) is **DROPPED** ([ADR 0001](../adr/0001-strict-po-per-source-demand.md)).
- **Invariant (DB-enforced):** one source assignment per `PRItem`.
- **Invariant (service-enforced):** PR qty = `max(qty, governingMOQ(productMOQ, vendorMOQ))` ([02-masters.md](02-masters.md)).
- **TDD anchors:** reuse the pure `governingMOQ` + a `sizePR(demandQty, productMOQ, vendorMOQ)` fn; red-test rounding. Assert a PR cannot be created with two sources.

---

## RFQBroadcast / RFQItem / RFQVendor / RFQQuote — `KEEP` + `CHANGE`

- **CHANGE:** **one PR per RFQ** — no shared RFQ across PRs ([ADR 0001](../adr/0001-strict-po-per-source-demand.md)). **DROP** `RFQItem.aggregatedDemandJson`.
- **KEEP** `RFQVendor` invitations (no enforced 3-quote rule — invite all or a manual subset), `RFQQuote` with `rate`, `leadTime`, `validUntil`, `status`.
- **ADD** RFQ `openDuration` + auto-close timeout (configurable Setting); manual close allowed.
- **Invariant (DB-enforced):** RFQ ↔ PR is 1:1.
- **Invariant (service-enforced):** quote selection is **always manual** (even a single quote); selecting a **non-lowest** quote routes to Procurement Head with a recorded reason; "lowest" is the privileged dimension.
- **TDD anchors:** extract `requiresOffLowestApproval(selectedQuote, allQuotes) → bool` (selected ≠ min price) — pure, red-test single-quote (no approval), lowest (no approval), non-lowest (approval). Auto-close timeout is a scheduled-job test.

---

## PurchaseOrder + POItem — `KEEP` + single-source

- **KEEP** `PO`/`POItem` with 3-value totals, `PaymentSchedule`, amendment chain, `receivedPct`/`invoicedPct`.
- **CHANGE:** **one PO per accepted RFQ, one source line** ([ADR 0001](../adr/0001-strict-po-per-source-demand.md)). Same-vendor-same-product across two SOs ⇒ **two POs**.
- **Invariant (DB-enforced):** `POItem` carries exactly one source via `AccountAssignment`.
- **Invariant (service-enforced):** vendor production blocks until the **advance** obligation is PAID ([04 budget below]); AP 3-way match is per-PO ([06-inbound.md](06-inbound.md)).
- **TDD anchors:** the headline [ADR 0001](../adr/0001-strict-po-per-source-demand.md) test — "SO1 qty2 + SO2 qty3, same vendor/product, same day ⇒ two POs (qty2 ref SO1, qty3 ref SO2)"; assert two distinct PO ids each tracing to one source. Run it against in-memory repos.

---

## PaymentSchedule — `KEEP`

Per-instalment rows on a PO (and Invoice). 1:1 mapped to `PaymentObligation`.

- **Invariant (service-enforced):** advance milestone gates vendor production; balance milestone re-anchors to GRN date.
- **TDD anchors:** extract `buildSchedule(template, poTotal) → instalments[]` pure fn (e.g. 30/70 → two rows summing to total); red-test percentage math + rounding remainder.

---

## BudgetCycle / BudgetBucket — `KEEP` + reseed annual ([ADR 0015](../adr/0015-annual-budget-cycle.md))

Old schema supports flexible bucket sizes (good — [ADR 0021](../adr/0021-configurability-as-a-first-class-architectural-principle.md) wants granularity configurable). Reseed to the actual rule.

- **CHANGE seed:** 12 **monthly** buckets per FY, set once at FY start; **company-level** cap (one bank account — [ADR 0018](../adr/0018-single-plant-org-boundary.md)), not per-plant. **No carry-forward** between FYs.
- **KEEP** `BucketStatus DRAFT → PENDING_APPROVAL → APPROVED → LOCKED`, escalation bands, `ObligationShiftEvent`, `BudgetEscalation`.
- **Invariant (service-enforced, [ADR 0015](../adr/0015-annual-budget-cycle.md)):** Finance drafts, CFO locks; once LOCKED only CFO reopens (with reason → escalation row); PO cancellation does **not** auto-release CAP (surfaced for manual Finance release); straddle simulation warns of the worst-hit bucket at PO-raise.
- **TDD anchors:** extract `simulateStraddle(schedule, buckets) → {worstBucket, overBy}` pure fn; red-test a multi-month schedule. Test "cancel PO ⇒ CAP not auto-released" by asserting the bucket utilisation is unchanged and a manual-release task is surfaced.

---

## PaymentObligation (+ ObligationShiftEvent, DispatchCost) — `KEEP`

The bucket-anchored atomic cashflow fact (P13). Keep `direction`, `anchorBasis`, `status ESTIMATED→PROJECTED→CONFIRMED→PAID`, `cancellationOf`, shift audit.

- **KEEP `DispatchCost`** as a first-class freight obligation ([CONTEXT.md] freight section): SO-level, manual entry, in the planned-dispatch month's bucket.
- **Invariant (service-enforced):** `fanout` creates one obligation per instalment; `reanchorOnEvent` re-times on GRN/dispatch; diversion-over-CAP proceeds + flags (not blocked — [08](08-exceptions-and-special-lines.md)).
- **ADD** a reverse-direction obligation path (vendor→Autoplant) for return-to-vendor refunds ([08](08-exceptions-and-special-lines.md)/[ADR 0020](../adr/0020-inventory-stock-adjustment-sole-manual-qty-path.md)).
- **TDD anchors:** extract `anchorDate(basis, events) → date` and `bucketFor(date, cycle) → bucket` pure fns; red-test reanchor moving an obligation between buckets and the status chain transitions. This module is mostly pure date/bucket math — keep the DB out of those tests.

---

### Net deltas this layer makes

DROP: `RFQItem.aggregatedDemandJson` (pooling), any multi-source PO affordance. CHANGE: enforce 1:1 PR↔RFQ↔PO + single source; reseed budget to annual/company-level/no-carry-forward. ADD: RFQ auto-close timeout, reverse-direction obligation path.
