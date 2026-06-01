# AP-IMS Implementation Issues

Tracer-bullet vertical slices derived from `docs/prd/material-management-system-prd.md`. Each issue is an independently-grabbable slice that cuts end-to-end (schema → config rows → service interface → tests → a thin verifiable demo). UI pages are deferred to a later UI PRD, so "vertical" here ends at a service/route/script demo, not a screen.

**No issue tracker is configured in this repo** (not a git repo, no GitHub remote). These markdown files ARE the issues. When a tracker is set up (Linear / GitHub Issues / Jira), transfer each file using its body verbatim and apply the `ready-for-agent` label to AFK issues; replace the numeric "Blocked by" references with the tracker's real identifiers.

**Almost all slices are AFK** (implementable + mergeable without human interaction). Two are **HITL**: 0001 (foundational tech/architecture decisions) and 0028 (external AI integration + review-UX). Start 0001 first — everything else inherits its choices.

## Dependency order

```
0001 Tech-stack & architecture (HITL)
 ├─ 0002 Stock-ledger tracer bullet
 ├─ 0003 Settings / config-registry / audit
 └─ 0004 RBAC authorization matrix
     ├─ 0005 Approval engine
     └─ 0006 Custom-field extensibility

0007 Org + product masters            ← 0002, 0003
0008 Customer/Vendor + parking-spot   ← 0002, 0007
0009 BOM versioning & explosion       ← 0005, 0007
0010 SO intake Silo 1                  ← 0008
0011 Manual allocation gate            ← 0002, 0010
0012 Demand tracks (Forecast/ISO/BTS)  ← 0005, 0010
0013 Procurement backbone (per-source) ← 0005, 0011, 0012
0014 Budget + PaymentObligation        ← 0013
0015 Manufacturing Order (in-house)    ← 0009, 0013, 0002
0016 Subcontracting (541/542)          ← 0015, 0008
0017 Goods Receipt core                ← 0013, 0002
0018 GRN discrepancy / DN / RTV        ← 0017
0019 Dispatch staging (→ 601)          ← 0011, 0002, 0015
0020 Invoice hard gate + e-Way Bill    ← 0019
0021 Credit Note + e-Way-Bill cancel   ← 0020
0022 Payments + credit-limit           ← 0014, 0020
0023 Inventory Stock Adjustment        ← 0002, 0005
0024 Stock Diversion                   ← 0014, 0019, 0023
0025 Customer Discrepancy Return       ← 0020, 0021, 0023
0026 Warranty Repair                   ← 0017, 0020, 0021
0027 Special line types                ← 0010, 0020
0028 SO intake Silo 2 (HITL)           ← 0010
```

## Index

| # | Title | Type | Blocked by |
|---|-------|------|-----------|
| [0001](0001-tech-stack-and-architecture-decisions.md) | Tech-stack & architecture decisions | HITL | — |
| [0002](0002-stock-ledger-tracer-bullet.md) | Stock-ledger tracer bullet | AFK | 0001 |
| [0003](0003-settings-config-registry-and-audit.md) | Settings, config-registry & audit | AFK | 0001 |
| [0004](0004-rbac-authorization-matrix.md) | RBAC authorization matrix | AFK | 0001 |
| [0005](0005-approval-engine.md) | Approval engine (roles + value cliffs) | AFK | 0004 |
| [0006](0006-custom-field-extensibility.md) | Custom-field extensibility | AFK | 0004 |
| [0007](0007-org-and-product-masters.md) | Org + product / UOM / material-type masters | AFK | 0002, 0003 |
| [0008](0008-customer-vendor-masters-and-parking-spot.md) | Customer & Vendor masters + parking-spot | AFK | 0002, 0007 |
| [0009](0009-bom-versioning-and-explosion.md) | BOM versioning, explosion & default-flip | AFK | 0005, 0007 |
| [0010](0010-so-intake-silo-1.md) | SO intake Silo 1 (Excel → draft SO) | AFK | 0008 |
| [0011](0011-manual-allocation-gate.md) | Manual stock allocation gate | AFK | 0002, 0010 |
| [0012](0012-demand-tracks-forecast-iso-bts.md) | Demand tracks (Forecast / ISO / BTS) | AFK | 0005, 0010 |
| [0013](0013-procurement-backbone-strict-per-source.md) | Procurement backbone (strict per-source) | AFK | 0005, 0011, 0012 |
| [0014](0014-budget-cycle-and-payment-obligations.md) | Budget cycle + PaymentObligation | AFK | 0013 |
| [0015](0015-manufacturing-order-in-house.md) | Manufacturing Order (in-house) | AFK | 0009, 0013, 0002 |
| [0016](0016-subcontracting.md) | Subcontracting (541/542 + leftover) | AFK | 0015, 0008 |
| [0017](0017-goods-receipt-core.md) | Goods Receipt core | AFK | 0013, 0002 |
| [0018](0018-grn-discrepancy-debit-note-rtv-3way-match.md) | GRN discrepancy / Debit Note / RTV / 3-way match | AFK | 0017 |
| [0019](0019-dispatch-staging.md) | Dispatch staging (→ Movement 601) | AFK | 0011, 0002, 0015 |
| [0020](0020-invoice-hard-gate-and-eway-bill.md) | Invoice-at-dispatch hard gate + e-Way Bill | AFK | 0019 |
| [0021](0021-credit-note-and-eway-bill-cancel.md) | Credit Note + e-Way-Bill cancel/reverse | AFK | 0020 |
| [0022](0022-payments-and-credit-limit.md) | Payments + credit-limit enforcement | AFK | 0014, 0020 |
| [0023](0023-inventory-stock-adjustment.md) | Inventory Stock Adjustment (sole manual qty path) | AFK | 0002, 0005 |
| [0024](0024-stock-diversion.md) | Stock Diversion (distinct document) | AFK | 0014, 0019, 0023 |
| [0025](0025-customer-discrepancy-return.md) | Customer Discrepancy Return | AFK | 0020, 0021, 0023 |
| [0026](0026-warranty-repair.md) | Warranty Repair | AFK | 0017, 0020, 0021 |
| [0027](0027-special-line-types.md) | Non-physical & special line types | AFK | 0010, 0020 |
| [0028](0028-so-intake-silo-2-ai-assisted.md) | SO intake Silo 2 (AI-assisted) | HITL | 0010 |

## Notes

- **Domain vocabulary** follows `CONTEXT.md`; each issue cites the ADRs it must respect. Deviating from an ADR requires a superseding ADR, not a silent change.
- **Out-of-scope / deferred items** (billed-service invoice timing, disputed-fault returns, dropship failure handling, period-close mechanics, over-CAP bands, GRN-before-QC inversion, out-check fail handling, etc.) are intentionally **not** issued yet — see the PRD's "Out of Scope". Issue them once their ADRs land.
- **Configurability ([ADR 0021](../adr/0021-configurability-as-a-first-class-architectural-principle.md))** is a build requirement woven through 0003–0006 and consumed everywhere; it is not a separate late-stage feature.
