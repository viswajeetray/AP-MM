# 0003 — Settings, config-as-data registry & universal audit

- **Type:** AFK
- **Source:** `docs/prd/material-management-system-prd.md` (modules: Settings, Audit; seed config)
- **ADRs:** [0021](../adr/0021-configurability-as-a-first-class-architectural-principle.md)
- **User stories:** 10, 11, 13.

## What to build

The configuration and audit substrate everything else reads from. A `SettingsService` (`get/set(key)`) whose writes are permissioned and audited (who/when/old→new). Seed and expose the config-as-data registries (MovementType, MaterialType, ItemCategory, DocStatusMaster/Transition, NumberRange, TaxCode, PaymentTermsTemplate). An `AuditService` providing `recordStatusChange(entity, from, to, action, actor, reason)` (StatusHistory, preserving per-stage timestamps for future SLA tracking) and `recordFieldChange(entity, field, old, new, actor, txId)` (ChangeDocument), both append-only. Demo: change a setting and a config row, then read both audit trails.

## Acceptance criteria

- [ ] Config registries are seedable rows and readable by code (no hardcoded enums for these).
- [ ] A settings change records an audited old→new entry attributed to the actor.
- [ ] Status changes and field changes are recorded append-only and queryable per entity.
- [ ] Audit records cannot be edited or deleted through the public interface.
- [ ] External-behaviour tests cover audited setting change, config read, and append-only enforcement.

## Blocked by

- 0001 — Tech-stack & architecture decisions
