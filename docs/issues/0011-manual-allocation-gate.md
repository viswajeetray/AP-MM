# 0011 — Manual stock allocation gate

- **Type:** AFK
- **Source:** `docs/prd/material-management-system-prd.md` (module: Allocation)
- **ADRs:** [0002](../adr/0002-stock-state-is-storage-location.md), [0004](../adr/0004-manual-stock-allocation-gate.md)
- **User stories:** 44, 45, 46, 47, 48.

## What to build

The deliberate human gate between SO confirm and downstream procurement/manufacturing. After CONFIRMED, an inventory executive allocates from-stock vs to-be-procured per line. Allocation places a **claim-tag** on units (they stay physically in their Main-WH bin — not a movement, not a virtual "allocated" warehouse) and only then spawns reservations/PRs. Manufactured-FERT shortfall → **ON_HOLD** (into the BTS pool, never an auto-MO); trading-good shortfall → direct PR. Internal SOs pass the same gate. `confirmSO()` has **no** procurement/manufacturing side-effects. Inventory never rejects an SO (may push out the date). Demo: confirm an SO, allocate part from stock, send the rest to procurement; assert claim-tags and no MO spawned.

## Acceptance criteria

- [ ] `confirmSO()` produces no reservations/PRs/MOs by itself.
- [ ] Allocation places claim-tags; recorded location still matches physical bin (no movement).
- [ ] FERT shortfall goes ON_HOLD (no auto-MO); trading-good shortfall spawns a direct PR.
- [ ] Internal SOs pass through the same gate.
- [ ] Inventory never refuses an SO for low stock / long lead time.
- [ ] External-behaviour tests cover no-side-effect confirm, claim-tag allocation, and shortfall routing.

## Blocked by

- 0002 — Stock-ledger tracer bullet
- 0010 — Sales-Order intake Silo 1
