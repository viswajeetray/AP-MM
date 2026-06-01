# ADR 0006: Value-Cliff Approval Thresholds (Auto-Submit, Top-Tier-Suffices)

- **Status:** Accepted
- **Date:** 2026-05-29
- **Deciders:** Single owner / business stakeholder (Autoplant)

---

## Context

Beyond *who* approves an action (see [ADR 0005](0005-configurable-approver-roles.md)), the system must decide *when* an action needs escalation based on its monetary value. Privileged actions — SO confirm, PO raise, payment release, stock adjustment, BOM default flip, SURESH_PO ISO raise — each carry value-based escalation tiers. The design must also decide what happens when a user attempts an action above their authority, and whether crossing several tiers requires a cascade of approvals.

## Decision

**Every privileged action carries per-action value cliffs defined by tiered `RolePolicy` rows, keyed by (action, role level, value limit), with a `null` value-limit meaning unlimited.**

- **Per-action cliffs.** Different actions have different ceilings — income actions and expense actions do not share tier values.
- **Auto-submit for approval.** When a user attempts an action above their cliff, the system **creates a pending approval request and routes it to the next tier** — it does **not** block with "ask your manager". The work stays in the system.
- **Top-tier-suffices chains.** A high-value action crossing multiple cliffs needs only the **top** tier's approval, not a cascade of every intermediate tier (the CEO approving a ₹60L SO is sufficient; intermediate managers need not also sign).
- **Override paths are separate gates.** Credit-limit override, locked-bucket override, etc., are distinct named gates routed to a specific approver, independent of value cliffs.
- **SURESH_PO ISOs follow value cliffs too** — small-value ISOs raise freely by sales execs; large-value ISOs route up before downstream procurement triggers.

## Alternatives Considered

### Alternative A — Hard block above authority ("ask your manager") (rejected)

- **Con:** the request leaves the system; work is lost or re-keyed; no audit trail of the attempt. Auto-submit keeps the workflow continuous and traceable.

### Alternative B — Cascade approval through every tier crossed (rejected)

- **Con:** a high-value action would queue at each intermediate manager redundantly; slow and noisy. Top-tier-suffices captures the real authority semantics ("the highest sign-off covers everything below it").

### Alternative C — Single global threshold for all actions (rejected)

- **Con:** income and expense actions have fundamentally different risk profiles; one ceiling cannot serve both. Per-action cliffs are required.

## Consequences

### Positive

- **No lost work** — over-cliff attempts become tracked pending requests.
- **Escalation is proportional and non-redundant** — one top sign-off, not a cascade.
- **Tunable per action** without code changes (cliffs are data).

### Negative

- **RolePolicy tier data must be seeded and maintained** for every privileged action; a missing tier row defaults dangerously (must validate).

### Neutral

- Composes with [ADR 0005](0005-configurable-approver-roles.md): the *who* comes from `ApprovalRoleMapping`, the *when/at-what-value* comes from `RolePolicy`.

## References

- `CONTEXT.md` → "Approval Thresholds (value cliffs)"
- Related: [ADR 0005](0005-configurable-approver-roles.md)
