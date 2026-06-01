# Schema Suggestions — AP-IMS

These are **suggestions**, not a finished schema. They evolve the old Prisma draft (`IMS-MM obsidian/wiki/Requirement/new-schema2.md`) to match the current business rules (`CONTEXT.md` + ADRs 0001–0021) and are organised so a TDD agent can pick up **one issue at a time** (`docs/issues/`) and read **one schema file**.

> **Do not paste these as a final `schema.prisma`.** The actual DB/ORM and the custom-field storage strategy are decided in [issue 0001](../issues/0001-tech-stack-and-architecture-decisions.md) (HITL). Prisma fragments here encode a *decision shape* (a constraint, a state field, a unique index), not a migration. Field types/lengths are illustrative.

## How to use this during TDD (Matt-Pocock style)

The intended chain is **PRD → issues → TDD**. For each issue:

1. Open the matching schema file below; read the entities tagged for that issue.
2. **Write the red test against external behaviour first** — the "TDD anchors" in each entity tell you which pure decision-function to extract and test *without a database* (state machines, valuation math, value-cliff resolution, GST split, MOQ rounding, leftover reconciliation). These are the highest-value tests and need no ORM.
3. Put persistence behind a **repository interface** (a port). Test services against an **in-memory fake** of that port; reserve DB-touching tests for a thin integration layer. This keeps the deep modules ([PRD](../prd/material-management-system-prd.md)) testable in isolation.
4. Let the **schema/validation be the single source of truth for types** — derive TypeScript types from the schema (and from a runtime validator like Zod at the edges), don't hand-write parallel types or reach for `as`.
5. Only the **invariants tagged "DB-enforced"** belong in the schema (unique constraints, FKs, NOT NULL, check constraints). Everything tagged "service-enforced" is a behaviour to test, not a column.

### Conventions used in every file

- **Verdict tags:** `KEEP` (use the old shape as-is) · `CHANGE` (old shape exists but must be modified) · `ADD` (new entity/field) · `DROP` (remove — encodes a now-wrong decision).
- **Invariant** lines cite the ADR they come from and say whether they are **DB-enforced** or **service-enforced**.
- **TDD anchors** name the pure function to extract + the first red test + what to fake.
- Document-spine pattern is assumed throughout: every transactional doc = Header + Items + StatusHistory; numbers via `NumberRange`; field-level audit via `ChangeDocument`.

## SAP/ERPNext patterns from the old schema — keep vs drop

| Pattern | Verdict | Why |
|---|---|---|
| P1 Document principle (Header+Items+History) | **KEEP** | Sound; every doc follows it. |
| P2 Central `NumberRange` | **KEEP** | Issue 0002/0003. |
| P3 Status-as-code (`DocStatusMaster`/`Transition`) | **KEEP + reseed** | Reseed with the new SO lifecycle + `ON_HOLD`. |
| P4 `MovementType` abstraction (`postMovement`) | **KEEP** | The single stock chokepoint ([ADR 0002](../adr/0002-stock-state-is-storage-location.md)); add virtual-WH movement seed rows. |
| P5 `AccountAssignment` polymorphic demand-ref | **KEEP shape, DROP `costSharePct`** | Trace is good; *splitting/pooling* violates [ADR 0001](../adr/0001-strict-po-per-source-demand.md). |
| P6 `PricingCondition` rows | **KEEP** | Records the **agreed** price ([ADR 0008](../adr/0008-sell-prices-not-mastered.md)), not a master lookup. |
| P7 Org hierarchy | **KEEP** | Plant dimension stays, single-plant ([ADR 0018](../adr/0018-single-plant-org-boundary.md)). |
| P8 Product master split tables | **KEEP, edit `SalesData`/`Valuation`** | Drop sell price ([ADR 0008](../adr/0008-sell-prices-not-mastered.md)); method→Settings ([ADR 0007](../adr/0007-inventory-valuation-moving-average-default.md)). |
| P9 `MaterialType` config | **KEEP** | Derived behaviour by type. |
| P10 `ItemCategory` per line | **KEEP** | Drives dispatch/invoice/reserve/explode. |
| P11 `PartnerFunction` w/ frozen address | **KEEP** | Address snapshot ([ADR 0010](../adr/0010-customer-po-to-so-one-to-one.md)). |
| P12 `ChangeDocument` universal audit | **KEEP** | Append-only ([ADR 0020](../adr/0020-inventory-stock-adjustment-sole-manual-qty-path.md), [0021](../adr/0021-configurability-as-a-first-class-architectural-principle.md)). |
| P13 Obligation-as-bucket-fact | **KEEP, reseed annual** | Annual/company-level ([ADR 0015](../adr/0015-annual-budget-cycle.md)). |
| **Two-axis `StockType`** (UNRESTRICTED/BLOCKED/QI/…) | **DROP** | Conflicts with state-is-location ([ADR 0002](../adr/0002-stock-state-is-storage-location.md)). |
| Fixed `RoleLevel`/`Department` as the auth taxonomy | **CHANGE** | Roles become configurable data + a capability matrix ([ADR 0021](../adr/0021-configurability-as-a-first-class-architectural-principle.md)). |

**The design maxim still holds and gets *stronger*:** new behaviour = a new config/seed row (MovementType, ItemCategory, ApprovalRoleMapping, RolePolicy cliff, CustomFieldDefinition, Setting), not a migration. [ADR 0021](../adr/0021-configurability-as-a-first-class-architectural-principle.md) makes this a hard requirement.

## Files

| File | Domain | Issues |
|---|---|---|
| [01-spine.md](01-spine.md) | Stock ledger, valuation, config, RBAC, approvals, custom fields, audit | 0002–0006 |
| [02-masters.md](02-masters.md) | Org, product, customer/vendor + parking spot, BOM | 0007–0009 |
| [03-demand.md](03-demand.md) | SO, forecast, internal SO, BTS, allocation, AccountAssignment | 0010–0012 |
| [04-procurement-budget.md](04-procurement-budget.md) | PR/RFQ/PO, budget cycle, obligations | 0013–0014 |
| [05-manufacturing.md](05-manufacturing.md) | Manufacturing order, subcontracting | 0015–0016 |
| [06-inbound.md](06-inbound.md) | GRN, QC, batch/serial, debit note/RTV | 0017–0018 |
| [07-outbound-finance.md](07-outbound-finance.md) | Dispatch, invoice, credit note, payments | 0019–0022 |
| [08-exceptions-and-special-lines.md](08-exceptions-and-special-lines.md) | Adjustment, diversion, discrepancy, warranty, special lines | 0023–0027 |

## The one cross-cutting decision to make first (issue 0001)

**Custom-field storage** ([ADR 0021](../adr/0021-configurability-as-a-first-class-architectural-principle.md) §2). Two viable shapes:

- **Typed EAV attribute table** (recommended) — `CustomFieldValue(masterType, recordId, fieldKey, valueText?, valueNumber?, valueDate?, valueBool?)` driven by `CustomFieldDefinition`. Pros: first-class search/sort/export, per-field RBAC, per-field validation, easy to unit-test the validator as a pure function. Cons: more joins; a typed-read mapping layer.
- **JSONB column per master** — simplest to store; weak per-field query/RBAC/validation at the DB; pushes all enforcement into services. Harder to keep honest.

Recommendation: **typed EAV** — it keeps custom fields genuinely first-class (the ADR's requirement) and the definition→validation step is a pure function that TDD loves. Decide in 0001; everything in `02-masters.md` assumes a definition + value store exists.
