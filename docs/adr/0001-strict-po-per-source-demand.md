# ADR 0001: Strict PO-per-Source-Demand (No Pooled Procurement)

- **Status:** Accepted
- **Date:** 2026-05-28
- **Deciders:** Single owner / business stakeholder (Autoplant)
- **Supersedes:** the previously-documented "Procurement pooling — one RFQ across all demand types" section of `CONTEXT.md` (now removed and replaced)

---

## Context

Autoplant operates an Inventory Management System (AP-IMS) with four demand tracks: real Sales Orders, Internal Sales Orders (SURESH_PO / ASSURED_PO etc.), Sales Forecasts, and Build-to-Stock plans. Each of these can independently generate Purchase Requisitions (PRs) for the same product from the same vendor. A frequent operational scenario:

> SO1 needs **qty 2** of Product A.
> SO2 needs **qty 3** of Product A.
> Both will be procured from Vendor V.

Two structural designs are available:

1. **Pooled PO** — aggregate both demands into one vendor PO (qty 5), with internal `AccountAssignment` rows preserving traceability via polymorphic foreign keys (`refTable = SOItem`, multiple rows per PO line).
2. **Per-source PO** — raise two separate vendor POs (PO1 qty 2 → SO1; PO2 qty 3 → SO2), each with exactly one source-demand line.

The pooled model is the default in most ERPs (SAP, Oracle, ERPNext, Tally) because it captures vendor-side volume leverage (better unit prices for larger orders, fewer documents to manage). The per-source model is unusual and typically associated with project-based / make-to-order businesses where audit traceability matters more than purchasing economics.

This decision affects the structural shape of: `ProcurementRequisitionService`, `RFQService`, `VendorPOService`, the `AccountAssignment` table, AP 3-way invoice matching, SO cancellation routing, debit-note handling, and PaymentObligation attribution. Switching the choice mid-project would be a structural rewrite.

## Decision

**Autoplant adopts strict PO-per-source-demand procurement, uniformly across all demand types.**

- Every Purchase Requisition originates from exactly one source-demand line (one SO line, one Forecast item, one ISO line, or one BTS plan item). No PR is shared.
- Every PR fires its own Request-for-Quote. RFQs are not pooled, even when the invited vendor universe would be identical across PRs.
- Every accepted quote produces exactly one vendor PO. No PO covers multiple source demands.
- `AccountAssignment` is a flat foreign-key chain (one source per PR / RFQ / PO / GRN / stock receipt), not a polymorphic-row-split structure.
- Concretely: SO1's qty 2 of Product A and SO2's qty 3 of Product A from the same Vendor V on the same day produce **two** separate vendor POs (PO1 qty 2 ref SO1, PO2 qty 3 ref SO2), not one shared PO of qty 5.

## Alternatives Considered

### Alternative A — Pooled PO model (rejected)

Aggregate same-vendor-same-product PRs from multiple sources into one shared vendor PO with `AccountAssignment` polymorphic rows preserving internal traceability.

- **Pro:** vendor-side volume leverage; fewer PO documents; one consolidated AP 3-way match per vendor invoice; simpler vendor reports.
- **Con:** traceability requires unpacking polymorphic rows; SO cancellation surfaces partial-row tangles ("this row of PO5 was from cancelled SO1, but the rest of PO5 was from active SO2"); debit-note allocation across pooled rows is non-trivial; downstream "orphan / ghost portion" rules (forecast collapse, ISO ghost-fail) require special-case handling because the shared PO can't be partially cancelled cleanly.

### Alternative B — Hybrid: per-source for real SOs, pooled for speculative demand (rejected)

Real customer SOs always get their own POs (strict trace), but Forecasts, BTS, and unconverted ISOs pool into shared POs (volume leverage on speculative buys).

- **Pro:** captures the user's stated preference for real SOs while keeping pooling efficiency on speculative demand.
- **Con:** two procurement models running in parallel; routing logic depends on demand type; AccountAssignment is polymorphic on the pooled side and flat on the SO side; testing surface doubles; mental model for engineers and procurement officers is split.

