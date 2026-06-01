# 0013 — Procurement backbone: PR → RFQ → Vendor PO → AccountAssignment (strict per-source)

- **Type:** AFK
- **Source:** `docs/prd/material-management-system-prd.md` (modules: ProcurementRequisition, RFQ, VendorPO, AccountAssignment)
- **ADRs:** [0001](../adr/0001-strict-po-per-source-demand.md)
- **User stories:** 49–57.

## What to build

The strict 1-to-1 demand→PO procurement chain. `createPR(sourceRef, sourceTable ∈ {SOItem|ForecastItem|InternalSOItem|BuildToStockPlanItem}, …)` with **exactly one source per PR** and MOQ-rounding (`max(qty, max(productMOQ, vendorMOQ))`). `RFQService`: one PR per RFQ (no pooling), invite chosen vendors, manual close + configurable auto-close timeout, **always-manual quote selection** (off-lowest routes to Procurement Head with recorded reason). `VendorPOService`: one PO per accepted RFQ, single source line. `AccountAssignmentService`: flat `(docId, docType, sourceTable, sourceRef)` FK with `traceSourceForDoc` / `listAllDocsForSource`. Demo: two SOs needing the same product from the same vendor produce **two** POs; trace each back to its source.

## Acceptance criteria

- [ ] Exactly one (sourceTable, sourceRef) per PR; MOQ rounding applied.
- [ ] One PR per RFQ; no shared RFQ across PRs.
- [ ] Quote selection is always a manual step; off-lowest requires Procurement Head approval.
- [ ] One vendor PO per accepted RFQ; SO1+SO2 same-vendor-same-product → two POs.
- [ ] AccountAssignment is a single FK; trace and forward-trace return correct results.
- [ ] External-behaviour tests cover one-source-per-PR, no-pooling, off-lowest gate, two-PO scenario, and trace queries.

## Blocked by

- 0005 — Approval engine
- 0011 — Manual stock allocation gate
- 0012 — Demand tracks: Forecast, Internal SO, Build-to-Stock
