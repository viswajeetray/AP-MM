# 0019 — Dispatch staging (Pick → … → Movement 601)

- **Type:** AFK
- **Source:** `docs/prd/material-management-system-prd.md` (module: Dispatch, staging)
- **ADRs:** [0002](../adr/0002-stock-state-is-storage-location.md), [0019](../adr/0019-invoice-fires-at-dispatch-hard-gate.md)
- **User stories:** 78, 79, 82, 83, 84, 85.

## What to build

The outbound WMS staging sequence (excluding the invoice gate, which is 0020). Stages with configurable actors: Pick (each manufactured-FERT serial checked against its MO — the **production-completion gate** hard-blocks any unit that didn't pass assembly→firmware→test; trading goods exempt) → Pack (Handling Units + Packlist) → Out-check → Delivery Note → [invoice gate: 0020] → Ready-for-Dispatch → Shipping Label → Load + Gate-Exit (**Movement 601** → customer virtual parking spot, status TRANSIT; diversion locked past this point). Single-shot dispatch default; partial only with Dispatch-Head approval. Per-SO staging timing (lazy default vs eager opt-in). Customer acknowledgment (Autoplant-staff-recorded) moves the SO to CLOSED. Demo: pick/pack/out-check, attempt to pick an unbuilt FERT (blocked), gate-exit a built one (601 → TRANSIT).

## Acceptance criteria

- [ ] Production-completion gate blocks any FERT serial that didn't pass production at Pick; trading goods exempt.
- [ ] Stages run with configurable actors; Movement 601 moves stock to the customer parking spot and sets TRANSIT.
- [ ] Diversion is blocked after Movement 601.
- [ ] Single-shot is default; partial dispatch requires Dispatch-Head approval.
- [ ] Per-SO staging timing (lazy/eager) is recorded and honored.
- [ ] Customer acknowledgment closes the SO; payment status does not gate closure.
- [ ] External-behaviour tests cover the production gate, 601 transit move, diversion lock, partial-dispatch gate.

## Blocked by

- 0011 — Manual stock allocation gate
- 0002 — Stock-ledger tracer bullet
- 0015 — Manufacturing Order (in-house path)
