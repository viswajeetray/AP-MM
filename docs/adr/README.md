# Architecture Decision Records — AP-IMS

This directory records the significant, hard-to-reverse architectural decisions for the Autoplant Inventory Management System (AP-IMS / Materials Management). Each ADR captures the context, the decision, the alternatives weighed, and the consequences — so a future reader (or a future ADR that supersedes it) understands *why* the structure is the way it is.

The canonical domain glossary is `CONTEXT.md` at the repository root; these ADRs distil its structural decisions into the standard ADR format. Where `CONTEXT.md` and the older workflow guides disagree, **CONTEXT.md wins** (and so do these ADRs).

**Do not silently change a decided model — supersede it with a new ADR.** The data shape of large parts of the system depends on these choices.

> **Read [ADR 0021](0021-configurability-as-a-first-class-architectural-principle.md) first.** It is a foundational, cross-cutting decision that governs *how* every other ADR is implemented: the behaviours named in the other ADRs are **seed defaults behind configuration seams** (configurable RBAC, user-extensible master fields, configurable flows/thresholds/views), bounded only by a small set of load-bearing data-integrity and statutory invariants.

## Index

| ADR | Title | Status |
|-----|-------|--------|
| [0001](0001-strict-po-per-source-demand.md) | Strict PO-per-Source-Demand (No Pooled Procurement) | Accepted |
| [0002](0002-stock-state-is-storage-location.md) | Stock State IS Storage Location (Single Flat Location Dimension) | Accepted |
| [0003](0003-manufacturing-always-bts-driven.md) | Manufacturing Is Always BTS-Driven, Never Directly SO-Driven | Accepted |
| [0004](0004-manual-stock-allocation-gate.md) | Manual Stock Allocation Gate (No Auto-Reservation, No SO-to-SO Race) | Accepted |
| [0005](0005-configurable-approver-roles.md) | Configurable Approver Roles via a Central Mapping | Accepted |
| [0006](0006-value-cliff-approval-thresholds.md) | Value-Cliff Approval Thresholds (Auto-Submit, Top-Tier-Suffices) | Accepted |
| [0007](0007-inventory-valuation-moving-average-default.md) | Inventory Valuation — Moving Average Default, Standard Cost Configurable | Accepted |
| [0008](0008-sell-prices-not-mastered.md) | Sell Prices Are Not Mastered — Price Comes From the Customer PO | Accepted |
| [0009](0009-virtual-parking-spots-and-stock-invariant.md) | Virtual Parking Spots & the "Every Unit Lives Somewhere" Invariant | Accepted |
| [0010](0010-customer-po-to-so-one-to-one.md) | Customer PO ↔ Sales Order Is One-to-One, Single Ship-To | Accepted |
| [0011](0011-master-data-first-intake.md) | Master-Data-First Intake (No Inline Master Creation) | Accepted |
| [0012](0012-two-silo-so-intake.md) | Two-Silo Sales-Order Intake (Excel-First, AI-Assisted Later) | Accepted |
| [0013](0013-bom-versioning.md) | BOM Versioning (Coexisting Recipes, Controlled Default Flip, As-Built Snapshot) | Accepted |
| [0014](0014-generic-manufacturing-order-two-execution-paths.md) | Generic Manufacturing Order With Two Execution Paths (In-House / Subcontract) | Accepted |
| [0015](0015-annual-budget-cycle.md) | Annual Budget Cycle With Locked CAP Buckets | Accepted |
| [0016](0016-so-amendments-out-of-scope.md) | Sales-Order Amendments Are Out of Scope (Cancel + New PO Only) | Accepted |
| [0017](0017-stock-diversion-distinct-document.md) | Stock Diversion as a Distinct Audited Document | Accepted |
| [0018](0018-single-plant-org-boundary.md) | Single-Plant Org Boundary (Schema-Ready, Multi-Plant Deferred) | Accepted |
| [0019](0019-invoice-fires-at-dispatch-hard-gate.md) | Invoice Fires at Dispatch as a Hard Gate (Goods Lines) | Accepted |
| [0020](0020-inventory-stock-adjustment-sole-manual-qty-path.md) | Inventory Stock Adjustment as the Sole Manual Quantity-Correction Path | Accepted |
| [0021](0021-configurability-as-a-first-class-architectural-principle.md) | **Configurability as a First-Class Architectural Principle (Foundational)** | Accepted |

## Conventions

- **Filename:** `NNNN-kebab-case-title.md`, zero-padded sequential number.
- **Status:** `Proposed` → `Accepted` → (`Superseded by NNNN` / `Deprecated`). Never edit a decided ADR's substance; write a superseding one.
- **Structure:** Status / Date / Deciders, then Context, Decision, Alternatives Considered, Consequences (Positive / Negative / Neutral), References.

## Not yet decided

Several areas in `CONTEXT.md` → "Deferred questions" are deliberately unresolved (billed-service invoice timing, disputed-fault returns, dropship failure handling, period-close mechanics, over-CAP escalation bands, GRN-before-QC inversion, out-check fail handling, several default Settings values, and assorted approver defaults). These should each become an ADR as they are grilled and settled — not designed around silently.
