# Schema Suggestions — Layer 1: Cross-cutting spine

**Consumed by issues:** [0002](../issues/0002-stock-ledger-tracer-bullet.md), [0003](../issues/0003-settings-config-registry-and-audit.md), [0004](../issues/0004-rbac-authorization-matrix.md), [0005](../issues/0005-approval-engine.md), [0006](../issues/0006-custom-field-extensibility.md)
**ADRs:** [0002](../adr/0002-stock-state-is-storage-location.md), [0005](../adr/0005-configurable-approver-roles.md), [0006](../adr/0006-value-cliff-approval-thresholds.md), [0007](../adr/0007-inventory-valuation-moving-average-default.md), [0021](../adr/0021-configurability-as-a-first-class-architectural-principle.md)

This layer is where the two most structural deltas live: **state-is-location** (kills the `StockType` axis) and **configurable RBAC + approvals** (turns fixed enums into data). Build and lock it first — everything above it depends on these shapes.

---

## NumberRange — `KEEP`

Old shape is fine (`object`, `fiscalYear`, `prefix`, `currentNumber`, `padWidth`, `resetPolicy`).

- **Invariant (DB-enforced):** unique allocated number per `(object, fiscalYear)`; allocation is atomic.
- **TDD anchors:** extract `formatNumber(prefix, n, padWidth)` as a pure function — first red test. Concurrency (no duplicates under parallel allocate) is an integration test against the real DB transaction, not the pure fn.

---

## StorageLocation — `CHANGE` (this is the big one)

Old shape carries both `type: StorageLocationType` **and** `defaultStockType: StockType`, and the ledger tracks `fromStockType`/`toStockType`. That is a **two-axis** model. [ADR 0002](../adr/0002-stock-state-is-storage-location.md) says **state IS location** — a single flat dimension.

- **DROP** the `StockType` enum and `defaultStockType`, and **DROP** `fromStockType`/`toStockType` from `StockLedgerEntry`. A unit's state is *which StorageLocation it is in*. Full stop.
- **KEEP** `StorageLocationType` as the location's nature, and **ADD** the missing virtual warehouses as first-class locations:
  - Physical: `MAIN`, `QUARANTINE`, `PACKING_STAGING`, `REPAIR_ZONE`, `SCRAP`.
  - Virtual: `DAMAGED`, `SHORT` (internal misplaced), `VENDOR_SHORT`, plus the per-party `VIRTUAL_VENDOR` / `VIRTUAL_CUSTOMER` parking spots ([ADR 0009](../adr/0009-virtual-parking-spots-and-stock-invariant.md)).
- **The one allowed second axis is *claim*, not state.** "Allocated"/"Blocked" are **tags**, never locations (see `StockReservation` and `ProductWarehouseStock.qtyReserved`). The recorded location must always equal the physical bin until a real pick to `PACKING_STAGING`.
- **Invariant (DB-enforced):** every stockable row references exactly one `StorageLocation`, NOT NULL.
- **Invariant (service-enforced, [ADR 0002](../adr/0002-stock-state-is-storage-location.md)):** allocation does not change location; only a physical pick does.
- **TDD anchors:** there is no "is this stock type allowed here" function anymore — that whole class of bug disappears. Test instead that `postMovement` (below) never leaves a unit location-less.

---

## MovementType — `KEEP` + reseed

Config rows (P4). Keep `code`, `direction`, `reversalOf`, `from`/`to`. **Reinterpret `from`/`to` as `StorageLocationType` (or location role), not `StockType`.** Seed the existing 101/102/122/261/262/311/411/541/542/601/602/632/701/702/901/101_PROD/101_REJ, and **ADD** rows for the new virtual flows: Damaged→Repair, Repair→Main, Short→Main, write-off→Scrap, and the subcontract leftover return (code TBD — see [05-manufacturing.md](05-manufacturing.md)).

- **Invariant (service-enforced):** a reversible movement code has a `reversalOf` partner; posting a reversal restores the prior position.
- **TDD anchors:** movement legality is data — test that the seed loads and that `postMovement` rejects an unknown code. New movement = new seed row, **no migration** (the maxim).

---

## StockLedgerEntry + ProductWarehouseStock — `CHANGE`

