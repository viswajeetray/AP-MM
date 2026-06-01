# ADR 0005: Configurable Approver Roles via a Central Mapping (No Hardcoded Roles)

- **Status:** Accepted
- **Date:** 2026-05-29
- **Deciders:** Single owner / business stakeholder (Autoplant)

---

## Context

AP-IMS has many approval gates: material-issue, BTS-MO creation, BTS quarterly targets, SURESH_PO promotion, off-lowest-price quote selection, customer credit-limit override, locked-CAP override, stock adjustments, stock diversion, discrepancy returns, and more. Each gate names a default approver role (Production Head, Finance Manager, Sales Manager, CFO, CEO, Inventory Head, Procurement Head, etc.).

If those role names are hardcoded at each call site, any future org restructuring — or any other org adopting the system — requires code changes. The user has stated as a baseline principle that **every named approver role must be a Settings-configurable default, never hardcoded.**

## Decision

**Every approval gate ships with a sensible default role, but the actual approver is resolved at runtime from a central, admin-overridable mapping.**

- There is one central `ApprovalRoleMapping` table (or equivalent) mapping `actionCode → roleId`.
- Code calls **"get approver for action X"** — it never hardcodes a role name at the call site.
- The named roles throughout `CONTEXT.md` (Production Head, Finance Manager, Sales Manager, CFO, CEO, Inventory Head, Procurement Head, etc.) are **seed defaults**, fully overridable through Settings without a deploy.
- Multi-approver chains are supported (e.g. stock diversion's default chain Sales Head + Finance Manager + Inventory Head).

This is the same configurability principle the user applies to thresholds and durations (see [ADR 0006](0006-value-cliff-approval-thresholds.md) and [ADR 0015](0015-annual-budget-cycle.md)).

## Alternatives Considered

### Alternative A — Hardcode role checks at each gate (rejected)

- **Pro:** simplest to write; no indirection.
- **Con:** every reorg or new-tenant adoption is a code change; the gates drift out of sync; violates the user's explicit baseline principle.

### Alternative B — Per-gate config rows but no central registry (rejected)

- **Con:** approval logic scatters; no single place to audit "who approves what"; easy to miss a gate when adding a new action.

## Consequences

### Positive

- **Reorgs and new-tenant adoption are configuration, not code.**
- **One auditable registry** answers "who approves action X" across the whole system.
- **New approval gates** added in future inherit the same mechanism by registering an `actionCode`.

### Negative

- **Indirection at every gate** — a misconfigured or missing mapping row can block work; seed data and validation must guarantee every `actionCode` resolves.

### Neutral

- Override paths (credit-limit override, locked-bucket override) are distinct named gates routed independently of value cliffs, but they too resolve their approver through this mapping.

## References

- `CONTEXT.md` → "Approver roles — all configurable defaults, never hardcoded"
- `CONTEXT.md` → operating rule 5 ("Configurability is a baseline assumption")
- Related: [ADR 0006](0006-value-cliff-approval-thresholds.md)
