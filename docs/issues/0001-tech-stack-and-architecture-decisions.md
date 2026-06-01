# 0001 — Tech-stack & architecture decisions

- **Type:** HITL (architectural decision / design review)
- **Source:** `docs/prd/material-management-system-prd.md`
- **ADRs:** [0021](../adr/0021-configurability-as-a-first-class-architectural-principle.md) (config-as-data + custom-field store are foundational), all others depend on this.
- **User stories:** 13; enables 1–12.

## What to build

Lock the foundational technical choices the rest of the build depends on, and stand up the empty skeleton that proves them. Decide: database + ORM (Prisma is implied by `new-schema2.md` — confirm or override), test runner (Vitest vs Jest) and E2E approach, the module/service layout under the modified Next.js 16.2.6 (read `node_modules/next/dist/docs/` first — "NOT the Next.js you know"), how **config-as-data** is represented (MovementType, MaterialType, ItemCategory, DocStatus, NumberRange, ApprovalRoleMapping, RolePolicy as seedable rows), and the **custom-field storage strategy** (typed extension/attribute store so adding a master column is data, not a migration). Produce a short decisions doc (or ADRs) and a running skeleton: app boots, DB connects, migrations run, one trivial test passes in CI.

## Acceptance criteria

- [ ] DB + ORM chosen and documented; a migration runs and a connection is verified by a smoke test.
- [ ] Test runner chosen; `npm test` runs and a placeholder test passes.
- [ ] Module/service directory convention documented and reflected in the skeleton.
- [ ] Config-as-data representation decided and documented (how seed rows are defined and loaded).
- [ ] Custom-field storage strategy decided and documented (how a runtime-added field is stored, validated, queried).
- [ ] Decisions recorded as a doc and/or new ADR(s); no business logic implemented in this slice.

## Blocked by

- None — can start immediately.
