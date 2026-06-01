# ADR 0021: Configurability as a First-Class Architectural Principle (Foundational)

- **Status:** Accepted
- **Date:** 2026-05-29
- **Deciders:** Single owner / business stakeholder (Autoplant)
- **Scope:** Foundational / cross-cutting — this ADR governs *how* every other ADR is implemented.

---

## Context

AP-IMS is being built as an industry-standard ERP, not a single-tenant bespoke tool. Every ERP that survives (SAP, Oracle, ERPNext, Odoo, Dynamics) shares one trait: the customer can reshape the system to their process **without a code change** — roles and permissions, document/master fields, valuation methods, approval flows, report groupings, terminology. A system whose behaviour is welded into code becomes obsolete the moment the org restructures, a new regulation lands, or a new tenant with slightly different rules adopts it.

Several other ADRs in this directory deliberately fix a **default** behaviour to keep v1 coherent and testable — strict PO-per-source-demand ([0001](0001-strict-po-per-source-demand.md)), Moving Average valuation ([0007](0007-inventory-valuation-moving-average-default.md)), BTS-driven manufacturing ([0003](0003-manufacturing-always-bts-driven.md)), the dispatch hard-gate ([0019](0019-invoice-fires-at-dispatch-hard-gate.md)), and so on. Those decisions describe **what ships on day one and what the seed configuration is** — they are **not** licences to hardcode. The user's intent is explicit and overriding: *keep as much as possible configurable, through the architecture and the UI, so that in the future a user can change behaviour themselves.*

Concrete examples the user gave:
- A user who later wants Moving Average inventory valuation (or Standard Cost) can switch it themselves.
- A user who wants "one product procured through multiple processes shown distinctly" can turn that view on.
- A user can assign roles and decide **which role may access / view / modify which module, action, or field**.
- For **master data**, a permitted user can **add a new column/field** to a master (customer, product, vendor, etc.) to fit their own requirements — gated by whether they have that permission.

## Decision

**Configurability is a first-class, non-negotiable architectural requirement. Wherever a behaviour, role, threshold, field set, flow step, or view is plausibly org-specific, it MUST be expressed as data (configuration) and editable through the UI by a suitably-permitted user — never welded into code.**

This principle **takes precedence over the surface behaviour of every other ADR**: where another ADR names a specific behaviour, that behaviour is the **default seed configuration**, and the implementation must leave a configuration seam so it can be changed without a deploy — unless this ADR's "Hard limits" below say otherwise.

Configurability is required across at least these dimensions:

### 1. Role-Based Access Control (RBAC) — fully configurable matrix
- A permissioned admin defines **roles** and assigns **users** to roles (multi-role supported).
- For every **module, action, document type, and field**, the system resolves access from a **permission matrix** (`role × resource × capability`), where capability is at least `view` / `create` / `modify` / `approve` / `delete`.
- **Field-level permissions** are in scope, not just module-level — a role may view a field but not modify it.
- This is the same registry that resolves approver roles ([ADR 0005](0005-configurable-approver-roles.md)) and value cliffs ([ADR 0006](0006-value-cliff-approval-thresholds.md)); RBAC and approval-routing draw from one coherent role model, not two parallel ones.

### 2. User-extensible master data — permission-gated custom fields
- Every master (customer, product, vendor, BOM, warehouse, etc.) supports **user-defined custom fields/columns** added at runtime by a user holding the `manage-custom-fields` permission for that master.
- A custom field carries: key, label, data type, required/optional, default, validation, and **its own RBAC entry** (which roles may view/edit it) and **visibility placement** (which screens/forms/lists show it).
- Custom fields are **first-class for search, list columns, validation, and export** — not opaque notes.
- Adding a custom field is **data, never a migration the user has to wait for** — the storage model must accommodate per-tenant extension columns (e.g. a typed extension/attribute store, or JSON-backed typed attributes) so a permitted user adds a column themselves.

### 3. Architectural / workflow flows — configurable where the domain allows
- Approval gates, stage sequences (GRN, dispatch, MO), actor roles per stage, and routing are **configuration**, consistent with the configurable-approvers principle already established. Stages, the role that acts at each stage, and threshold-driven skips are editable in Settings.
- Behavioural toggles that other ADRs default are exposed as switches: e.g. valuation method (Moving Average ↔ Standard Cost, [ADR 0007](0007-inventory-valuation-moving-average-default.md)), diversion approval thresholds ([ADR 0017](0017-stock-diversion-distinct-document.md)), partial-dispatch gating ([ADR 0019](0019-invoice-fires-at-dispatch-hard-gate.md)), e-Way Bill rule thresholds, RFQ auto-close duration, shortfall-trigger %, etc.

### 4. Reporting / presentation — configurable views
- Where the user wants alternate presentations (e.g. "one product procured via multiple processes shown distinctly" vs aggregated), the **view layer offers a configurable grouping/breakdown** over the same underlying per-source data — the transactional model stays canonical (per [ADR 0001](0001-strict-po-per-source-demand.md) the data is already per-source, so distinct display is a view toggle, not a model change).
- List columns, groupings, and dashboards are user-configurable, including any custom fields from §2.

