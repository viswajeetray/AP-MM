# ADR 0014: Generic Manufacturing Order With Two Execution Paths (In-House / Subcontract)

- **Status:** Accepted
- **Date:** 2026-05-29
- **Deciders:** Single owner / business stakeholder (Autoplant)

---

## Context

Autoplant produces finished goods two ways: in-house assembly at its Airoli bay, and subcontracted fabrication at a vendor (e.g. MetalFab Pune for housings). The pre-execution flow — BOM explosion, component-shortfall PRs, procurement, components landing in stock — is identical for both. Only the execution step (who does the work, where, and at what charge) differs. The system must decide whether these are one record type or two.

## Decision

**A Manufacturing Order is a single generic "job" record carrying a `productionType` flag with two values; the routing differs only after components are on hand.**

- **IN_HOUSE** — assembly at Airoli by Autoplant technicians, no external charge. Components physically move from SL-MAIN to the assembly bench; finished goods return to SL-MAIN as FERT.
- **SUBCONTRACT** — components ship to a vendor via **Movement 541**; the vendor assembles off-site and charges a jobwork rate per unit; output returns via **Movement 542** to SL-MAIN. Yield loss/leftover handling lives at the vendor's virtual parking spot.
- **Sub-BOM recursion is identical** — an intermediate semi-finished part gets its own MO with its own `productionType`.
- **An MO whose components are already fully on hand requires no procurement step** — it goes straight from approved to material-issue → execute.

**Material-issue trigger (one discrete human step per MO):**
- IN_HOUSE: the **shop-floor lead** clicks "issue materials" when assembly is about to begin (stock decrements from SL-MAIN into WIP).
- SUBCONTRACT: the **dispatch/warehouse coordinator** triggers Movement 541 at the moment the truck is loaded for the subcontractor.

**Approval gate after trigger:** the material-issue event is not silently committed — it passes an approval step whose role is **configurable in Settings** (default leaning Inventory Head), per [ADR 0005](0005-configurable-approver-roles.md).

**Imperfect yield at completion:** the shop-floor lead declares the MO complete with the actual good-yield count; good units enter SL-MAIN as FERT (with serials + BOM snapshot), failed units and their consumed components are written off as production loss via Inventory Stock Adjustment (`reason='production-loss'`); the MO closes — there is **no "stays open for rework" sub-state**. **Mid-flight and partial cancellation** are supported with per-unit-state handling (completed → released; disassemblable partials → reverse-issue; non-disassemblable → write off).

## Alternatives Considered

### Alternative A — Separate record types for in-house vs subcontract jobs (rejected)

- **Con:** duplicates the identical pre-execution flow (BOM explosion, PRs, procurement) across two models; sub-BOM recursion mixing both types becomes awkward; doubles the testing surface for no benefit — the divergence is only at execution routing.

### Alternative B — Keep MO stays-open-for-rework on imperfect yield (rejected)

- **Con:** an indefinitely-open MO complicates WIP valuation and reporting; Autoplant's real practice is to close at yield-declaration and raise a fresh MO for any shortfall. Finality keeps the ledger clean.

## Consequences

### Positive

- **One MO model** serves both execution paths; sub-BOM recursion is uniform.
- **Subcontract financials reuse the vendor-PO payment pattern** (SCO payment-term schedule, advance gates Movement 541).
- **Closure is final** at yield-declaration — clean WIP accounting.

### Negative

- **`productionType`-conditional logic** at the execution/material-issue/movement layer must be carefully tested for both branches.

### Neutral

- Subcontract leftover-return reconciliation (`sent − consumed − scrap = leftover returned`) and its movement-type codes are still to be finalised (CONTEXT.md Deferred questions).

## References

- `CONTEXT.md` → "Manufacturing Order — a generic concept, two execution paths"
- `CONTEXT.md` → "Subcontracting (yield loss is allowed, but usable leftover comes back)"
- Related: [ADR 0003](0003-manufacturing-always-bts-driven.md), [ADR 0005](0005-configurable-approver-roles.md), [ADR 0013](0013-bom-versioning.md)
