# 0026 — Warranty Repair (Repair PO custody-only, OOW pricing, replacement)

- **Type:** AFK
- **Source:** `docs/prd/material-management-system-prd.md` (module: WarrantyRepair)
- **ADRs:** [0002](../adr/0002-stock-state-is-storage-location.md), [0007](../adr/0007-inventory-valuation-moving-average-default.md), [0019](../adr/0019-invoice-fires-at-dispatch-hard-gate.md)
- **User stories:** 101, 102.

## What to build

The Repair PO flow for customer-owned units. Inbound is **custody-only**: customer-owned, no valuation, no bin, skips Quarantine/QC, lands in Repair Zone. `pricingMode ∈ {WARRANTY, OUT_OF_WARRANTY}`. In-warranty repairable → fix + return, no CN/invoice. In-warranty non-repairable → outcome REPLACED: faulty unit → Scrap/Damaged, fresh FERT shipped as warranty replacement, **no CN/invoice/SO**, warranty-loss P&L hit at current valuation; replacement still ships with e-Way Bill (consignment value = current valuation) if rules apply. OOW → Repair Quote (parts+labour+GST) → customer acceptance → repair → Service Invoice at return: OPEX always bills; CAPEX adds a per-case charge/absorb toggle (configurable approver) before the invoice gate. State machine below (from design).

```
OPENED → DIAGNOSED
  → (OOW)      AWAITING_QUOTE_ACCEPT → IN_REPAIR
  → (WARRANTY) IN_REPAIR
IN_REPAIR → completeRepair(REPAIRED) → AWAITING_OUTBOUND    → DISPATCHED → CLOSED
IN_REPAIR → completeRepair(REPLACED) → AWAITING_REPLACEMENT → DISPATCHED → CLOSED
# CAPEX + OOW: setCapexChargeToggle(charge) required before the dispatch gate.
```

## Acceptance criteria

- [ ] Repair PO opens customer-owned in Repair Zone (no valuation, no bin, skips Quarantine/QC).
- [ ] WARRANTY repaired/replaced fire no CN/invoice; replacement books a warranty-loss P&L hit at current valuation.
- [ ] OOW + OPEX always bills a Service Invoice at return; OOW + CAPEX requires the charge/absorb toggle before dispatch.
- [ ] Repair Quote requires explicit customer acceptance before repair (OOW).
- [ ] Illegal state transitions are rejected (e.g. acceptQuote when WARRANTY).
- [ ] External-behaviour tests cover custody inbound, both warranty outcomes, OOW opex/capex branches, and state-machine guards.

## Blocked by

- 0017 — Goods Receipt core
- 0020 — Invoice-at-dispatch hard gate
- 0021 — Credit Note + e-Way-Bill cancel/reverse