- **DROP** `fromStockType`/`toStockType` (per above) and `stockQueueJson` (FIFO artifact — FIFO is dropped, see Valuation).
- **KEEP** the bilateral-pair design: every movement writes two balanced rows (−qty at `from`, +qty at `to`) and updates `ProductWarehouseStock` per `(product, storageLoc)`.
- **KEEP** `ProductWarehouseStock` materialised cache: `qtyOnHand`, `qtyReserved` (the **claim** axis), `qtyAvailable = onHand − reserved`, `qtyInTransit`, `valuationRate`, `version` (optimistic lock).
- **Invariant (DB-enforced):** `@@unique([productId, storageLocId])`; signed `qtyChange`; `version` for optimistic concurrency.
- **Invariant (service-enforced, [ADR 0002](../adr/0002-stock-state-is-storage-location.md)):** the two ledger rows of a movement sum to zero; `qtyOnHand` can never go negative without an explicit adjustment doc.
- **TDD anchors:** **`postMovement` is the single most important deep module.** Extract the *position math* (`applyDelta(stock, qtyChange) → newStock`) as a pure function and red-test it first (balanced pair, never-null location, available = onHand − reserved). Then test the service against an **in-memory ProductWarehouseStock fake**; serialize-the-re-average concurrency is a DB integration test.

---

## ValuationService backing — `CHANGE` (`ProductValuation`)

Old: `valuationMethod ValuationMethod @default(FIFO)` **per product+plant**, enum `{FIFO, MOVING_AVERAGE, STANDARD}`.

- **CHANGE default to `MOVING_AVERAGE`** and **DROP `FIFO`** from the enum ([ADR 0007](../adr/0007-inventory-valuation-moving-average-default.md)).
- **Move *method selection* to a single system-wide `Setting`** (`inventory.valuation.method`), not a per-product-plant choice ("a deliberate Settings change, not a per-product choice"). Keep `ProductValuation` for the **computed numbers** per product+plant (`movingAvgPrice`, `totalStockQty`, `totalStockValue`, `version`) and a `standardPrice` used only in Standard-Cost mode; the row should *read* the method from Settings, not own it.
- **ADD** a variance ledger (or `JournalLine` reason) for Standard-Cost purchase-vs-standard variance.
- **Invariant (service-enforced, [ADR 0007](../adr/0007-inventory-valuation-moving-average-default.md)):** moving average re-computes on every receipt; method switch does **not** retroactively re-value booked entries.
- **TDD anchors:** valuation is pure arithmetic — extract `reaverage(oldQty, oldRate, inQty, inRate) → newRate` and `valueConsumption(rate, qty)`; red-test both, including the divide-by-zero / zero-stock edges, with zero DB. This is the cleanest pure-function test in the whole system.

---

## StockReservation — `CHANGE`

Old shape is a row on a `(product, storageLoc)` with `qtyReserved`/`qtyDelivered`, optional `soItemRef`, `accountAssignments[]`. Keep the row, but change *when/how* it is created.

- **Reservation is a claim-tag** ([ADR 0002](../adr/0002-stock-state-is-storage-location.md)): it increments `ProductWarehouseStock.qtyReserved` and does **not** post a movement or change location.
- **Created at the manual allocation gate, not at SO confirm** ([ADR 0004](../adr/0004-manual-stock-allocation-gate.md)) — see [03-demand.md](03-demand.md).
- **Invariant (service-enforced):** sum of active reservations for a `(product, loc)` ≤ `qtyOnHand`; releasing a reservation decrements `qtyReserved` only (no movement).
- **TDD anchors:** extract `availableToPromise(onHand, reserved) → qty`; test that reserving/releasing never posts a ledger entry (fake the movement port and assert it was *not* called).

---

## Settings + config registries + audit (issue 0003) — `KEEP` + `ADD`

- **KEEP** `Setting` (key/value), `MovementType`, `MaterialType`, `ItemCategory`, `DocStatusMaster`/`DocStatusTransition`, `TaxCode`, `PaymentTermsTemplate` as seedable config rows.
- **CHANGE** `DocStatusMaster` seed: add the new SO lifecycle (`DRAFT/CONFIRMED/IN_PROGRESS/READY_FOR_DISPATCH/DISPATCHED/CLOSED`) and the per-line `ON_HOLD` state + transitions ([03-demand.md](03-demand.md)).
- **KEEP** `StatusHistory` (per-stage entry/exit timestamps — preserved for future SLA tracking) and `ChangeDocument` (field-level old→new). **ADD** a `SettingChange` audit (or reuse `ChangeDocument` keyed to `Setting`) so config edits are themselves audited ([ADR 0021](../adr/0021-configurability-as-a-first-class-architectural-principle.md)).
- **Invariant (DB-enforced):** `StatusHistory`/`ChangeDocument` are append-only (no update/delete path exposed).
- **TDD anchors:** extract `nextStatuses(docType, current)` from `DocStatusTransition` as a pure lookup; red-test that an illegal transition is rejected. Audit completeness: assert a status change writes exactly one history row with actor+timestamp+reason.

