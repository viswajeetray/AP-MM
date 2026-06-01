# 0005 — Approval engine (configurable roles + value-cliff thresholds)

- **Type:** AFK
- **Source:** `docs/prd/material-management-system-prd.md` (module: Approval)
- **ADRs:** [0005](../adr/0005-configurable-approver-roles.md), [0006](../adr/0006-value-cliff-approval-thresholds.md)
- **User stories:** 6, 7, 8, 9.

## What to build

The single approval mechanism every gated flow calls. `ApprovalService.resolveApprover(actionCode) → role` from a central `ApprovalRoleMapping` (seeded defaults, Settings-overridable). `requireApproval(actionCode, value, actorRole)` evaluates tiered `RolePolicy` value-cliffs (`null` = unlimited): below cliff → auto-pass; above cliff → **auto-submit a pending approval request routed to the next tier** (never hard-block), with **top-tier-suffices** (no cascade of intermediate tiers). Override gates (credit-limit, locked-budget) are distinct named actions independent of cliffs. Multi-approver chains supported. Demo: configure cliffs and run actions that auto-pass, auto-submit, and resolve at top tier.

## Acceptance criteria

- [ ] Approver resolves from `ApprovalRoleMapping` (configurable, never hardcoded at call sites).
- [ ] Above-cliff attempts create a pending request routed to the next tier (no hard block).
- [ ] A single top-tier approval suffices for an action crossing multiple cliffs (no cascade).
- [ ] Override gates are modelled as distinct named actions, independent of value cliffs.
- [ ] Multi-approver chains supported and resolved correctly.
- [ ] External-behaviour tests cover auto-pass, auto-submit, top-tier-suffices, and override gates.

## Blocked by

- 0004 — RBAC authorization matrix
