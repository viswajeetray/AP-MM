# 0008 — Customer & Vendor masters + auto virtual parking-spot

- **Type:** AFK
- **Source:** `docs/prd/material-management-system-prd.md` (module: MasterData, part 2)
- **ADRs:** [0009](../adr/0009-virtual-parking-spots-and-stock-invariant.md), [0008](../adr/0008-sell-prices-not-mastered.md)
- **User stories:** 17, 18.

## What to build

Customer and Vendor masters with addresses (CustomerAddress/VendorAddress), vendor-product links (vendor part #, lead time, vendor-MOQ, warranty), payment-term assignment, and the **save-side-effect that auto-creates exactly one virtual parking spot per party** (a virtual StorageLocation). Retiring a party marks it inactive (drops from pickers) but keeps the parking spot so historical documents stay readable. **No sell-price master** — only cost/vendor price scaffolding. Demo: save a vendor and a customer; assert one parking spot each; retire one and assert inactive + spot retained.

## Acceptance criteria

- [ ] Saving a vendor or customer auto-creates exactly one virtual parking spot (no separate step).
- [ ] Parking spots are never deletable; retire = inactive with spot retained.
- [ ] One-off parties get the same treatment (no lightweight mode).
- [ ] No customer-facing sell-price master exists.
- [ ] Vendor-product carries vendor-MOQ / lead time / warranty.
- [ ] External-behaviour tests cover parking-spot auto-create, retire-keeps-spot, and one-spot-per-party.

## Blocked by

- 0002 — Stock-ledger tracer bullet
- 0007 — Org hierarchy + product / UOM / material-type masters
