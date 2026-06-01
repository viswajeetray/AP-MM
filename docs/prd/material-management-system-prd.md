# PRD: AP-IMS — Autoplant Inventory & Materials-Management System (Whole-Application)

**Status:** ready-for-agent
**Scope:** The entire AP-IMS application — master setup, four demand tracks, allocation, procurement, manufacturing, inbound/outbound warehouse flows, finance/budget, returns & warranty, and the cross-cutting configurability/RBAC/audit spine.
**Domain reference:** `CONTEXT.md` (repo root) — the authoritative domain glossary. Where this PRD and CONTEXT.md disagree, **CONTEXT.md wins**; raise the conflict before building.
**ADRs in force:** [0001](../adr/0001-strict-po-per-source-demand.md)–[0021](../adr/0021-configurability-as-a-first-class-architectural-principle.md). Read [ADR 0021](../adr/0021-configurability-as-a-first-class-architectural-principle.md) first — it governs *how* every other decision is implemented.
**Supersedes:** the earlier narrow PRD `customer-discrepancy-and-strict-po.md` (folded into this document; that file is removed).
**Provenance:** Old 4-phase workflow guides and `new-schema2.md` were mined for SAP/ERPNext-style **structure and vocabulary only**. Their business decisions are outdated and are **not** authoritative — CONTEXT.md + the ADRs are.

---

## Problem Statement

Autoplant manufactures and trades industrial hardware (e.g. GPS-100 trackers, BB-200 boom barriers, LED displays) and sells goods, services (installation/AMC), and software licences to industrial customers (e.g. Adani plants). Today the business runs on spreadsheets, Tally, phone calls, and tribal knowledge:

