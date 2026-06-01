# 0006 — Custom-field extensibility (permission-gated master columns)

- **Type:** AFK
- **Source:** `docs/prd/material-management-system-prd.md` (module: CustomField)
- **ADRs:** [0021](../adr/0021-configurability-as-a-first-class-architectural-principle.md) §2
- **User stories:** 4, 5.

## What to build

Runtime, permission-gated user-defined fields on masters. `CustomFieldService.defineField(masterType, {key, label, type, required, default, validation, visibility, permissions})`, gated by a `manage-custom-fields` permission, storing values in the typed extension/attribute store decided in 0001 so adding a column is **data, not a migration**. Custom fields are first-class: searchable, available as list columns, validated per type, exportable, each with its own RBAC entry and screen placement. Demo: a permitted user adds a field to a master; it validates, appears in queries/exports, and is hidden from a role lacking view permission.

## Acceptance criteria

- [ ] Defining a field requires the `manage-custom-fields` permission for that master.
- [ ] Values validate per declared type and required-ness.
- [ ] Custom fields appear in search, list columns, and export.
- [ ] Per-field RBAC is enforced (view/edit by role).
- [ ] Adding a field requires no schema migration.
- [ ] External-behaviour tests cover define→validate→query→export and per-field permission enforcement.

## Blocked by

- 0004 — RBAC authorization matrix