### 5. Settings as the single configuration surface
- All of the above live behind a coherent **Settings/configuration layer** with its own change audit (who changed what config, when, old → new value). Configuration changes are themselves a permissioned, audited action.

### Hard limits (where configurability deliberately stops)
Configurability is not infinite — some invariants are load-bearing and must **not** be made user-toggleable, because the data model's integrity depends on them:
- The **"every unit lives somewhere, never null"** stock invariant ([ADR 0002](0002-stock-state-is-storage-location.md), [ADR 0009](0009-virtual-parking-spots-and-stock-invariant.md)).
- **Append-only, non-deletable audit/financial records** (invoices locked once fired [ADR 0019](0019-invoice-fires-at-dispatch-hard-gate.md); adjustments corrected only by new adjustments [ADR 0020](0020-inventory-stock-adjustment-sole-manual-qty-path.md)).
- **Statutory correctness** that is not the org's to redefine (e.g. GST place-of-supply logic [ADR 0010](0010-customer-po-to-so-one-to-one.md) — the *thresholds* may be configurable, the *legal computation* is not a free toggle).

Anything that is genuinely org-process (roles, fields, thresholds, durations, actor assignments, view groupings, valuation method) is configurable; anything that is a data-integrity or statutory invariant is fixed and documented as such.

## Alternatives Considered

### Alternative A — Hardcode behaviour, configure only obvious settings (rejected)
- **Pro:** fastest to write; fewer abstractions.
- **Con:** the system becomes single-tenant-bespoke; every reorg, regulation change, or new adopter is a code change and redeploy; directly contradicts the user's explicit, repeated requirement and the industry-standard-ERP goal.

### Alternative B — Fixed master schemas, no user-defined fields (rejected)
- **Con:** every org models customers/products slightly differently; without runtime-extensible fields the user is blocked behind an engineering ticket and migration for trivial additions — the single most common ERP customisation request. Permission-gated custom fields are table stakes.

### Alternative C — Fully generic "everything is configurable metadata," nothing fixed (rejected)
- **Con:** total genericity destroys data integrity and performance, makes statutory correctness un-guaranteeable, and yields an unusable meta-system. The **Hard limits** above are deliberate: invariants stay fixed so the configurable surface above them is safe.

## Consequences

### Positive
- **Industry-standard ERP posture** — the system adapts to the org via configuration, not code; viable for future tenants and for Autoplant's own evolution.
- **Org changes are self-service** — admins reassign roles, add master fields, switch valuation, retune thresholds, and choose report breakdowns without engineering.
- **One coherent role/permission model** underlies RBAC, approvals, value cliffs, and field visibility.
- **Custom fields are first-class** (searchable, listable, validated, exportable, permissioned), not bolted-on notes.

### Negative
- **Significant upfront architecture cost** — a permission matrix, an extensible-attribute store, a configurable-workflow engine, a configuration audit, and configuration-aware UI are all foundational build-out, not afterthoughts.
- **Performance and validation complexity** — dynamic fields and configurable flows need careful indexing, typed validation, and caching to stay fast and safe.
- **Testing surface grows** — behaviour is now a function of configuration; test matrices must cover representative configurations, and seed/default configs must be validated so no resource resolves to "undefined permission."
- **Mis-configuration risk** — a wrong permission or threshold can block work or over-expose data; mitigated by sensible seed defaults, the configuration audit trail, and guardrails on the Hard-limit invariants.

### Neutral
- This ADR **reframes** the others: their named behaviours are **seed defaults behind configuration seams**. It does not supersede them — it constrains *how* they are implemented.
- New behavioural ADRs should, by default, state their **seed/default** and explicitly note which parts are configurable vs which are Hard-limit invariants.

## References

- `CONTEXT.md` → operating rule 5 ("Configurability is a baseline assumption"); "Approver roles — all configurable defaults, never hardcoded"; "Approval Thresholds (value cliffs)"
- Governs the implementation of: [0001](0001-strict-po-per-source-demand.md), [0003](0003-manufacturing-always-bts-driven.md), [0005](0005-configurable-approver-roles.md), [0006](0006-value-cliff-approval-thresholds.md), [0007](0007-inventory-valuation-moving-average-default.md), [0017](0017-stock-diversion-distinct-document.md), [0019](0019-invoice-fires-at-dispatch-hard-gate.md) and all current/future ADRs.
- Bounded by the Hard-limit invariants in: [0002](0002-stock-state-is-storage-location.md), [0009](0009-virtual-parking-spots-and-stock-invariant.md), [0010](0010-customer-po-to-so-one-to-one.md), [0019](0019-invoice-fires-at-dispatch-hard-gate.md), [0020](0020-inventory-stock-adjustment-sole-manual-qty-path.md)
