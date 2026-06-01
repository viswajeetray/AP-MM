# ADR 0013: BOM Versioning (Coexisting Recipes, Controlled Default Flip, As-Built Snapshot)

- **Status:** Accepted
- **Date:** 2026-05-29
- **Deciders:** Single owner / business stakeholder (Autoplant)

---

## Context

A manufactured FERT (e.g. GPS-100) has a recipe (BOM) that evolves as R&D substitutes cheaper/better components. The system must decide how multiple recipe versions coexist, who may switch the "current" recipe, what recipe an in-flight MO uses, and how to record what was actually built into each unit — all of which affect costing, traceability, and warranty/quality investigations.

## Decision

**A product may have multiple coexisting BOMs; exactly one is flagged default; old BOMs are never deleted.**

- **Default-switch authority:** flipping the default requires **both R&D approval (technical) AND Finance sign-off (cost-of-goods / margin impact)**. Operators cannot flip the default.
- **In-flight MOs never re-explode.** An MO that has started assembly keeps the recipe locked at MO creation.
- **New MO creation** uses whatever BOM is default at the moment of **MO creation** (not SO confirm), but the operator may explicitly override to a specific BOM.
- **As-built record:** every produced unit's serial/batch record stores **which BOM was actually used**. This snapshot is permanent and never updates — it travels with the unit into Damaged WH, returns, and warranty investigations.
- **Rolled-back BOMs are marked deprecated** — retained for historical lookup, never re-selectable for new MOs.
- **Customer contract spec:** customers do not lock Autoplant to component revisions; silent substitution to a newer BOM is acceptable. A future spec-lock would be modelled at the SO-line level as a "customer-required spec", not via BOM.
- **Trading goods (HAWA)** (e.g. boom barrier BB-200) have **no BOM** — Autoplant trusts the OEM's internal substitutions forever ("BB-200 is BB-200").

## Alternatives Considered

### Alternative A — Single mutable BOM edited in place (rejected)

- **Con:** loses recipe history; an in-flight MO's components would shift under it; as-built provenance becomes unrecoverable, crippling warranty/quality root-cause analysis.

### Alternative B — Operator-flippable default (rejected)

- **Con:** a recipe change has direct cost-of-goods and technical-fitness consequences; leaving it to operators removes the R&D + Finance control the change warrants.

### Alternative C — Lock recipe at SO confirm instead of MO creation (rejected)

- **Con:** manufacturing is BTS-driven, not SO-driven ([ADR 0003](0003-manufacturing-always-bts-driven.md)) — there is no single SO behind an MO. Locking at MO creation is the only coherent anchor.

## Consequences

### Positive

- **Full recipe history and as-built provenance** support costing, warranty, and batch-quality investigations.
- **Cost and technical risk are governed** by the dual R&D + Finance default-flip gate.
- **In-flight production is stable** — recipes never shift mid-build.

### Negative

- **BOM proliferation** over a product's life; the UI must distinguish default / deprecated / historical clearly.

### Neutral

- BOM cost rollup (see [ADR 0007](0007-inventory-valuation-moving-average-default.md)) is computed against the BOM in effect for the MO; the as-built snapshot fixes the figure per unit.

## References

- `CONTEXT.md` → "BOM Versioning (the recipe for a manufactured product)"
- Related: [ADR 0003](0003-manufacturing-always-bts-driven.md), [ADR 0014](0014-generic-manufacturing-order-two-execution-paths.md)
