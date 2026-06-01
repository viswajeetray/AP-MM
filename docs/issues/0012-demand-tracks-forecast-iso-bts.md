# 0012 — Demand tracks: Forecast, Internal SO (SURESH_PO), Build-to-Stock

- **Type:** AFK
- **Source:** `docs/prd/material-management-system-prd.md` (module: DemandTrack)
- **ADRs:** [0003](../adr/0003-manufacturing-always-bts-driven.md), [0004](../adr/0004-manual-stock-allocation-gate.md)
- **User stories:** 34–43.

## What to build

The three non-real-SO demand tracks. **Forecast**: approval-gated; an approved forecast goes straight to budgeting/procurement (no allocation gate, no reservation, no auto-MO). **Internal SO** (SURESH_PO/ASSURED_PO): raisable by sales execs, dispatch-hard-gated until promoted to a real SO with **mandatory Sales-Manager variance acknowledgment**; ghost-ISO forces an extend-or-fail decision at promiseDate+30. **Build-to-Stock**: a dashboard surfacing three signals (stockpile-low vs reserve, SO-shortfall pool, quarterly schedule); the BTS user manually creates each MO (MOQ-rounded, refill-nudge only when shortfall ≥ configurable `shortfallTriggerPct`, default 40%), requiring two approvals (Production Head's superior + Finance Manager). No automatic MO-spawning. Demo: approve a forecast → procurement spawns with no reservation; promote an ISO with variance ack; create a BTS MO through the two-approval gate.

## Acceptance criteria

- [ ] Approved forecast skips allocation/reservation/MO and pre-loads obligations + PRs for full qty.
- [ ] ISO is dispatch-gated until promotion; promotion requires recorded Sales-Manager variance ack.
- [ ] Ghost-ISO forces extend-or-fail at promiseDate+30.
- [ ] BTS dashboard surfaces the three signals; refill nudge respects `shortfallTriggerPct`.
- [ ] BTS MO requires two approvals; quantity rounds up to product MOQ; no auto-spawn.
- [ ] External-behaviour tests cover forecast fanout, ISO promotion gate, ghost-ISO, BTS two-approval + MOQ rounding.

## Blocked by

- 0005 — Approval engine
- 0010 — Sales-Order intake Silo 1
