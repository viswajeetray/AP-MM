# 0027 — Non-physical & special line types (service, software, demo, on-site, dropship)

- **Type:** AFK
- **Source:** `docs/prd/material-management-system-prd.md` (special line types)
- **ADRs:** [0009](../adr/0009-virtual-parking-spots-and-stock-invariant.md), [0019](../adr/0019-invoice-fires-at-dispatch-hard-gate.md)
- **User stories:** 111–115.

## What to build

The line types that don't move through the warehouse normally. **Service (DIEN)**: completion confirmed by a person (on-site engineer or coordinator) via a lightweight checkbox + confirmedBy/At (no mandatory photo/signature v1), partial completion bills what's delivered. **Software licence (NLAG)**: invoice off SO confirm, no licence-issuance state. **Demo units (UNBW)**: central non-valuated pool with three outcomes (return / write-off / convert-to-sale at standard cost with Sales-Manager approval, serial preserved). **On-site assembly**: non-billable tracking flag (no service line, no price, no gate) while serialized units inside still pass the Airoli production-completion gate. **Dropship**: two near-simultaneous paper movements (vendor spot → Autoplant books → customer spot) and two legally-distinct GST sales, recorded by a sales coordinator. Demo: confirm a service line complete (partial), invoice an NLAG line at confirm, convert a demo unit, record a dropship double-move.

## Acceptance criteria

- [ ] Service lines close on human confirmation (confirmedBy/At) with partial-completion billing.
- [ ] NLAG lines invoice at SO confirm with no issuance state.
- [ ] Demo pool is central, non-valuated; convert-to-sale flips UNBW→FERT at standard cost with Sales-Manager approval, serial preserved.
- [ ] On-site assembly is a non-billable flag; interior serialized units still pass the production gate.
- [ ] Dropship records two paper movements (parking-spot invariant intact) and two GST sales with divergent ship-from/ship-to.
- [ ] External-behaviour tests cover each line type's distinct completion/invoice/movement behaviour.

## Blocked by

- 0010 — Sales-Order intake Silo 1
- 0020 — Invoice-at-dispatch hard gate
