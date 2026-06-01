# Schema Suggestions — Layer 2: Master data

**Consumed by issues:** [0007](../issues/0007-org-and-product-masters.md), [0008](../issues/0008-customer-vendor-masters-and-parking-spot.md), [0009](../issues/0009-bom-versioning-and-explosion.md)
**ADRs:** [0008](../adr/0008-sell-prices-not-mastered.md), [0009](../adr/0009-virtual-parking-spots-and-stock-invariant.md), [0013](../adr/0013-bom-versioning.md), [0018](../adr/0018-single-plant-org-boundary.md), [0021](../adr/0021-configurability-as-a-first-class-architectural-principle.md)

---

## Company / Plant / StorageLocation / StorageBin — `KEEP`

Org hierarchy is sound. Plant dimension stays on all data; **build no multi-plant features** ([ADR 0018](../adr/0018-single-plant-org-boundary.md)) — "plant scope" degenerates to the single Mumbai plant.

- **Invariant (DB-enforced):** `StorageLocation @@unique([plantId, code])`; bins under one location.
- **TDD anchors:** nothing pure to extract; an integration test that the org tree seeds and a product can resolve a default location.

---

## ProductMaster + split tables — `KEEP`, with edits

Keep the slim `ProductMaster` (+ `ProductPlantData`, `ProductSalesData`, `ProductPurchaseData`, `ProductValuation`) split. Behaviour (purchasable/sellable/stock-managed/BOM-explodable) derives from `MaterialType` (P9).

- **CHANGE `ProductSalesData`:** **DROP `sellingPrice`** and `priceListCode` ([ADR 0008](../adr/0008-sell-prices-not-mastered.md) — no sell-price master). **KEEP `isSalable`**, `taxCategory` (GST), `priceGroup`.
- **CHANGE `ProductValuation`:** per [01-spine.md](01-spine.md) — method comes from a system Setting; default Moving Average; drop FIFO.
- **KEEP** `ProductPlantData` planning fields and **confirm both MOQs exist:** product-MOQ on the product side and vendor-MOQ on `VendorProduct` (the larger governs at order time — [04-procurement-budget.md](04-procurement-budget.md)). **ADD** an explicit `productMOQ` and `productLotSize` if not already distinct from vendor MOQ.
- **CONFIRM** capex/opex classification and `hasBatch`/`hasSerialNo` flags exist — they drive the e-Way-Bill rule ([ADR 0019](../adr/0019-invoice-fires-at-dispatch-hard-gate.md)), OOW repair pricing ([ADR 0026](../issues/0026-warranty-repair.md)), and batch/serial creation.
- **ADD** custom-field support (every master): a `ProductMaster` row can carry `CustomFieldValue`s ([01-spine.md](01-spine.md)).
- **Invariant (service-enforced):** material-type-derived flags are computed from the type config, not stored per product (P9) — don't let a product contradict its type.
- **TDD anchors:** extract `deriveCapabilities(materialTypeCode) → {purchasable, sellable, stockManaged, bomExplodable}` as a pure function; red-test ROH/HALB/FERT/HAWA/DIEN/UNBW/NLAG each map correctly. Extract `governingMOQ(productMOQ, vendorMOQ) → max` and test it here (reused in procurement).

---

## PriceList / PriceListItem — `CHANGE`

- **DROP** `STANDARD_SELL`, `CUSTOMER`, `PROMO` from `PriceListType` ([ADR 0008](../adr/0008-sell-prices-not-mastered.md) — no customer-facing price book).
- **KEEP** `STANDARD_BUY` and `VENDOR` for **cost/vendor purchase prices** (per-vendor-per-product, updated from accepted RFQ quotes; used to pre-fill RFQs and estimate cashflow).
- **TDD anchors:** none pure; the "latest accepted vendor price" lookup is tested in procurement.

---

## Customer / Vendor (+ addresses, VendorProduct) — `KEEP` + critical side-effect

Keep masters and addresses. The behaviour change is the **auto parking-spot** ([ADR 0009](../adr/0009-virtual-parking-spots-and-stock-invariant.md)).

- **ADD side-effect:** saving a `Customer` or `Vendor` creates **exactly one** virtual `StorageLocation` (`VIRTUAL_CUSTOMER` / `VIRTUAL_VENDOR`, `linkedPartyType`/`linkedPartyId` set). No separate step.
- **Invariant (DB-enforced):** at most one parking spot per party (`@@unique([linkedPartyType, linkedPartyId])` on the virtual location); parking spots are never deleted.
- **Invariant (service-enforced):** retire = `isActive=false` (drops from pickers) while the parking spot remains for historical docs; one-off parties get the same treatment (no lightweight mode).
- **KEEP `VendorProduct`** with `vendorMOQ`, `leadTime`, `warranty`, `preferred`.
- **DROP** any customer `sellingPrice`/price-tier fields — pricing is from the PO ([ADR 0008](../adr/0008-sell-prices-not-mastered.md)).
- **TDD anchors:** test the save→one-spot side-effect against an in-memory location repo (assert exactly one created, idempotent on re-save); test retire keeps the spot. Pure helper: `parkingSpotCode(partyType, partyCode)`.

---

## BOM / BOMItem / BomDefaultPointer — `KEEP` + governance

Keep multi-BOM-per-product with a single default pointer. Add the governance and snapshot rules ([ADR 0013](../adr/0013-bom-versioning.md)).

- **KEEP** `BomDefaultPointer` (1:1 default per product), `bomType ∈ {ASSEMBLY, SUBCONTRACT, PHANTOM}`, versioning.
- **ADD** a `deprecated` flag (rolled-back BOMs retained but not re-selectable) and ensure the **as-built snapshot** is stored on the produced unit's `SerialNo`/`Batch` record (see [06-inbound.md](06-inbound.md)/[05-manufacturing.md](05-manufacturing.md)), permanent.
- **Invariant (DB-enforced):** exactly one default BOM per product at a time.
- **Invariant (service-enforced, [ADR 0013](../adr/0013-bom-versioning.md)):** default flip requires **dual R&D + Finance** approval (two `actionCode`s through the approval engine); an in-flight MO never re-explodes; HAWA (trading) products carry no BOM.
- **TDD anchors:** **BOM explosion is a prime pure-function target** — `explode(bom, qty) → [{component, qtyRequired, supplyType}]` recursing through sub-BOMs; red-test single-level, nested, scrap-%, and phantom pass-through with zero DB. Test the default-flip dual gate by faking the approval engine and asserting both approvals are required.

---

### Net deltas this layer makes

DROP: `ProductSalesData.sellingPrice`, sell-side `PriceListType`s, customer price-tier fields. ADD: parking-spot save side-effect + uniqueness, BOM `deprecated`, explicit product-MOQ, custom-field values on masters. Everything else KEEP.
