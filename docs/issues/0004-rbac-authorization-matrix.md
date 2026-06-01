# 0004 — RBAC authorization matrix (role × resource × capability, field-level)

- **Type:** AFK
- **Source:** `docs/prd/material-management-system-prd.md` (module: Authorization)
- **ADRs:** [0021](../adr/0021-configurability-as-a-first-class-architectural-principle.md) §1
- **User stories:** 1, 2, 3.

## What to build

A configurable permission matrix that all modules consult. A role model (users assigned one or more roles) and `AuthorizationService.can(userRoles, resource, capability, fieldKey?) → boolean` over a `role × resource × capability` matrix with capabilities at least {view, create, modify, approve, delete} and **field-level** granularity (a role may view a field but not modify it). The role registry is shared with the Approval engine (one role model, not two). Demo: define roles + permissions, assert allow/deny at module and field level.

## Acceptance criteria

- [ ] Admin can define roles and assign users to multiple roles.
- [ ] `can(...)` resolves allow/deny per role×resource×capability from configuration (not hardcoded).
- [ ] Field-level view-without-edit is enforced.
- [ ] The role registry is reusable by the Approval engine.
- [ ] External-behaviour tests cover module-level and field-level allow/deny.

## Blocked by

- 0001 — Tech-stack & architecture decisions