- Customer POs are keyed by hand; there is no single record that ties a customer order to the vendor POs, manufacturing runs, dispatches, invoices, and payments it spawned.
- Stock "state" lives in people's heads — what's available, what's promised, what's at a vendor, what's damaged, what a customer hasn't acknowledged. Units get lost or double-promised.
- Procurement, budgeting, and cashflow are disconnected; Finance cannot see committed outflow by month or by source.
- Manufacturing (in-house assembly + subcontracting) is coordinated informally; there is no enforcement that a unit passed assembly/firmware/test before it ships.
- Post-dispatch problems (short-receipt, damage, wrong item, full refusal, warranty failure) are handled ad-hoc over the phone; credit notes are issued from memory, creating GST-audit risk and collusion exposure.
- Every approval, threshold, and role is hardcoded in practice (in whoever's habit), so the process cannot evolve without re-training or rework.

Autoplant needs an industry-standard ERP/MM system that records the **whole demand-to-cash and procure-to-pay chain** with one consistent stock model, deliberate human gates where money or scarce stock is at stake, GST-clean financials, and — critically — **maximum configurability** so the business can reshape roles, fields, thresholds, valuation, and views itself without code changes.

## Solution

Build AP-IMS as a single Next.js (16.x) / React (19.x) / TypeScript application backed by a relational schema, organised as a set of **deep modules** (narrow public interfaces, substantial encapsulated logic) layered as:

1. **Cross-cutting spine** — document numbering, the stock-ledger movement engine, valuation, approvals (role mapping + value cliffs), RBAC/authorization, user-extensible custom fields, settings, and universal audit. This spine encodes the configurability principle ([ADR 0021](../adr/0021-configurability-as-a-first-class-architectural-principle.md)) and the stock invariant ([ADR 0002](../adr/0002-stock-state-is-storage-location.md)).
2. **Master data** — products, customers, vendors, BOMs, price/tax/payment-term config, org hierarchy; virtual parking spots auto-created per party ([ADR 0009](../adr/0009-virtual-parking-spots-and-stock-invariant.md)); master-data-first intake ([ADR 0011](../adr/0011-master-data-first-intake.md)).
3. **Demand** — SO intake (two silos), forecasts, internal SOs (SURESH_PO/ghost-ISO), build-to-stock plans, and the manual allocation gate.
4. **Procurement** — strict per-source PR → RFQ → vendor PO → AccountAssignment ([ADR 0001](../adr/0001-strict-po-per-source-demand.md)).
5. **Manufacturing** — one generic Manufacturing Order with in-house / subcontract execution paths, always BTS-driven ([ADR 0003](../adr/0003-manufacturing-always-bts-driven.md), [ADR 0014](../adr/0014-generic-manufacturing-order-two-execution-paths.md)).
6. **Fulfilment & finance** — goods receipt (WMS), dispatch (WMS) with invoice-at-dispatch hard gate ([ADR 0019](../adr/0019-invoice-fires-at-dispatch-hard-gate.md)), credit notes, payments, budget cycle ([ADR 0015](../adr/0015-annual-budget-cycle.md)), stock diversion ([ADR 0017](../adr/0017-stock-diversion-distinct-document.md)), inventory stock adjustment ([ADR 0020](../adr/0020-inventory-stock-adjustment-sole-manual-qty-path.md)), customer discrepancy returns, and warranty repair.

Every named role, threshold, duration, flow-stage actor, valuation method, and report grouping is **configuration, not code**; masters accept **permission-gated user-defined fields**; and a small set of **load-bearing invariants** (stock-never-null, append-only financial/audit records, statutory GST computation) are deliberately fixed.

---

## User Stories

### A. Cross-cutting: configurability, RBAC, audit ([ADR 0005](../adr/0005-configurable-approver-roles.md), [ADR 0006](../adr/0006-value-cliff-approval-thresholds.md), [ADR 0021](../adr/0021-configurability-as-a-first-class-architectural-principle.md))

1. As an Autoplant admin, I want to define roles and assign users to one or more roles, so that access reflects our org structure.
2. As an Autoplant admin, I want to grant each role view/create/modify/approve/delete capability per module, document type, and field, so that access is governed by a single permission matrix rather than scattered code checks.
3. As an Autoplant admin, I want field-level permissions (a role can see a field but not edit it), so that sensitive fields (cost, credit limit) are protected without hiding whole screens.
4. As an Autoplant admin with `manage-custom-fields`, I want to add a new column to any master (customer, product, vendor, BOM, warehouse) at runtime — with label, data type, validation, default, visibility placement, and its own role permissions — so that I can fit the system to our needs without an engineering ticket or migration.
5. As an Autoplant user, I want custom fields to be first-class — searchable, shown as list columns, validated, and exportable — so that they're as usable as built-in fields.
6. As an Autoplant admin, I want every named approver gate to resolve its approver from a central `actionCode → role` mapping seeded with sensible defaults, so that reorgs re-point approvals via Settings, never code.
7. As an Autoplant user, when I attempt a privileged action above my value cliff, I want the system to auto-create a pending approval request routed to the next tier (not block me with "ask your manager"), so that the work stays in the system.
8. As an Autoplant CEO, when I approve a high-value action that crosses several cliffs, I want my single top-tier approval to suffice (no cascade of intermediate sign-offs), so that escalation is proportional.
9. As an Autoplant Finance Manager, I want override gates (credit-limit, locked-budget) to be distinct named approvals independent of value cliffs, so that they are deliberate and separately auditable.
10. As an Autoplant auditor, I want every document to record a full status history (from/to status, action, actor, timestamp, reason) and field-level change documents (old/new value, who, when), so that any record is reconstructable.
11. As an Autoplant admin, I want configuration changes themselves (permissions, thresholds, valuation method, custom fields) to be permissioned and audited (who changed what, old → new), so that the configurable surface is governable.
12. As an Autoplant ops user, I want alternate report presentations to be a configurable view toggle over the same canonical data (e.g. "show one product's procurement across multiple POs distinctly" vs aggregated), so that I can see the breakdown I need without changing the underlying model.

### B. Master setup & org ([ADR 0009](../adr/0009-virtual-parking-spots-and-stock-invariant.md), [ADR 0011](../adr/0011-master-data-first-intake.md), [ADR 0018](../adr/0018-single-plant-org-boundary.md))

13. As an Autoplant admin, I want to seed configuration tables (number ranges, movement types, material types, item categories, document statuses, tax codes, payment-term templates, internal-SO types, settings) before transacting, so that documents behave per config rather than hardcoded rules.
14. As an Autoplant admin, I want to define the company, its single plant (Mumbai HO + Airoli WH), storage locations (physical + virtual), and bins, so that stock has somewhere to live.
15. As an Autoplant admin, I want the plant dimension preserved on all data even though only one plant exists, so that a future multi-plant expansion needs no schema migration — while no multi-plant features are built in v1.
16. As an Autoplant admin, I want to create products with a material type (ROH, HALB, FERT, HAWA, DIEN, ERSA, VERP, UNBW, NLAG) and per-plant planning/sales/purchase/valuation attributes, so that downstream behaviour (purchasable, sellable, BOM-explodable, stock-managed) derives from the type.
17. As an Autoplant admin, when I save a vendor or customer master, I want the system to auto-create exactly one virtual parking spot for them, so that in-transit/at-vendor/dispatched stock always has a location.
18. As an Autoplant admin, I want retiring a vendor/customer to mark them inactive (drop from pickers) while keeping their parking spot, so that historical documents stay readable.
19. As an Autoplant sales user, when a customer PO references a customer or product not yet in the masters, I want intake hard-stopped and to be sent to the proper master-creation flow (no inline quick-create), so that every committed order is fully resolved and masters stay complete.
20. As an Autoplant product master, I want each product to carry both a product-MOQ and (via vendor-product) a vendor-MOQ, and capex/opex and batch/serial flags, so that procurement sizing, valuation, e-Way-Bill, and tracking behave correctly.

### C. Sales-order intake & lifecycle ([ADR 0008](../adr/0008-sell-prices-not-mastered.md), [ADR 0010](../adr/0010-customer-po-to-so-one-to-one.md), [ADR 0012](../adr/0012-two-silo-so-intake.md), [ADR 0016](../adr/0016-so-amendments-out-of-scope.md))

21. As an Autoplant sales user (Silo 1), I want to upload a standard Autoplant Excel template already in our product/customer codes and have it parsed, validated, and committed to a draft SO, so that the workhorse path needs no AI.
22. As an Autoplant sales user (Silo 2, later), I want to upload the customer PO + an Autoplant-prepared BOQ and have an external AI service return structured PO metadata and an item-level cross-check, so that I can validate sales' translation.
23. As an Autoplant sales manager (Silo 2), I want every AI-flagged deviation (mismatch, missing/extra item, anomalous value) surfaced in a manual review queue with no silent precedence rules, and to confirm each before commit, so that no wrong value is auto-committed.
24. As an Autoplant sales user, I want each customer PO to map one-to-one to a Sales Order with one ship-to plant, so that the SO header carries a single ship-to and bill-to.
25. As an Autoplant finance user, I want GST treatment (IGST vs CGST+SGST) decided by comparing Autoplant's plant state to the **ship-to** state (not bill-to), so that place-of-supply is correct.
26. As an Autoplant user, I want ship-to/bill-to addresses frozen onto the SO at creation, so that later master edits never rewrite historical documents.
27. As an Autoplant sales user, I want unit prices taken directly from the customer PO (or the Silo-1 Excel) with no price-master lookup and no price-mismatch check, so that the system records what was agreed rather than gatekeeping price.
28. As an Autoplant sales user, I want GST/discount/freight computed as separate pricing-condition lines off the agreed price, so that totals are auditable.
29. As an Autoplant sales user, I want a deliberate CONFIRMED step that locks the SO from sales edits and hands it to inventory allocation, so that confirmation is an explicit commit.
30. As an Autoplant ops user, I want the SO header state to roll up (DRAFT → CONFIRMED → IN_PROGRESS → READY_FOR_DISPATCH → DISPATCHED → CLOSED) while per-line states track independently, so that the header stays clean and line detail is still visible.
31. As an Autoplant ops user, I want per-line state paths to differ by line type (trading-good: ALLOCATION_PENDING→PROCURING→READY…; manufactured-FERT: ALLOCATION_PENDING→ON_HOLD→READY…; service: CONFIRMED→DIRECT_INVOICE→DELIVERED), so that each line follows its real fulfilment route.
32. As an Autoplant business owner, I want inventory to never reject an SO for low stock or long lead time (it may push out the date, never refuse), so that we don't lose orders to a system gate.
33. As an Autoplant business owner, I want no mid-flight SO amendment workflow — a customer change is either a cancellation or a brand-new PO/SO — so that we avoid amendment-unwinding complexity that doesn't match how we transact.

### D. Demand tracks: forecast, internal SO, build-to-stock ([ADR 0003](../adr/0003-manufacturing-always-bts-driven.md), [ADR 0004](../adr/0004-manual-stock-allocation-gate.md))

34. As an Autoplant sales user, I want to maintain a forecast (customer × product × quantity × month) as a first-class, approval-gated demand input, so that long-lead procurement can start ahead of paper POs.
35. As an Autoplant business owner, I want an approved forecast to go directly to budgeting/procurement (no allocation gate, no stock reservation, no auto-MO), so that speculative demand never sterilises real on-hand stock.
36. As an Autoplant sales exec, I want to raise a SURESH_PO/ASSURED_PO internal SO on a verbal commitment, so that procurement and allocation can start before the paper PO arrives.
37. As an Autoplant business owner, I want an ISO to be dispatch-hard-gated (procurement/production may proceed, dispatch may not) until it's promoted to a real SO, so that we never ship on a verbal commitment.
38. As an Autoplant sales manager, I want every ISO→SO promotion to require my explicit variance acknowledgment (ISO commitments shown side-by-side with the paper PO, recorded reason), so that no promotion is rubber-stamped.
39. As an Autoplant system, when an ISO's paper PO is +30 days past its promiseDate, I want to force a decision (extend with justification, or fail the ISO with explicit downstream cleanup), so that no ISO drifts open silently.
40. As an Autoplant Production Head (BTS user), I want a unified dashboard of three signals — stockpile-low vs reserve, the SO-shortfall pool, and the quarterly schedule — so that I can decide manufacturing runs from the combined picture.
41. As an Autoplant BTS user, I want to manually create each BTS order/MO at a quantity of my choosing (rounded up to product MOQ), with no automatic MO-spawning triggers, so that production batching stays under human control.
42. As an Autoplant BTS user, I want the refill-suggested nudge to fire only when shortfall ≥ configurable `shortfallTriggerPct` (default 40%) of product MOQ, so that the dashboard stays quiet below the threshold.
43. As an Autoplant approver, I want every BTS MO to require two approvals (Production Head's superior + Finance Manager) before budgeting/procurement, so that operational logic and cashflow are both signed off.

### E. Manual stock allocation gate ([ADR 0002](../adr/0002-stock-state-is-storage-location.md), [ADR 0004](../adr/0004-manual-stock-allocation-gate.md))

44. As an Autoplant inventory executive, after an SO is confirmed, I want to explicitly allocate from-stock vs to-be-procured per line at a manual gate, so that scarce stock is committed by human judgment, not an automatic race.
45. As an Autoplant business owner, I want SO confirmation to have no procurement/manufacturing side-effects (no auto reservation+PR+MO in one transaction); those spawn after the allocation gate, so that confirmation stays lightweight.
46. As an Autoplant inventory executive, I want allocating stock to an SO to place a claim-tag on the units (they stay physically in their Main-WH bin) rather than moving them to a virtual "allocated" warehouse, so that recorded location always matches physical location.
47. As an Autoplant inventory executive, I want a manufactured-FERT line with insufficient stock to go ON_HOLD into the BTS shortfall pool (never auto-spawn an MO), and a trading-good shortfall to spawn a direct PR, so that each follows its correct route.
48. As an Autoplant inventory executive, I want approved internal SOs (all types) to pass through the same allocation gate as real SOs, so that real stock can be earmarked against them under the accepted speculation risk.

### F. Procurement: strict PO-per-source ([ADR 0001](../adr/0001-strict-po-per-source-demand.md))

49. As an Autoplant procurement officer, I want every PR to originate from exactly one source-demand line (one SO/Forecast/ISO/BTS line), so that I can trace any PR to its single business reason.
50. As an Autoplant procurement officer, when SO1 needs 2 of Product A and SO2 needs 3 of Product A from Vendor V on the same day, I want two separate vendor POs (PO1 qty2 ref SO1, PO2 qty3 ref SO2), not one pooled PO of 5, so that billing and receiving trace per source.
51. As an Autoplant procurement officer, I want each PR to fire its own RFQ to a vendor universe I choose (broadcast-all or a manual subset; no enforced 3-quote rule), so that I control vendor invitation per source.
52. As an Autoplant procurement officer, I want to manually close an RFQ when I have enough quotes, with a configurable auto-close timeout as fallback, so that RFQs don't stall indefinitely.
53. As an Autoplant procurement officer, I want to always actively select one quote (never auto-selected, even for a single quote); if it's the lowest price it passes to budgeting, otherwise it routes to Procurement Head with my recorded reason, so that off-lowest choices are deliberate.
54. As an Autoplant AP officer, I want each vendor PO to have its own 3-way match (PO + GRN + invoice/debit-note) independently, so that there are no pooled-row attribution puzzles.
55. As an Autoplant CFO, I want each vendor PO's payment obligations to attribute to exactly one source-demand's budget bucket, so that cashflow-by-source is unambiguous.
56. As an Autoplant sales user, I want to look at one SO and see the exact set of vendor POs raised for it via a flat AccountAssignment FK query, so that I can report status without asking procurement.
57. As an Autoplant procurement officer, I want every PR sized with MOQ-rounding (`qty = max(qty, max(productMOQ, vendorMOQ))`), so that orders meet the larger of product/vendor minimums.

### G. Manufacturing & subcontracting ([ADR 0003](../adr/0003-manufacturing-always-bts-driven.md), [ADR 0013](../adr/0013-bom-versioning.md), [ADR 0014](../adr/0014-generic-manufacturing-order-two-execution-paths.md))

58. As an Autoplant BTS user, I want a single generic Manufacturing Order with a `productionType` of IN_HOUSE or SUBCONTRACT, so that both execution paths share one record and the identical pre-execution flow.
59. As an Autoplant system, I want each MO to lock its BOM at MO creation (default BOM at that moment, operator-overridable), and never re-explode an in-flight MO, so that recipes don't shift mid-build.
60. As an Autoplant R&D + Finance approver, I want flipping a product's default BOM to require both technical (R&D) and cost (Finance) sign-off, with old BOMs retained and rolled-back ones marked deprecated, so that recipe/cost changes are governed.
61. As an Autoplant system, I want every produced unit's serial/batch record to store the exact BOM used (permanent as-built snapshot), so that warranty/quality investigations can trace how a unit was built.
62. As an Autoplant shop-floor lead (IN_HOUSE), I want to click "issue materials" when assembly begins (stock SL-MAIN → WIP, Movement 261), gated by a configurable approval (default Inventory Head), so that issue is a deliberate, approved step.
63. As an Autoplant dispatch/warehouse coordinator (SUBCONTRACT), I want to trigger Movement 541 (components → vendor virtual SLoc) at truck-loading time, with the same approval gate, so that the physical and system events coincide.
64. As an Autoplant shop-floor lead, when an MO finishes with imperfect yield, I want to declare the actual good-yield count (good units → FERT with serials + BOM snapshot; failed units + consumed components → production-loss write-off via stock adjustment) and close the MO with no rework sub-state, so that closure is final.
65. As an Autoplant production approver, I want mid-flight and partial MO cancellation supported with per-unit handling (completed→released; disassemblable partials→reverse-issue; non-disassemblable→write-off), so that stopping a run is clean.
66. As an Autoplant system, I want subcontract output to return via Movement 542 with scrap allowed to stay at the vendor but usable leftover reconciled (`sent − consumed − scrap = leftover returned`) and brought back, so that material isn't silently lost at the subcontractor.
67. As an Autoplant finance user, I want a subcontracting order to carry its own payment schedule (e.g. 30% advance + 70% on receipt) with Movement 541 blocked until the advance is PAID, mirroring vendor-PO advance gating, so that we don't ship steel before paying the agreed advance.
68. As an Autoplant business owner, I want a customer SO to never spawn an MO — manufactured-FERT shortfall waits ON_HOLD until a BTS-driven MO produces stock that the BTS user manually allocates — so that production stays batched and MO ownership stays with the BTS pool.

### H. Goods receipt (inbound WMS) ([ADR 0002](../adr/0002-stock-state-is-storage-location.md), [ADR 0007](../adr/0007-inventory-valuation-moving-average-default.md))

69. As an Autoplant gate security, I want to log gate entry (vehicle, driver, PO ref, arrival time) when a vendor truck arrives, so that inbound is documented from the gate.
70. As an Autoplant receiving team, I want the GRN to move through fixed stages (Gate Entry → Dock Assignment → Physical Receipt → Quarantine → QC Inspection → QC Sign-off → GRN Posting → Discrepancy → Debit Note/RTV → Handling Unit → Putaway Task → Putaway Confirm → Available → AP Match → Vendor Settlement) with no stage skipped and a configurable actor per stage, so that receiving is consistent and auditable.
71. As an Autoplant warehouse staff, I want unloaded goods to land in Quarantine WH (on the books but blocked from MO consumption) until QC signs off, so that unverified stock can't be consumed.
72. As an Autoplant QC officer, I want to record per-lot/unit outcomes (Accepted / Rejected / Hold) with Hold escalating to the Quality Manager, so that uncertain lots aren't forced to a premature decision.
73. As an Autoplant finance system, I want GRN posting to update the PO line's received qty and post the valuation hit at the current method (Moving Average default, Standard Cost if switched), so that inventory value is correct.
74. As an Autoplant putaway operator, I want the system to suggest a bin (honoring 1-bin=1-SKU hard rule, same-SKU-multi-batch allowed, nearest-empty spillover with consolidation flag) and let me confirm or override, so that recorded bin matches physical placement.
75. As an Autoplant procurement officer, I want two short-receipt situations distinguished — partial GRN (vendor will deliver balance later; PO stays partially open, no debit note) vs permanent short-receipt (vendor won't fulfil; Discrepancy Note + Debit Note + Delivery Challan, PO closes at usable qty) — so that each is handled correctly.
76. As an Autoplant AP officer, I want vendor invoices 3-way matched (PO + GRN + debit notes) with differences pausing settlement for resolution, so that we only pay what we received and owe.
77. As an Autoplant service team, I want a Repair PO (customer-owned, custody-only, no valuation, no bin, skips Quarantine/QC, lands in Repair Zone) to authorise customer-unit repair inbound, so that customer property isn't booked as Autoplant inventory.

### I. Dispatch (outbound WMS) & invoicing ([ADR 0017](../adr/0017-stock-diversion-distinct-document.md), [ADR 0019](../adr/0019-invoice-fires-at-dispatch-hard-gate.md))

78. As an Autoplant warehouse staff, I want dispatch to run a fixed staging sequence (Pick → Pack → Out-check → Delivery Note → Invoice+e-Way Bill gate → RFD → Shipping Label → Load+Gate-Exit/Movement 601 → Customer acknowledgment), with a configurable actor per stage, so that outbound is consistent.
79. As an Autoplant warehouse staff, at Pick I want each manufactured-FERT serial checked against its MO so the production-completion gate (assembly→firmware→test) hard-blocks any unit that didn't pass production, so that we never ship an unbuilt unit. (Trading goods cleared inbound QC instead.)
80. As an Autoplant finance user, I want the Sales Invoice generated before the truck is allowed to leave (a hard blocking gate at dispatch), so that goods never leave un-invoiced and revenue recognition for goods fires at dispatch.
81. As an Autoplant compliance user, I want an e-Way Bill generated only when the item is capex AND invoice value > ₹50,000 (threshold configurable), as part of the same hard gate, so that we follow Autoplant's stated practice.
82. As an Autoplant dispatch coordinator, I want single-shot dispatch by default and partial dispatch only with Dispatch Head approval, so that consignment count is controlled.
83. As an Autoplant dispatch coordinator, I want to choose staging timing per SO (lazy default: pick nothing until all lines READY; eager opt-in: pre-stage ready lines), so that I can trade floor space against turnaround.
84. As an Autoplant system, at Load+Gate-Exit (Movement 601) I want stock moved to the customer's virtual parking spot and status TRANSIT, after which diversion is no longer permitted, so that the point of no return is enforced.
85. As an Autoplant sales user, I want customer acknowledgment (recorded by Autoplant staff, no customer portal in v1) to move the SO to CLOSED, with payment tracked separately and not gating closure, so that closure reflects delivery.

### J. Finance: budget, payments, cashflow ([ADR 0015](../adr/0015-annual-budget-cycle.md))

86. As an Autoplant CFO, I want 12 monthly CAP buckets set once at FY start (Finance drafts, CFO locks), revisable only at year-end, with no carry-forward, so that budgeting matches our annual rhythm.
87. As an Autoplant procurement officer, I want to see current bucket state (used vs CAP) at PO-raise time and a worst-hit-bucket warning when a PO's schedule straddles months, so that I plan around the constraint.
88. As an Autoplant finance user, on PO submit I want a PaymentObligation row auto-created per instalment (with trigger condition and PENDING/PAID status), so that all due outflow is visible in one queue.
89. As an Autoplant finance user, I want vendor production blocked until the advance obligation is marked PAID, with balance obligations re-anchored to the actual GRN date, so that gates mirror real-world vendor behaviour.
90. As an Autoplant finance user, on PO cancellation with a paid advance, I want the system to surface the releasable CAP for manual release (never auto-release), so that already-paid advances aren't falsely returned to budget.
91. As an Autoplant finance user, I want freight captured at SO level (manual entry, no rate master) after procurement finalises vendors, as its own obligation in the planned-dispatch month's bucket, so that freight is a first-class cost.
92. As an Autoplant finance user, I want customer invoices to create incoming obligations per the customer's payment terms, and to allocate received bank payments against open schedules (with partial-payment support), so that A/R is tracked.
93. As an Autoplant finance user, I want the customer credit limit enforced at SO-confirm time against current exposure (confirmed-not-invoiced + invoiced-not-paid), with a tiny configurable overshoot auto-passing and larger overshoot blocking pending CEO override (logged + tagged), so that credit risk is deliberate.

### K. Returns, discrepancy & warranty (folded from the prior narrow PRD) ([ADR 0002](../adr/0002-stock-state-is-storage-location.md), [ADR 0007](../adr/0007-inventory-valuation-moving-average-default.md), [ADR 0019](../adr/0019-invoice-fires-at-dispatch-hard-gate.md), [ADR 0020](../adr/0020-inventory-stock-adjustment-sole-manual-qty-path.md))

94. As an Autoplant sales rep, I want to open one Customer Discrepancy Return against the original SO/DN for a customer-reported issue, so that resolution is routed instead of handled over email.
95. As an Autoplant Sales Manager, I want every Discrepancy Return — regardless of value/type/customer — to require my explicit approval before any CN, return-inbound, or replacement fires, so that no rep can unilaterally issue customer credit. (Explicit exception to value-cliff tiering of [ADR 0006](../adr/0006-value-cliff-approval-thresholds.md); rationale: verbal-claim + collusion risk.)
96. As an Autoplant sales rep, on short-receipt I want to record Path A (dispatch the missing units, line re-opens and re-enters dispatch) or Path B (Credit Note for the missing qty at original unit price; original invoice untouched), so that the customer's net liability is correct and GSTRs reconcile.
97. As an Autoplant warehouse manager, on damage-at-receipt I want the returned unit booked into Damaged WH with full provenance (SO/DN, serial/batch, BOM snapshot), a Credit Note fired on arrival, the SO line re-opened for replacement, and a new value-bearing Invoice fired on replacement dispatch (CN + new invoice net to zero), so that financials are GST-clean and never edit the original invoice.
98. As an Autoplant sales rep, on wrong-item delivered I want one Discrepancy Return with two parallel sub-tracks — A: short-receipt of the correct product (Path A/B); B: inbound return of the non-invoiced wrong product to Quarantine WH (no financial entry) — plus an automatic `WRONG_PICK_DISPATCH_CORRECTION` stock adjustment, so that books match physical reality without phantom transactions.
99. As an Autoplant operations manager, on full refusal at gate I want the truck returned to Airoli (units to Quarantine pending QC), a full-value Credit Note, e-Way-Bill cancellation (within 24h) or reverse e-Way Bill, the SO → CANCELLED (reason CUSTOMER_REFUSED_AT_GATE), and upstream vendor POs into the per-PO decision queue, so that a full reversal is handled end-to-end.
100. As an Autoplant sales rep, when a customer admits the damage is their own fault, I want to refuse to open a Discrepancy Return (machinery is for Autoplant/transit/latent-defect fault only); the customer must raise a fresh PO, so that the system doesn't absorb customer-caused costs. (No `faultAttribution` field exists.)
101. As an Autoplant service team, on a post-close in-warranty failure I want a Repair PO (customer-owned, Repair Zone); repairable → fix and return with no CN/invoice; non-repairable → outcome REPLACED, faulty unit to Scrap/Damaged, fresh FERT shipped as warranty replacement with no CN/invoice/SO and a warranty-loss P&L hit at current valuation, so that warranty obligations are met without billing the customer.
102. As an Autoplant service team, on an out-of-warranty repair I want `pricingMode = OUT_OF_WARRANTY` with a Repair Quote the customer must accept; OPEX items always bill via Service Invoice at return; CAPEX items add a per-case charge/absorb toggle (configurable approver) before the invoice gate, so that OOW pricing is controlled and capex relationships stay flexible.

### L. Stock diversion & inventory adjustment ([ADR 0017](../adr/0017-stock-diversion-distinct-document.md), [ADR 0020](../adr/0020-inventory-stock-adjustment-sole-manual-qty-path.md))

103. As an Autoplant sales manager, I want to divert stock from SO-A to a more-urgent SO-B via a `StockDiversionRequest` document (source, target, mandatory new freight for B, reason, approvals), never a silent edit, so that the act is audited.
104. As an Autoplant admin, I want the diversion initiator roles, approver chain, and approval-threshold-% all configurable, with below-threshold diversions auto-passing, so that we can tune friction.
105. As an Autoplant system, on diversion approval I want AccountAssignment re-tagged (row-split for partials), two-sided budget re-mapping (release A's unpaid obligations, re-debit B with new freight/incremental cost), A's line returned to its upstream wait-state, quote-validity-aware re-procurement, and a customer-delay flag on A, so that the full chain is consistent.
106. As an Autoplant finance user, I want a diversion that pushes B's bucket over CAP to still proceed and be flagged for retroactive reconciliation (more permissive than fresh procurement), so that stock reaches the customer who needs it.
107. As an Autoplant system, I want diversion blocked after Movement 601, for service lines, and for upstream artefacts (PRs/POs/SCOs/WIP), so that only legitimately-divertible allocated stock moves.
108. As an Autoplant inventory user, I want the Inventory Stock Adjustment module to be the only manual path to change qtyOnHand outside goods movements — with reason code, approval (value-cliff; cashflow reasons route through Finance), and a permanent non-deletable audit record — so that manual corrections are governed.
109. As an Autoplant finance user, on a return-to-vendor adjustment I want a reverse-direction PaymentObligation (vendor→Autoplant) anchored to the adjustment and re-anchored to actual receipt date, so that expected refunds are tracked.
110. As an Autoplant inventory user, I want adjustment financial impact auto-computed at current valuation (qty × moving-average cost), and a wrong adjustment corrected only by a new adjustment (never edited/deleted), so that history is intact.

### M. Non-physical & special line types

111. As an Autoplant sales user, I want service lines (DIEN) confirmed complete by a person (on-site engineer or coordinator) with a lightweight checkbox + confirmedBy/At (no mandatory photo/signature in v1) and partial completion billing what's delivered, so that services close on human confirmation.
112. As an Autoplant sales user, I want software-licence lines (NLAG) to trigger invoicing off SO confirm with no licence-issuance state (key delivery is out-of-band), so that licences don't need a workflow step.
113. As an Autoplant sales user, I want a central demo-unit pool (UNBW, non-valuated) with three outcomes (return, write-off, convert-to-sale at standard cost with Sales Manager approval preserving the serial), so that demo units are tracked without per-salesperson pools.
114. As an Autoplant sales user, I want on-site assembly modelled as a non-billable tracking flag (no service line, no price, no gate) while any serialized units inside still pass the Airoli production-completion gate, so that site-assembled orders dispatch and invoice normally.
115. As an Autoplant sales user, I want dropship lines (vendor ships direct to customer) recorded as two paper movements (vendor spot → Autoplant books → customer spot) and two legally-distinct GST sales, with sales-coordinator-recorded dispatch + acknowledgment events, so that the stock invariant and GST trail stay honest without Airoli involvement.

---

## Implementation Decisions

> **Conventions.** Modules are deep: a narrow public interface over substantial encapsulated logic. Interfaces below are described in prose (method name + inputs → effect/return); do not treat them as final signatures or pin file paths. Schema is described at the entity/field level for vocabulary, not as a migration. The SAP-style names (NumberRange, MovementType codes 101/261/541/542/601/632, MaterialType ROH/HALB/FERT/HAWA/DIEN/UNBW/NLAG, AccountAssignment, PricingCondition, PartnerFunction) are adopted from `new-schema2.md` for consistency; their **behaviour** follows CONTEXT.md + ADRs, not the old phase guides.
>
> **Configurability is mandatory ([ADR 0021](../adr/0021-configurability-as-a-first-class-architectural-principle.md)).** Every named role, threshold, duration, stage-actor, valuation method, and report grouping below is a Settings-backed default behind a configuration seam — never a code constant — except the explicitly-listed Hard-limit invariants.

### Layer 1 — Cross-cutting spine

**1. NumberRangeService** — allocates document numbers per (object, fiscal year) with reset policy. Interface: `allocate(object, fiscalYear) → number`. Atomic; no gaps required but no duplicates. Single allocator for SO/PO/PR/RFQ/GRN/DN/MO/SCO/Invoice/CN/etc.

**2. MovementPostingService (stock-ledger engine)** — the single chokepoint for all stock movement; implements [ADR 0002](../adr/0002-stock-state-is-storage-location.md). Interface: `postMovement(movementTypeCode, productId, fromLocation, toLocation, qty, batch?, serials?, voucherRef)`. Effect: writes a bilateral StockLedgerEntry pair (−qty source, +qty dest), updates ProductWarehouseStock per location, and invokes ValuationService for value impact. Movement-type codes are config rows (101 GR, 102 reverse, 122 RTV, 261 issue→WIP, 262 reverse, 311 transfer, 411/632 customer return, 541 →subcontractor, 542 ←subcontractor, 601 dispatch, 602 reverse, 701/702 stocktake, 901 opening, 101_PROD MO completion, 101_REJ QC reject). **Invariant (Hard limit): every unit always has a non-null location; quantity never vanishes.** **Reservation is NOT a movement** — allocation places a claim-tag (see AllocationService), not a location change, until physical pick to Staging.

**3. ValuationService** — system-wide valuation per [ADR 0007](../adr/0007-inventory-valuation-moving-average-default.md). Interface: `currentValuation(productId) → rate`; `applyReceipt(productId, qty, cost)` re-averages (Moving Average default); `valueConsumption(productId, qty) → value`. Standard-Cost mode (configurable, system-wide) tracks purchase-vs-standard variance in a variance ledger. Concurrent receipts must serialize the re-average. Method switch is a deliberate Settings change; in-flight-but-unbooked hits use the new method, already-booked entries are not retroactively re-valued.

**4. ApprovalService** — resolves *who* and *when* for every gate. Interface: `resolveApprover(actionCode) → role` (from `ApprovalRoleMapping`, [ADR 0005](../adr/0005-configurable-approver-roles.md)); `requireApproval(actionCode, value, actorRole) → {autoPass | pendingRequest}` evaluating tiered RolePolicy value-cliffs ([ADR 0006](../adr/0006-value-cliff-approval-thresholds.md)) with `null` = unlimited, **auto-submit** (never hard-block), and **top-tier-suffices** (no cascade). Override gates (credit-limit, locked-budget) are distinct named actions. Multi-approver chains supported (e.g. BTS MO, stock diversion). Defaults are seed data, overridable in Settings.

**5. AuthorizationService (RBAC)** — `can(userRoles, resource, capability, fieldKey?) → boolean` over a `role × resource × capability` matrix with field-level granularity ([ADR 0021](../adr/0021-configurability-as-a-first-class-architectural-principle.md) §1). Shares the role model with ApprovalService (one role registry, not two). Capabilities ≥ {view, create, modify, approve, delete}.

**6. CustomFieldService (master extensibility)** — `defineField(masterType, {key,label,type,required,default,validation,visibility,permissions})` (gated by `manage-custom-fields`); custom values stored in a typed extension/attribute store so adding a column is **data, not a migration** ([ADR 0021](../adr/0021-configurability-as-a-first-class-architectural-principle.md) §2). Custom fields are first-class for search, list columns, validation, export; each carries its own RBAC entry and screen placement.

**7. SettingsService** — single configuration surface (`get/set(key)`), with permissioned, audited changes (who/when/old→new). Holds all configurable defaults: approver mappings, value cliffs, valuation method, RFQ auto-close duration, shortfallTriggerPct (40%), e-Way-Bill threshold (₹50k) + capex rule, credit-overshoot %, diversion threshold/chain, stage-actor roles, etc.

**8. AuditService** — `recordStatusChange(entity, from, to, action, actor, reason)` (StatusHistory; preserves per-stage entry/exit timestamps for future SLA tracking) and `recordFieldChange(entity, field, old, new, actor, txId)` (ChangeDocument). Append-only.

### Layer 2 — Master data

**9. MasterDataService** — products (material type + per-plant planning/sales/purchase/valuation), customers, vendors (+ vendor-product with vendor-MOQ/lead-time/warranty), org hierarchy (Company→Plant→StorageLocation→StorageBin), tax codes, payment-term templates, price-list scaffolding. **Side-effect (Hard rule):** saving a vendor/customer auto-creates exactly one virtual parking spot ([ADR 0009](../adr/0009-virtual-parking-spots-and-stock-invariant.md)); parking spots are never deleted; retire = inactive. **No sell-price master** ([ADR 0008](../adr/0008-sell-prices-not-mastered.md)) — PriceList scaffolding exists for cost/vendor prices only. Plant dimension present on all data but no multi-plant features ([ADR 0018](../adr/0018-single-plant-org-boundary.md)). Custom fields via CustomFieldService.

**10. BOMService** — multiple coexisting BOMs per product with one default (BomDefaultPointer); `explode(bomId, qty)` recursive component breakdown by supply type (STOCK/PROCURE/ASSEMBLY/SUBCONTRACT/SERVICE); `setDefault(bomId)` gated by dual R&D + Finance approval; deprecated BOMs retained, never re-selectable; `snapshotForMO(moId)` and `snapshotForUnit(serial)` capture permanent as-built records ([ADR 0013](../adr/0013-bom-versioning.md)). Trading goods (HAWA) carry no BOM.

### Layer 3 — Demand

**11. SOIntakeService** — two silos ([ADR 0012](../adr/0012-two-silo-so-intake.md)). Silo 1: `uploadExcel(file) → stagingBatch`, `validateStaging`, `commitDraftSO`. Silo 2 (later): `submitPOandBOQ(poFile, boqFile) → aiCrossCheck`, `reviewAndConfirm(reviewedRows)` (every deviation manually confirmed, no silent precedence). **Hard-stop on missing master** ([ADR 0011](../adr/0011-master-data-first-intake.md)) — no inline create. Prices taken from PO/Excel verbatim ([ADR 0008](../adr/0008-sell-prices-not-mastered.md)); GST/discount/freight as PricingCondition rows. One PO → one SO, one ship-to ([ADR 0010](../adr/0010-customer-po-to-so-one-to-one.md)); PartnerFunction snapshots (SOLD_TO/SHIP_TO/BILL_TO/PAYER) freeze addresses; GST keyed off ship-to state. SO lifecycle states per CONTEXT.md; **no amendment workflow** ([ADR 0016](../adr/0016-so-amendments-out-of-scope.md)).

**12. DemandTrackService** — `createForecast`/`approveForecast` (approved forecast → straight to budgeting/procurement, no allocation gate, no reservation, no MO); `createInternalSO(type)` (SURESH_PO etc.), `promoteISOtoSO` (mandatory Sales-Manager variance acknowledgment), ghost-ISO forcing decision at promiseDate+30; `createBTSPlan`/`createBTSOrder` (manual, MOQ-rounded, two-approval gate, no auto-spawn). Surfaces the three BTS dashboard signals. Per [ADR 0003](../adr/0003-manufacturing-always-bts-driven.md), [ADR 0004](../adr/0004-manual-stock-allocation-gate.md).

**13. AllocationService** — manual gate ([ADR 0004](../adr/0004-manual-stock-allocation-gate.md)). `allocate(soLine, fromStockQty, toProcureQty)` places claim-tags (not movements) on units, then spawns reservations/PRs/MOs *after* the human decision. Manufactured-FERT shortfall → ON_HOLD (BTS pool); trading-good shortfall → direct PR. Internal SOs pass the same gate. Inventory never rejects an SO. `confirmSO()` has **no** procurement/manufacturing side-effects.

### Layer 4 — Procurement ([ADR 0001](../adr/0001-strict-po-per-source-demand.md))

**14. ProcurementRequisitionService** — `createPR(sourceRef, sourceTable ∈ {SOItem|ForecastItem|InternalSOItem|BuildToStockPlanItem}, productId, qty, neededBy)`. **Invariant: exactly one (sourceTable, sourceRef) per PR.** MOQ-rounding: `qty = max(qty, max(productMOQ, vendorMOQ))`.

**15. RFQService** — `createRFQ(prId, vendorIds, openDuration)` (**one PR per RFQ**, no pooling), `submitQuote`, `closeRFQ` (manual or auto after configurable duration), `selectQuote` (always manual; off-lowest routes to Procurement Head with reason; price is the privileged dimension).

**16. VendorPOService** — `createVendorPO(rfqId, acceptedQuoteId, paymentSchedule)` (**one PO per accepted RFQ**, single source line), emits PaymentObligation rows; `submitVendorPO`; `cancelVendorPO`. Advance gate: vendor production blocked until advance PAID; balance re-anchored to GRN.

**17. AccountAssignmentService** — flat `(docId, docType, sourceTable, sourceRef)` table, single FK ([ADR 0001](../adr/0001-strict-po-per-source-demand.md)). `traceSourceForDoc(doc) → one source`; `listAllDocsForSource(source) → chain`. Polymorphic re-tag supported for ISO→SO promotion and diversion row-splits, but never multi-source-per-PO.

### Layer 5 — Manufacturing ([ADR 0003](../adr/0003-manufacturing-always-bts-driven.md), [ADR 0014](../adr/0014-generic-manufacturing-order-two-execution-paths.md))

**18. ManufacturingOrderService** — generic MO with `productionType ∈ {IN_HOUSE, SUBCONTRACT}`; AccountAssignment always `BuildToStockPlanItem` for manufactured FERT (never SOItem). `createMO` (locks default BOM, operator-overridable), `issueMaterials` (IN_HOUSE: Movement 261 SL-MAIN→WIP; SUBCONTRACT: Movement 541 → vendor SLoc; both behind configurable approval, default Inventory Head), `completeMO(goodYield)` (good→FERT with serial+BOM snapshot via Movement 101_PROD; failed→production-loss write-off; final closure, no rework state), `cancelMO`/`partialCancelMO` (per-unit-state handling). Production-completion gate state lives on the serial for Dispatch to check.

**19. SubcontractingService** — SCO with own payment schedule (advance gates Movement 541); `receiveOutput` (Movement 542); leftover reconciliation `sent − consumed − scrap = leftover returned` (scrap stays at vendor, usable leftover returns); jobwork payment mirrors vendor-PO pattern. (Leftover-return movement codes TBD — see Deferred.)

### Layer 6 — Fulfilment & finance

**20. GoodsReceiptService** — staged GRN ([ADR 0002](../adr/0002-stock-state-is-storage-location.md), [ADR 0007](../adr/0007-inventory-valuation-moving-average-default.md)): Gate Entry → Dock → Physical Receipt → Quarantine → QC (Accept/Reject/Hold) → QC Sign-off → GRN Posting (valuation hit, PO line update) → Discrepancy → Debit Note/RTV → Handling Unit → Putaway (suggest+confirm bin; 1-bin=1-SKU hard rule) → Available → AP 3-way match → Vendor Settlement. Each stage a configurable actor. Distinguishes partial GRN vs permanent short-receipt. Repair-PO inbound is a separate custody-only path (Repair Zone, unvaluated, skips Quarantine/QC/bin).

**21. DispatchService** — staged outbound ([ADR 0019](../adr/0019-invoice-fires-at-dispatch-hard-gate.md)): Pick (production-completion gate on FERT serials) → Pack → Out-check → Delivery Note → **Invoice + e-Way-Bill hard gate** → RFD → Shipping Label → Load+Gate-Exit (Movement 601 → customer parking spot, status TRANSIT, diversion locked). Single-shot default; partial needs Dispatch-Head approval. Per-SO staging timing (lazy default / eager opt-in). Customer acknowledgment → SO CLOSED.

**22. InvoiceService** — `fireInvoiceAtDispatch(dispatchId)` (hard gate; **invoice locked once fired** — Hard limit per [ADR 0019](../adr/0019-invoice-fires-at-dispatch-hard-gate.md)); e-Way-Bill rule (capex AND >₹50k, configurable); `fireReplacementInvoice` tags REPLACEMENT_INVOICE linked to original + CN. Software-licence (NLAG) invoices off SO confirm. (Billed-service & mixed-SO invoice timing TBD — see Deferred.)

**23. CreditNoteService** — `createCreditNote(againstInvoiceId, lines|full, reason)`, `postCreditNote`; **never modifies/cancels the original invoice** (Hard limit); CN value uses original SO unit price (not valuation); encapsulates GST-portal interaction incl. `cancelEWayBillForReturn` (within-24h cancel or reverse e-Way Bill). DiscrepancyReturn and WarrantyRepair call into this, not GST APIs directly.

**24. PaymentService** — PaymentEntry (INCOMING/OUTGOING) + PaymentReference allocation (1-to-1, 1-to-many, partial); marks PaymentObligation PAID; vendor advance/balance gating; reverse-direction obligations for return-to-vendor refunds. The IMS records payments; bank transfers happen out-of-band. (Customer payment matching mechanics & advances TBD — see Deferred.)

**25. BudgetService** — annual cycle ([ADR 0015](../adr/0015-annual-budget-cycle.md)): 12 monthly buckets, Finance drafts / CFO locks, no carry-forward, company-level CAP. Straddle simulation + worst-bucket warning at PO-raise. CAP not auto-released on cancellation (manual Finance release). Over-CAP escalation bands (thresholds TBD).

**26. CashflowObligationService** — PaymentObligation as the atomic bucket-anchored cashflow fact: `fanout(source, schedule, direction)`, `reanchorOnEvent(obligation, actualDate)` (e.g. GRN/dispatch), `shift(obligation, toBucket, reason, cascadeBatchId)` with ObligationShiftEvent audit; status chain ESTIMATED→PROJECTED→CONFIRMED→PAID. Freight (DispatchCost) is a first-class obligation. Diversion-over-CAP proceeds + flags for reconciliation.

**27. StockDiversionService** — distinct `StockDiversionRequest` doc ([ADR 0017](../adr/0017-stock-diversion-distinct-document.md)): configurable initiator roles + approver chain + threshold-%; on approve: AccountAssignment re-tag (row-split for partial), two-sided budget re-mapping, A's line → upstream wait-state, quote-validity-aware re-procurement, customer-delay flag. Blocked after Movement 601, for service lines, and for upstream artefacts.

**28. InventoryStockAdjustmentService** — sole manual qty-correction path ([ADR 0020](../adr/0020-inventory-stock-adjustment-sole-manual-qty-path.md)): reason codes (return-to-vendor [cashflow], write-off/scrap, physical-count, production-loss, mo-cancellation-loss, wrong-pick-correction, warranty-loss, …); approval per value-cliff (cashflow reasons also route Finance); auto valuation impact; reverse-direction obligation for refunds; **append-only** (correct via new adjustment, never edit/delete). All other modules route manual qty changes here.

**29. CustomerDiscrepancyReturnService** — one doc, 4 types (SHORT_RECEIPT, DAMAGE_AT_RECEIPT, WRONG_ITEM, FULL_REFUSAL); **universal Sales-Manager approval before any sub-track fires** (explicit exception to [ADR 0006](../adr/0006-value-cliff-approval-thresholds.md), no value-cliff bypass; configurable role). Sub-tracks orchestrate CreditNoteService, MovementPostingService (Damaged/Quarantine WH per [ADR 0002](../adr/0002-stock-state-is-storage-location.md)), InventoryStockAdjustmentService (WRONG_PICK_DISPATCH_CORRECTION), and SO re-open. **No `faultAttribution` field** — customer-fault claims refused at intake.

**30. WarrantyRepairService** — Repair PO (customer-owned, Repair Zone, unvaluated, skips Quarantine/QC/bin); `pricingMode ∈ {WARRANTY, OUT_OF_WARRANTY}`; state machine below. OOW: Repair Quote → customer accept → repair → Service Invoice at return (OPEX always; CAPEX gated by configurable charge/absorb toggle, default approver TBD). Non-repairable warranty → REPLACED (faulty→Scrap/Damaged; fresh FERT shipped; warranty-loss P&L at current valuation; no CN/invoice/SO).

```
# WarrantyRepairService state machine (decision-encoding, from design)
OPENED → DIAGNOSED
  → (OOW)      AWAITING_QUOTE_ACCEPT → IN_REPAIR
  → (WARRANTY) IN_REPAIR
IN_REPAIR → completeRepair(REPAIRED) → AWAITING_OUTBOUND     → DISPATCHED → CLOSED
IN_REPAIR → completeRepair(REPLACED) → AWAITING_REPLACEMENT  → DISPATCHED → CLOSED
# CAPEX + OOW: setCapexChargeToggle(charge) required before dispatch gate.
```

### Schema vocabulary (entity-level, adopted from new-schema2.md; behaviour per ADRs)

Config: NumberRange, MovementType, MaterialType, ItemCategory, DocStatusMaster/Transition, TaxCode, PaymentTermsTemplate, Setting, ApprovalRoleMapping, RolePolicy, CustomFieldDefinition + value store. Org: Company, Plant, StorageLocation (PHYSICAL + VIRTUAL_VENDOR/VIRTUAL_CUSTOMER + WIP/QI_HOLD/REJECTED/SCRAP/TRANSIT + Damaged/Short/Repair), StorageBin. Masters: UOM, ItemGroup, ProductMaster (+ProductPlantData/SalesData/PurchaseData/Valuation), Customer(+Address), Vendor(+Address, VendorProduct), BOM(+BOMItem, BomDefaultPointer). Cross-cutting: AccountAssignment (flat FK — [ADR 0001](../adr/0001-strict-po-per-source-demand.md)), PricingCondition, PartnerFunction (frozen address snapshot). Demand: SalesOrder/SOItem, SalesForecast/ForecastItem, InternalSalesOrder/Item, BuildToStockPlan/Item, StockReservation (claim-tag). Procurement: PurchaseRequisition/PRItem, RFQBroadcast/Item/Vendor/Quote, PurchaseOrder/POItem, PaymentSchedule. Manufacturing: ManufacturingOrder/MOComponent, MaterialIssue/Item/Serial, SubcontractingOrder/Receipt. Inventory: StockLedgerEntry, ProductWarehouseStock, MaterialDocument/Item, WarehouseAdjustment (→ via InventoryStockAdjustmentService), Batch, SerialNo. Inbound: GRN/GRNItem, QualityInspection/Result, DebitNote, DeliveryChallan. Outbound: DispatchNote/Item/Serial, DispatchCost. Finance: Invoice/Item, CreditNote, VendorInvoice/Item, PaymentEntry/Reference, GLAccount, JournalEntry/Line, BudgetCycle/Bucket, PaymentObligation, ObligationShiftEvent, BudgetEscalation. Exceptions: StockDiversion, CustomerDiscrepancyReturn, RepairPO. Audit/auth: User, RolePolicy, Session, StatusHistory, ChangeDocument, Notification, Attachment.

### Hard-limit invariants (NOT configurable — [ADR 0021](../adr/0021-configurability-as-a-first-class-architectural-principle.md))

- Stock-never-null / quantity-conserved ([ADR 0002](../adr/0002-stock-state-is-storage-location.md), [ADR 0009](../adr/0009-virtual-parking-spots-and-stock-invariant.md)).
- Append-only financial/audit records; invoices locked once fired ([ADR 0019](../adr/0019-invoice-fires-at-dispatch-hard-gate.md)); adjustments corrected only by new adjustments ([ADR 0020](../adr/0020-inventory-stock-adjustment-sole-manual-qty-path.md)).
- GST place-of-supply *computation* ([ADR 0010](../adr/0010-customer-po-to-so-one-to-one.md)) — thresholds configurable, legal logic fixed.
- One-source-per-PO ([ADR 0001](../adr/0001-strict-po-per-source-demand.md)) and manufacturing-is-BTS-driven ([ADR 0003](../adr/0003-manufacturing-always-bts-driven.md)) are structural; changing them requires a superseding ADR, not a Settings toggle.

---

## Testing Decisions

**Philosophy.** Test **external behaviour only** — what a module's public interface does in response to inputs and what observable side-effects it produces (state transitions, downstream service calls, emitted documents, ledger postings). Never test private helpers, internal data shape, or invocation order of internals. A test that breaks when an internal field is renamed but public behaviour is unchanged is a bad test. Assert downstream effects by spying on the *next* service's public interface (e.g. wrong-pick correction → assert InventoryStockAdjustmentService was called with `WRONG_PICK_DISPATCH_CORRECTION`, not a stock-table mutation).

**Prior art.** None — greenfield Next.js 16 / React 19 / TypeScript. Test framework (Vitest/Jest, Playwright for E2E) is an implementation-time choice; not pre-committed. Per the decision to test **all modules**, each module below gets an external-behaviour suite.

**Per-module test coverage (all 30 modules):**

- **NumberRange** — uniqueness under concurrency; reset policy per fiscal year.
- **MovementPosting** — every movement writes a balanced bilateral pair; location never null; reservation does NOT post a movement; valuation hook invoked; reversal codes restore prior position.
- **Valuation** — moving-average re-averages correctly on receipt; consumption valued at current rate; concurrent receipts serialize; Standard-Cost mode writes variance; method-switch does not retroactively re-value booked entries.
- **Approval** — approver resolved from mapping (not hardcoded); above-cliff auto-submits a pending request (never hard-blocks); top-tier-suffices (no cascade); override gates independent of cliffs.
- **Authorization** — matrix allows/denies per role×resource×capability; field-level view-without-edit enforced.
- **CustomField** — defining a field is permission-gated; values validate per type; field appears in search/list/export; field RBAC enforced.
- **Settings** — change is permissioned + audited (old→new); consumers read current value.
- **Audit** — every status change & field change recorded with actor/time/reason; append-only.
- **MasterData** — saving vendor/customer auto-creates exactly one parking spot; retire = inactive (spot retained); no sell-price master; plant dimension present.
- **BOM** — multiple BOMs coexist with one default; default-flip requires R&D+Finance; in-flight MO never re-explodes; as-built snapshot permanent; deprecated not re-selectable; explosion classifies supply types.
- **SOIntake** — Silo 1 commits a valid draft; missing master hard-stops (no inline create); price taken verbatim from PO (no master lookup, no mismatch check); GST keyed off ship-to; address frozen; Silo 2 surfaces every deviation, commits only after manual confirm; no amendment path exists.
- **DemandTrack** — approved forecast skips allocation gate & reservation & MO; ISO dispatch-gated until promotion; promotion requires variance ack; ghost-ISO forces decision at promiseDate+30; BTS MO needs two approvals; no auto-spawn; MOQ rounding.
- **Allocation** — gate places claim-tags not movements; confirmSO has no PR/MO side-effects; FERT shortfall→ON_HOLD, trading shortfall→PR; inventory never rejects an SO; internal SOs pass the gate.
- **ProcurementRequisition** — exactly one source per PR; MOQ rounding to max(product,vendor).
- **RFQ** — one PR per RFQ (no pooling); manual close + auto-close timeout; quote selection always manual; off-lowest routes to Procurement Head.
- **VendorPO** — one PO per accepted RFQ; same-vendor-same-product across 2 SOs → 2 POs; obligations emitted; advance gate blocks production until PAID.
- **AccountAssignment** — single source per doc; `traceSourceForDoc` returns one; `listAllDocsForSource` returns full chain; re-tag for ISO→SO and diversion splits never produces multi-source PO.
- **ManufacturingOrder** — AccountAssignment always BTS (never SOItem) for FERT; BOM locked at creation; material-issue gated by configurable approver; imperfect yield closes MO + writes off failures; cancellation per-unit handling; production-completion state set on serial.
- **Subcontracting** — 541 blocked until advance PAID; 542 receives output; leftover reconciliation balances; scrap stays at vendor.
- **GoodsReceipt** — stages cannot be skipped; Quarantine blocks MO consumption; QC Hold escalates; posting updates PO line + valuation; bin suggest honors 1-bin=1-SKU; partial-GRN vs permanent-short-receipt branch correctly; 3-way match pauses on mismatch.
- **Dispatch** — production-completion gate blocks unbuilt FERT at pick; invoice hard-gate blocks truck until invoice fired; e-Way-Bill only when capex AND >₹50k; partial needs Dispatch-Head approval; Movement 601 moves to customer spot + locks diversion; acknowledgment closes SO.
- **Invoice** — fires at dispatch; locked once fired (immutable); replacement invoice tagged + linked; NLAG fires at SO confirm.
- **CreditNote** — never modifies original invoice; CN value uses original SO unit price; e-Way-Bill within-24h cancel vs reverse generation; GST payload correct (mock).
- **Payment** — allocation 1-to-1/1-to-many/partial; obligation flips PAID; vendor advance/balance gating; reverse obligation on return-to-vendor.
- **Budget** — buckets set once, CFO-locked, no carry-forward; straddle warning; CAP not auto-released on cancel; over-CAP escalates.
- **CashflowObligation** — fanout per schedule; reanchor on GRN/dispatch; shift writes ObligationShiftEvent with cascadeBatchId; status chain transitions; diversion-over-CAP proceeds + flags.
- **StockDiversion** — distinct doc (never silent edit); configurable chain/threshold (below-threshold auto-pass); two-sided budget re-map; A returns to upstream state; blocked after 601 / for services / for upstream artefacts.
- **InventoryStockAdjustment** — only manual qty path; reason+approval required; cashflow reasons route Finance; auto valuation impact; append-only (correction = new entry).
- **CustomerDiscrepancyReturn** — open → PENDING_APPROVAL fires nothing; approval fires configured sub-tracks, rejection fires nothing; each of 4 types routes correctly; wrong-item fires both sub-tracks + auto adjustment; universal Sales-Manager approval from mapping; full audit; no faultAttribution field.
- **WarrantyRepair** — opens customer-owned (no valuation); WARRANTY repaired/replaced fire no invoice (+ warranty-loss on replace); OOW+OPEX bills at return; OOW+CAPEX requires charge-toggle before dispatch; illegal state transitions rejected.

**Cross-cutting invariant tests** — valuation-method switch does not re-value booked entries across discrepancy/warranty flows; Damaged-WH provenance preserved end-to-end; every returned unit lands in the correct warehouse-as-state; configurable roles/thresholds are read from Settings, never hardcoded.

---

## Out of Scope

Deferred per CONTEXT.md "Deferred questions" and explicit session decisions — **do not silently design around these; each needs resolution (ideally a new ADR) before its area is built:**

- **Billed-service invoice timing** for genuinely-paid service lines, and mixed goods+service SOs (combined vs split invoice; service GST at completion vs goods GST at dispatch). (On-site assembly is non-billable and is in scope as a tracking flag.)
- **Disputed-fault customer claims** (customer says transit, Autoplant suspects customer-handling); **multi-unit damage** batched UX; **latent-defect upstream quality escalation** (sibling units on same MO/batch); **temporary refusal at gate**.
- **Customer payment matching mechanics & customer advances** (allocation, carry-forward, refunds).
- **e-invoice / IRN generation** against the GST portal (beyond e-Way-Bill cancel/reverse already in scope).
- **Period-close mechanics**, **over-CAP escalation band thresholds**, **granularity switch**, cashflow-projection materialised view.
- **Definition of "lowest price"** (unit price vs landed cost incl. freight/taxes).
- **Allocation-gate UI/queue mechanics** (partial-fulfilment capture, multi-SO split reconciliation).
- **Authority for customer-master creation**; locking remaining configurable-default values (RFQ auto-close duration, etc.).
- **Capex-OOW charge/absorb default approver**; **subcontract leftover-return movement codes**; **LED ship-as-parts production-gate/MO physicality**; **GRN-before-QC inversion**; **out-check fail handling** (per-unit design proposed in CONTEXT.md, to be confirmed).
- **Dropship failure handling** (short-ship/rejection/warranty when goods never touched Autoplant).
- **SLA-based stage tracking** (architecture preserves per-stage timestamps via StatusHistory to layer this on later).
- **Customer-facing portal** — v1 is Autoplant-staff-mediated.
- **Detailed UI/frontend pages** — this PRD specifies module/service behaviour and flow; the Next.js routes/forms surfacing them are a follow-up UI PRD (configurability of views per [ADR 0021](../adr/0021-configurability-as-a-first-class-architectural-principle.md) §4 still applies).
- **Multi-plant features** — plant dimension preserved, features deferred ([ADR 0018](../adr/0018-single-plant-org-boundary.md)).

---

## Further Notes

### ADR cross-reference matrix

| ADR | Title | Primary modules |
|---|---|---|
| [0001](../adr/0001-strict-po-per-source-demand.md) | Strict PO-per-source-demand | ProcurementRequisition, RFQ, VendorPO, AccountAssignment |
| [0002](../adr/0002-stock-state-is-storage-location.md) | Stock state IS storage location | MovementPosting, Allocation, all warehouse flows |
| [0003](../adr/0003-manufacturing-always-bts-driven.md) | Manufacturing always BTS-driven | DemandTrack, ManufacturingOrder, Allocation |
| [0004](../adr/0004-manual-stock-allocation-gate.md) | Manual allocation gate | Allocation, SOIntake |
| [0005](../adr/0005-configurable-approver-roles.md) | Configurable approver roles | Approval, all gated flows |
| [0006](../adr/0006-value-cliff-approval-thresholds.md) | Value-cliff thresholds | Approval (exception: DiscrepancyReturn universal gate) |
| [0007](../adr/0007-inventory-valuation-moving-average-default.md) | Moving-average valuation | Valuation, GoodsReceipt, Adjustment, Discrepancy, Warranty |
| [0008](../adr/0008-sell-prices-not-mastered.md) | Sell prices not mastered | SOIntake, MasterData |
| [0009](../adr/0009-virtual-parking-spots-and-stock-invariant.md) | Virtual parking spots | MasterData, MovementPosting |
| [0010](../adr/0010-customer-po-to-so-one-to-one.md) | PO↔SO one-to-one, GST by ship-to | SOIntake |
| [0011](../adr/0011-master-data-first-intake.md) | Master-data-first intake | SOIntake, MasterData |
| [0012](../adr/0012-two-silo-so-intake.md) | Two-silo SO intake | SOIntake |
| [0013](../adr/0013-bom-versioning.md) | BOM versioning | BOM, ManufacturingOrder |
| [0014](../adr/0014-generic-manufacturing-order-two-execution-paths.md) | Generic MO, two paths | ManufacturingOrder, Subcontracting |
| [0015](../adr/0015-annual-budget-cycle.md) | Annual budget cycle | Budget, CashflowObligation |
| [0016](../adr/0016-so-amendments-out-of-scope.md) | No SO amendments | SOIntake |
| [0017](../adr/0017-stock-diversion-distinct-document.md) | Stock diversion document | StockDiversion, CashflowObligation |
| [0018](../adr/0018-single-plant-org-boundary.md) | Single-plant boundary | MasterData, Budget |
| [0019](../adr/0019-invoice-fires-at-dispatch-hard-gate.md) | Invoice at dispatch hard gate | Dispatch, Invoice, CreditNote |
| [0020](../adr/0020-inventory-stock-adjustment-sole-manual-qty-path.md) | Stock adjustment sole manual path | InventoryStockAdjustment, all qty corrections |
| [0021](../adr/0021-configurability-as-a-first-class-architectural-principle.md) | Configurability first-class | Authorization, CustomField, Settings, Approval (governs all) |

### PRD-scoped decisions that do not need their own ADR

- **Universal Sales-Manager approval on Discrepancy Return** — explicit, documented exception to [ADR 0006](../adr/0006-value-cliff-approval-thresholds.md); blast radius one module.
- **No `faultAttribution` field** on Discrepancy Return — customer-fault claims refused at intake.
- **`pricingMode` enum** (WARRANTY/OUT_OF_WARRANTY) on Repair PO — scoped to WarrantyRepair.

### Suggested build order

Large PRD — build in iterations, locking the spine first so everything above it is safe:

1. **Spine** — NumberRange, MovementPosting, Valuation, Approval, Authorization, Settings, Audit, CustomField. (Encodes [ADR 0002](../adr/0002-stock-state-is-storage-location.md), [0005](../adr/0005-configurable-approver-roles.md), [0006](../adr/0006-value-cliff-approval-thresholds.md), [0007](../adr/0007-inventory-valuation-moving-average-default.md), [0021](../adr/0021-configurability-as-a-first-class-architectural-principle.md).)
2. **Masters** — MasterData (+parking spots), BOM.
3. **Procurement backbone** — ProcurementRequisition, RFQ, VendorPO, AccountAssignment (locks [ADR 0001](../adr/0001-strict-po-per-source-demand.md) data shape early).
4. **Demand** — SOIntake (Silo 1), DemandTrack, Allocation.
5. **Manufacturing** — ManufacturingOrder, Subcontracting.
6. **Inbound/Outbound** — GoodsReceipt, Dispatch, Invoice, CreditNote.
7. **Finance** — Budget, CashflowObligation, Payment.
8. **Exceptions** — StockDiversion, InventoryStockAdjustment, CustomerDiscrepancyReturn, WarrantyRepair.
9. **Later** — SOIntake Silo 2 (AI), UI PRD, deferred items as their ADRs land.

### Operational

- **CONTEXT.md is authoritative**; ADRs record decisions; this PRD is the build spec across them. Conflicts must be raised before implementation.
- **Configurability is a build requirement, not a nice-to-have** ([ADR 0021](../adr/0021-configurability-as-a-first-class-architectural-principle.md)): the permission matrix, custom-field store, configurable-workflow/approval engine, and config audit are foundational spine work (step 1), not retrofits.
- **No issue tracker configured** at PRD-write time. This file is the PRD; transfer to the tracker (Linear/GitHub/Jira) and apply the `ready-for-agent` label when one exists.
- **"NOT the Next.js you know"** — `material-management-system/CLAUDE.md`/`AGENTS.md` warn that the bundled Next.js 16.2.6 has breaking changes; read `node_modules/next/dist/docs/` before writing code.
