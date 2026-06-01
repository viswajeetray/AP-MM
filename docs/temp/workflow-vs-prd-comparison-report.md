# Workflow vs PRD — Conformance Report

**Generated:** 2026-05-29
**Compared documents:**
- **Workflow (candidate):** `ERPNext Workflow Documentation (1).md` (+ supporting `erp-flowchart-handoff (1).md`) — ERPNext diagram v7 swimlane flow
- **Authoritative spec:** `docs/prd/material-management-system-prd.md` (AP-IMS whole-application PRD)

---

## Executive Summary

> ## Overall match: **~48%**
> Strong on the *physical / happy-path logistics* (inbound receiving, outbound dispatch, invoice-at-dispatch gate). Diverges substantially on *business rules* — several direct conflicts and several whole domains absent.

The candidate workflow is essentially the **old ERPNext-style flow** that the PRD explicitly says it **supersedes**. The PRD's provenance note is decisive here:

> *"Old 4-phase workflow guides and `new-schema2.md` were mined for SAP/ERPNext-style structure and vocabulary only. Their business decisions are outdated and are not authoritative — CONTEXT.md + the ADRs are."* — PRD, Provenance

So matches are expected on **structure/vocabulary**; conflicts are expected (and found) on **business decisions**. The score reflects that split: high logistics fidelity, low business-rule fidelity.

| View | Match |
|------|------:|
| Pure physical / happy-path logistics only | ~70% |
| **Entire correct workflow (incl. business rules, special lines, spine)** | **~48%** |

---

## Methodology

The PRD's "entire correct workflow" was decomposed into 12 process areas. Each area was scored for how faithfully the candidate workflow reproduces it (coverage + correctness), then weighted by its share of the overall flow. **Conflicts** (the workflow does the *wrong* thing) are penalised harder than **gaps** (the workflow is merely silent), because a conflict actively misleads an implementer.

| # | Area | Weight | Match % | Notes |
|---|------|-------:|--------:|-------|
| 1 | SO intake & lifecycle | 10 | 50% | SO creation present; amendment flows conflict; intake mechanism differs |
| 2 | Manual stock-allocation gate | 8 | 20% | No deliberate human gate; auto inventory-check routing conflicts |
| 3 | Demand tracks (forecast / ISO / BTS) | 9 | 25% | Forecast present; ISO absent; manufacturing not BTS-driven (conflict) |
| 4 | Procurement (strict PO-per-source, RFQ) | 10 | 50% | PR→RFQ→PO present; core one-source-per-PO rule absent |
| 5 | Manufacturing & subcontracting | 10 | 45% | Paths present but modelled as separate nodes; not BTS; gates missing |
| 6 | Inbound goods receipt (WMS) | 10 | 75% | Strong stage match; a few stages missing |
| 7 | Outbound dispatch & invoicing | 11 | 72% | Invoice-at-dispatch gate matches; tail stages + threshold missing |
| 8 | Finance (budget / payments / cashflow) | 9 | 35% | Concepts present; annual-bucket model absent; credit-limit timing conflict |
| 9 | Returns / discrepancy / warranty | 9 | 38% | Scattered; Credit-vs-Debit-note conflict; no unified return doc |
| 10 | Stock diversion & inventory adjustment | 6 | 25% | Diversion mislabelled as reconciliation |
| 11 | Special / non-physical line types | 4 | 12% | Service/NLAG/demo/dropship absent; on-site assembly modelled wrong |
| 12 | Cross-cutting spine (config / RBAC / audit) | 4 | 8% | Essentially absent |
| | **Weighted total** | **100** | **~48%** | |

---

## What Matches ✅

These are genuine, high-value alignments — keep them.

1. **Invoice-before-dispatch hard gate.** Workflow: *"Invoice must be raised before physical dispatch — GST e-invoicing compliance"* and routes DC+Shipping → Invoicing → Dispatch. PRD: **ADR 0019** invoice-fires-at-dispatch hard gate. **Exact match** — and the handoff doc shows this was a deliberate grill-me fix (Q6).
2. **Inbound receiving stage chain.** Gate Entry → Quarantine → QC Inspection → QC Sign-off → GRN → Handling Unit → Bin/Putaway → Stockpile maps cleanly onto the PRD's GoodsReceipt stage sequence.
3. **Quarantine blocks consumption.** Workflow holds goods in quarantine pending QC; PRD: Quarantine WH is on-the-books but blocked from MO consumption. Match.
4. **Putaway with bin suggestion.** Workflow: *"show nearby empty bins if bin full or new product"*; PRD: suggest bin with nearest-empty spillover. Match (workflow omits the 1-bin = 1-SKU hard rule).
5. **Outbound staging spine.** Pick → (Out) QC → Pack → DC+Shipping mirrors the PRD's Pick → Pack → Out-check → Delivery Note sequence.
6. **CAPEX e-Way Bill linked to invoice IRN.** Present in both (workflow omits the ₹50k threshold — see conflicts).
7. **Vendor advance gating.** Workflow: Vendor Advance Required → Advance Payment Entry; PRD: vendor production blocked until advance PAID. Conceptual match.
8. **Vendor-side 3-way match + Debit Note.** Workflow: 3-Way Match Failure → Hold Invoice, raise Debit Note; PRD: vendor invoice 3-way matched, differences pause settlement. Match (Debit Note correctly used on the *vendor* side).
9. **Subcontract scrap/RM handling exists** (Scrap & Re-issue RM), aligning loosely with the PRD's leftover-reconciliation intent.
10. **Warranty-free / OOW-billed split.** Workflow: in-warranty = internal cost no invoice; OOW = quote → fix → invoice. PRD WarrantyRepairService: same WARRANTY-vs-OUT_OF_WARRANTY split. Conceptual match (mechanics differ).