---

## RBAC authorization matrix (issue 0004) — `CHANGE` (roles become data)

Old auth is `RolePolicy(policyKey, roleLevel, department, scope)` keyed on the **fixed `RoleLevel`/`Department` enums** — coarse, no capability axis, no field-level grain. [ADR 0021](../adr/0021-configurability-as-a-first-class-architectural-principle.md) §1 requires admin-defined roles and a `role × resource × capability` matrix with **field-level** granularity.

- **ADD `Role`** as a data table (admin-creatable), with `UserRole` (a user may hold many). Keep `RoleLevel`/`Department` only as optional *grouping/seed* attributes — never branch business logic on them.
- **ADD `PermissionGrant`**: `(roleId, resource, capability, fieldKey?)` where `capability ∈ {VIEW, CREATE, MODIFY, APPROVE, DELETE}` and `fieldKey` null = whole-resource, non-null = field-level.
- **Invariant (service-enforced):** `can(userRoles, resource, capability, fieldKey?)` denies by default; a field with no grant is not viewable/editable by that role.
- **TDD anchors:** the whole module is a **pure function over the grant set** — `can()` needs no DB. Red-test: module-level allow/deny, field-level view-without-edit, deny-by-default. Fake the grant repository; never touch a DB in these tests.

---

## Approval engine (issue 0005) — `CHANGE` + `ADD`

Old `ApprovalRule` (value bounds + `chainConfig` JSON of role/dept) + `ApprovalRequest`/`ApprovalStep` is close, but it hardcodes the role taxonomy and has no central action→role map. Split *who* from *when* per [ADR 0005](../adr/0005-configurable-approver-roles.md)/[0006](../adr/0006-value-cliff-approval-thresholds.md).

- **ADD `ApprovalRoleMapping`** (`actionCode → roleId`) — the **who**; seeded defaults, Settings-overridable. Code calls `resolveApprover(actionCode)`, never a literal role.
- **CHANGE `RolePolicy` → value-cliff table** keyed `(actionCode, roleId, valueLimit)` with `valueLimit = null` meaning unlimited — the **when**.
- **KEEP `ApprovalRequest`/`ApprovalStep`** for the pending-request instances and multi-approver chains.
- **Invariant (service-enforced, [ADR 0006](../adr/0006-value-cliff-approval-thresholds.md)):** above-cliff → auto-submit a pending request to the next tier (never hard-block); a single **top-tier** approval suffices (no cascade); override gates (credit-limit, locked-budget) are distinct `actionCode`s independent of cliffs.
- **TDD anchors:** extract `requireApproval(cliffs, actionCode, value, actorRole) → {autoPass | pendingTo: role}` as a pure function — first red tests: auto-pass below cliff, auto-submit above, top-tier-suffices across multiple cliffs, `null` = unlimited. The pending-request persistence is a thin separate test behind a fake.

---

## Custom fields (issue 0006) — `ADD`

Not in the old schema. Per [ADR 0021](../adr/0021-configurability-as-a-first-class-architectural-principle.md) §2 and the storage decision in the [README](README.md#the-one-cross-cutting-decision-to-make-first-issue-0001):

- **ADD `CustomFieldDefinition`**: `(masterType, key, label, dataType, required, default, validationJson, visibilityJson, permissionsJson)`; defining requires `manage-custom-fields`.
- **ADD `CustomFieldValue`** (typed EAV recommended): `(masterType, recordId, fieldKey, valueText?, valueNumber?, valueDate?, valueBool?)`.
- **Invariant (DB-enforced):** `@@unique([masterType, recordId, fieldKey])`; value typed-column matches the definition's `dataType`.
- **Invariant (service-enforced):** per-field RBAC via `PermissionGrant.fieldKey`; adding a field is **data, never a migration**.
- **TDD anchors:** extract `validateValue(definition, rawValue) → ok | error` as a pure function — red-test type/required/validation. Then test: defining a field is permission-gated, a defined field appears in a list/search projection, and a role lacking the field grant can't read it (fake the grant + value repos).

---

### What this layer deletes from the old schema

`StockType` enum · `StorageLocation.defaultStockType` · `StockLedgerEntry.fromStockType`/`toStockType`/`stockQueueJson` · `ValuationMethod.FIFO` · per-product valuation-method ownership. Each deletion removes a now-wrong decision; note it in the issue 0001 decisions doc so reviewers know it was deliberate.