### Alternative C — Pooled RFQ, separate POs at award (rejected)

Pool RFQs across PRs for vendor-broadcast efficiency, but cut separate POs at the quote-acceptance stage.

- **Pro:** some volume-leverage signalling at quote time; full PO-level traceability.
- **Con:** RFQ-to-PO becomes one-to-many; quote validity tracking is per-RFQ but PO commitment is per-source, creating a mismatch; not a cleanly testable abstraction.

### Alternative D — Keep pooled model as originally documented (rejected)

Treat the user's mid-grill statement as a one-off and stick with the pooled model.

- **Rejected** because the user's statement was direct, considered, and re-affirmed when the contradiction was surfaced for explicit resolution.

## Consequences

### Positive

- **Single foreign key per AccountAssignment row.** No polymorphic-row-split logic; trace queries are O(1) FK lookups.
- **SO cancellation is clean.** Every vendor PO of a cancelled SO surfaces 1-to-1 in the per-PO decision queue with no shared-row disentangling.
- **Debit notes are per-PO.** No allocation puzzle when a vendor short-ships against a pooled PO with multiple source attributions.
- **PaymentObligation attribution is unambiguous.** Each vendor PO's cashflow rolls up to exactly one source-demand's budget bucket.
- **Customer-facing reporting is straightforward.** "Show me the vendor POs raised for SO1" is a flat FK query against `AccountAssignment`.
- **No orphan/ghost-portion handling.** When a single source collapses (forecast shrinks, ISO ghost-fails, SO cancels), only its dedicated PO is affected — no shared-row carry-forward into "general stock against a different demand".

### Negative

- **Vendor PO counts will be 5–10× higher** than in a pooled model (rough estimate, depends on demand mix). UX must scale around this: PO list views, vendor-side reports, AP queues, and procurement officer dashboards.
- **Lost vendor volume leverage.** Vendors receive smaller individual POs. Unit-price negotiations done on a per-quote basis (no aggregation discount).
- **Vendor relationship overhead.** More PO documents to mail, more invoices to send back, more AP 3-way matches to run. Operationally heavier.
- **Off-lowest-price approval gates fire more often.** Each RFQ runs its own approval cycle, so Procurement Head sees more individual approval requests rather than one consolidated one.

### Neutral / scaling notes

- Vendor master will hold the **highest moving-average unit price** seen across all per-source POs; estimates for new PRs use this. No regression on cost projection accuracy.
- RFQ open-period auto-close timeout (Settings) applies per-RFQ — many RFQs may be open in parallel to the same vendor without interference.
- If Autoplant later wants per-vendor consolidation reports for negotiating bulk discounts, those reports are still derivable from `AccountAssignment` aggregations; the underlying transactional structure stays per-source.

## Future Revisit Conditions

This decision should be revisited if any of the following become true:

1. **Vendor PO count breaks operational throughput** — e.g. AP team cannot process 3-way matches at the rate POs are raised; vendors complain about PO-document volume.
2. **A specific vendor demands consolidated billing** — Autoplant could create a "consolidation view" for that vendor without changing the underlying per-source PO model, but if many vendors demand it, the underlying model may need to change.
3. **Volume-leverage analysis shows significant lost savings** — e.g. retrospective analysis finds Autoplant pays > 5% more per unit due to non-aggregated quotes. (Difficult to measure precisely; would require a controlled experiment.)
4. **Autoplant expands to multi-plant operations** — different plants buying from the same vendor for different demand mixes might want consolidation at the company level even if per-plant trace is preserved.

If any of these arise, a follow-up ADR would supersede this one. **Do not silently change the model without an ADR** — the entire procurement chain's data shape depends on it.

## References

- `CONTEXT.md` → section "Procurement: strict PO-per-source-demand (no pooling)" (canonical glossary entry)
- `docs/prd/customer-discrepancy-and-strict-po.md` → PRD covering the implementation
- Original grilling session: 2026-05-28