---

## What Is Missing ⚠️ (PRD requires it; workflow is silent)

1. **Manual stock-allocation gate (ADR 0004).** The PRD's central post-confirmation human gate — *explicitly allocate from-stock vs to-be-procured per line, place claim-tags (not movements)* — has no equivalent. The workflow's automatic "Inventory Check → full available / no inventory" routing is a *different* mechanism.
2. **Internal SOs (SURESH_PO / ASSURED_PO), ISO→SO promotion, ghost-ISO +30-day forcing** (PRD §D) — entirely absent.
3. **Build-to-Stock (BTS) demand track + dashboard + two-approval MO gate** (PRD §D, ADR 0003) — absent. (See also conflict #3.)
4. **Strict PO-per-source-demand (ADR 0001).** The defining procurement rule — *one PR per source line, separate POs per source, never pooled* — is nowhere stated. Workflow's procurement is generic.
5. **AccountAssignment single-FK traceability** (one SO → its exact set of POs) — absent.
6. **Annual budget cycle (ADR 0015):** 12 monthly CAP buckets, CFO-locked, no carry-forward, straddle warning, PaymentObligation per instalment. Workflow has only a generic "Budget Sheet / approved-not-approved" notion.
7. **Freight as a first-class obligation** (SO-level, planned-dispatch-month bucket) — absent.
8. **Special / non-physical line types (PRD §M):** service lines (DIEN), software licences (NLAG, invoice off SO confirm), the central demo-unit pool (UNBW), and dropship (two-paper-movement, two GST sales) — all absent.
9. **Cross-cutting spine (PRD Layer 1, ADR 0021):** configurable approver roles, value-cliff thresholds, RBAC matrix, user-defined custom fields, settings, universal audit (status history + change documents). Absent. *(Partly expected — a swimlane diagram rarely shows the config spine — but it is part of "the entire correct workflow.")*
10. **Dispatch tail stages:** RFD (Ready-for-Dispatch), explicit Movement 601 / Gate-Exit point-of-no-return, and **customer acknowledgment → SO CLOSED** (payment tracked separately, not gating closure).
11. **Inbound tail stages:** Dock Assignment, Physical Receipt, AP 3-way match, Vendor Settlement.
12. **Partial-dispatch needs Dispatch-Head approval; single-shot default** (PRD §I) — not modelled.
13. **MO mechanics:** BOM locked at MO creation, material-issue movement gates (261 / 541 behind approval), imperfect-yield closure with production-loss write-off, as-built BOM snapshot per serial — absent.
14. **Production-completion gate at Pick** (FERT serial must have passed assembly→firmware→test before it can ship) — absent.

---

## What Conflicts ❌ (workflow does the *wrong* thing vs PRD)

These are the most important — an implementer following the workflow would build something the PRD forbids.

1. **SO amendments.** Workflow DEAL DESK exceptions include *"Amend Sales Order"* and *"Mid-flight amendment (customer amends SO during fulfilment) → Short-close & Amend → restart or abort."* **PRD ADR 0016 says NO amendment workflow** — a customer change is either a cancellation or a brand-new PO/SO. **Direct conflict.**
2. **Customer returns use Debit Notes.** Workflow: customer-side returns/refusals → *"Cancel invoice, raise Debit Note"* (e.g. "Order returned by customer", "Customer refuses GRN"). **PRD: customer credit is a Credit Note; the original invoice is NEVER modified/cancelled** (Hard limit, ADR 0019); CN + replacement invoice net to zero. **Direct conflict** (Debit Note is vendor-side only).
3. **Manufacturing is demand-triggered, not BTS-driven.** Workflow routes Planning → In-House Assembly / Manufacturing / Outsourced Assembly directly off the order/budget. **PRD ADR 0003: manufacturing is *always* BTS-driven; a customer SO never spawns an MO** — manufactured-FERT shortfall waits ON_HOLD in the BTS pool. **Direct conflict.**
4. **Three separate manufacturing nodes vs one generic MO.** Workflow models In-House Assembly, In-House Manufacturing, and Outsourced Assembly as distinct lanes/nodes. **PRD ADR 0014: one generic Manufacturing Order with `productionType ∈ {IN_HOUSE, SUBCONTRACT}` sharing one pre-execution flow.** Structural conflict.
5. **On-site assembly modelled as a production step.** Workflow: On-Site Assembly is a Work Order at the customer site (an INSTALLATION node with its own flow). **PRD §M (114): on-site assembly is a non-billable *tracking flag* — no service line, no price, no gate** — while serialized units still pass the Airoli production-completion gate. Conflict.
6. **Credit-limit enforced at delivery/invoicing.** Workflow FINANCE: Credit Limit Exceeded → Block Delivery. **PRD (93): credit limit enforced at SO-confirm time** against current exposure, with overshoot bands. Timing conflict.
7. **Stock diversion treated as reconciliation.** Workflow: "Stock diversion" exception → "Stock Recon & Re-check." **PRD ADR 0017: stock diversion (SO-A → urgent SO-B) is a distinct `StockDiversionRequest` document** with approver chain, two-sided budget re-mapping, mandatory new freight — never a silent edit or a recon. Conflict (and conceptually mismatched).
8. **SO intake mechanism.** Workflow: SO entered manually or via **Salesforce integration**. **PRD ADR 0012: two-silo intake — Silo 1 standard Excel template, Silo 2 customer-PO + BOQ via AI cross-check.** No Salesforce path exists in the PRD. Conflict on the intake channel.
9. **CAPEX e-Way Bill trigger.** Workflow: generate if item is capital goods. **PRD (81): only when capex AND invoice value > ₹50,000 (configurable).** The workflow's rule is over-broad. Partial conflict.
10. **No master-data-first hard-stop.** PRD ADR 0011 hard-stops intake when a customer/product master is missing (no inline quick-create). The workflow has no such gate. (Gap shading into conflict, since the workflow implies intake proceeds.)

---

## Vocabulary Note

The workflow speaks **ERPNext doctypes** (Sales Order, Material Request, Work Order, Stock Entry, Purchase Receipt, Quality Inspection). The PRD adopts **SAP-style vocabulary** (Movement types 101/261/541/542/601, MaterialType ROH/HALB/FERT/HAWA/DIEN/UNBW/NLAG, AccountAssignment, PricingCondition, PartnerFunction). Per the PRD provenance note this difference is *expected and acceptable for vocabulary* — but the underlying movement model (bilateral stock-ledger pairs, stock-state-is-location, ADR 0002) is more rigorous than the workflow's loose "Stock Entry" usage.

---

## Recommendations (to raise the match)

Priority order — resolve conflicts first (they actively mislead), then fill the high-weight gaps:

1. **Remove all SO-amendment paths** from DEAL DESK; replace with cancel-or-new-PO branches (ADR 0016).
2. **Replace customer-side "Debit Note" with "Credit Note"** everywhere; never cancel/modify the original invoice (ADR 0019).
3. **Re-root manufacturing through a BTS lane** — SO shortfall → ON_HOLD → BTS pool → manually-created MO; remove the direct Planning→Manufacturing arrows (ADR 0003/0014). Collapse the three manufacturing nodes into one MO with two execution paths.
4. **Insert the manual stock-allocation gate** as an explicit node after SO CONFIRMED (ADR 0004), distinct from the inventory check.
5. **Add the strict PO-per-source rule** to PROCUREMENT (one PR per source line; per-source POs; AccountAssignment trace).
6. **Re-model on-site assembly** as a tracking flag, not a production step (§M-114).
7. **Move credit-limit enforcement to SO-confirm** (93); reframe stock diversion as a distinct approval document, not a recon (ADR 0017).
8. **Add missing demand tracks** (forecast→budget-only, ISO/SURESH_PO + promotion + ghost-ISO timeout) and **special line types** (service/NLAG/demo/dropship).
9. **Add dispatch/inbound tail stages** (RFD, Movement 601 point-of-no-return, customer-ack→CLOSED; Dock/Physical-Receipt/AP-match/Vendor-Settlement) and the production-completion gate at Pick.
10. Add the ₹50k capex threshold to the e-Way-Bill node.
11. (Lower urgency for a swimlane diagram) Note the **config/RBAC/audit spine** as a foundational layer beneath all lanes (ADR 0021).

---

*Report scope: this compares the candidate workflow's logic against the PRD's documented decisions and in-force ADRs (0001–0021). It does not assess the drawio file's visual layout. Where the PRD and CONTEXT.md could disagree, CONTEXT.md is authoritative — that file was not re-read for this comparison.*
