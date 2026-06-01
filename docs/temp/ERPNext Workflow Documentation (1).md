# ERPNext Workflow — Autoplant Implementation
**Source:** ERPNext diagram version 7.drawio  
**Date:** 2026-05-28

---

## How to Read This Document

The workflow is a swimlane matrix:
- **Rows (departments):** Each section below = one department lane
- **Columns (stages):** Creation → Approval/Review → Exception → Fulfillment
- **Bold arrows** = normal happy-path flow
- **Black dotted arrows** = an exception is triggered at that step
- **Red dotted arrows** = action taken to resolve an exception
- **Bidirectional dotted** = two steps are interdependent

---

## End States

| State | Trigger | ERPNext Doctype |
|-------|---------|-----------------|
| **End: Order Fulfilled** | Invoice paid after installation/delivery | Payment Entry |
| **End: Order Cancelled** | Customer cancels before purchase/manufacturing | Cancel SO/PO |
| **End: Order Short-Closed** | Customer partially reduces or changes order post-dispatch | Short Close PO |

---

## 1. DEAL DESK

### Normal Flow
1. **Start**
2. **Sales Order Creation** — entered in ERPNext manually or via Salesforce integration  
   *Doctype: Sales Order*
3. **Is new customer / project?** (decision diamond)
   - **YES** → go to PLANNING TEAM (Budget Sheet)
   - **NO** → go to INVENTORY (Inventory Check) — existing customers may already have reserved/planned stock

### Exceptions
| Exception | Action | Doctype |
|-----------|--------|---------|
| Customer cancels order before purchase/manufacturing | Sales Order Cancellation → End: Order Cancelled | Sales Order |
| Customer reduces quantity after purchase/manufacturing | Amend Sales Order / keep extra in warehouse | Sales Order |
| Customer changes item before purchase/manufacturing | Cancel PO, amend new PO to Sales Order | Sales Order |
| Customer changes order after partial shipping | Short-close PO → End: Order Short-Closed | Purchase Order |
| Mid-flight amendment (customer amends SO during fulfilment) | Short-close & Amend → restart or abort | Sales Order, PO |

---

## 2. PLANNING TEAM

### Normal Flow
1. **Sales Forecast** — periodic MRP/production planning input (also triggered from Start)  
   → feeds into Budget Sheet  
   *Doctype: Budget, Material Request*
2. **Budget Sheet** — rank PRs, check budget headroom  
   *Doctype: Material Request, Budget*
3. **Planning and Prioritization** — validate requirements against approved budget  
   *Doctype: Budget*
4. Routes **simultaneously** to one or more of:
   - → **In-House Assembly** (PRODUCTION) — labelled "Inhouse assembly"
   - → **In-House Manufacturing** (PRODUCTION) — labelled "Manufacturing / No Inventory available"
   - → **Dispatch Plan** (DISPATCH) — labelled "Outsourced Assembly" (raw materials need to be dispatched to vendor)
   - → **Dispatch Plan** (DISPATCH) — labelled "Dispatch Plan" (stock already available, trigger outbound)
   - → **PR Creation/Review** (PROCUREMENT) — labelled "Budget Approved / As-is sales/procure"

### Exceptions
| Exception | Action | Doctype |
|-----------|--------|---------|
| Rush/emergency order | Elevate MR priority, bypass SLA | Material Request, Work Order |
| Duplicate or excess MR | Reject MR, transfer from dead stock | Material Request, Stock Entry |
| Item obsolete / substitution needed | Short-close MR, add item alternative | Material Request, Item Alternative |
| Budget exceeded | Re-evaluate → back to Budget Sheet | Budget |

---

## 3. FINANCE / MGMT

This department lane holds exception nodes only — Finance is triggered reactively from other lanes.

| Exception | Trigger | Action | Doctype |
|-----------|---------|--------|---------|
| Budget Not Approved | From Planning or Manufacturing | Reject Material Request | Material Request, Budget |
| Vendor Advance Required | From Outsourced Assembly or Procurement | Create Advance Payment Entry | PO, Payment Entry, Purchase Invoice |
| Credit Limit Exceeded | From Invoicing | Block Delivery, request payment | Customer, Delivery Note, Payment Entry |
| 3-Way Match Failure | From Invoicing (qty/price mismatch) | Hold Invoice, raise Debit Note | Purchase Receipt, Purchase Invoice, Debit Note |

### Invoicing (Fulfillment column)
- **Invoicing** — Generate Sales/Purchase Invoice (triggered after DC creation)  
  *Doctype: Sales Invoice, Purchase Invoice*
- From Invoicing:
  - → Dispatch and Invoicing (physical handover proceeds after invoice is raised — GST compliance: invoice before dispatch)
  - → CAPEX E-way Bill (if item is capital goods — e-way bill requires IRN from invoice)
  - Exceptions: credit limit, advance, 3-way match failures

---

## 4. PROCUREMENT

### Normal Flow
1. **PR Creation / Review** — review and approve Material Request  
   *Doctype: Material Request, Workflow Action*
2. **Vendor Selection** — send RFQ to vendors  
   *Doctype: MR, PO, Purchase Receipt*
3. **As-Is Sale / Procurement** — procure finished goods  
   *Doctype: MR, PO, Purchase Receipt*
4. **Procurement Complete** → Gate Entry (INVENTORY)

### Exceptions
| Exception | Action | Doctype |
|-----------|--------|---------|
| Vendor price too high | Reject Supplier Quotation / negotiate | Supplier Quotation |
| Pricing disagreement during procurement | Negotiation / Reject Quotation → re-enter As-Is Procurement | Supplier Quotation |
| Supplier delay / misses delivery date | Follow-up / Expedite Vendor | PO (To Receive) |
| Partial vendor delivery | Receive only arrived items, await backorder | Purchase Receipt |
| Duplicate MR found | Reject MR, transfer from dead stock | Material Request, Stock Entry |
| Item obsolete | Short-close MR, add item alternative | Material Request, Item Alternative |

---

## 5. PRODUCTION

### Normal Flow — In-House Assembly
1. **In-House Assembly** — bundle raw materials  
   *Doctype: Work Order, Stock Entry*
2. **Semi-Finished Goods Testing** — inspect before moving to finished goods  
   *Doctype: Quality Inspection, Stock Entry*
3. Assembly Complete → **QC Inspection** (INVENTORY lane)

### Normal Flow — In-House Manufacturing
1. **In-House Manufacturing** — process raw materials via workstations  
   *Doctype: Production Plan, Work Order, Job Card*
2. Manufacturing Complete → **QC Inspection** (INVENTORY lane)

### Normal Flow — Outsourced / Subcontract Assembly (Fulfillment column)
1. Raw materials dispatched from INVENTORY (Deplete Stock) → **Outsourced Assembly**  
   *Doctype: PO (Subcontract), Receipt*
2. Subcontracting Complete → **Gate Entry** (INVENTORY inbound process)

### Exceptions
| Exception | Action | Doctype |
|-----------|--------|---------|
| Missing RM stock before repack | Material Shortage at Station | Work Order, Stock Entry |
| Missing RM before work order | Material Shortage at Station | Work Order, Stock Entry |
| Overconsumption of RM | Issue extra material | Stock Entry (Material Issue) |
| Damaged semi-finished goods | Future Repairs queue OR add as Scrap to inventory → routed through Quarantine Zone | Stock Entry (Scrap), Maintenance Schedule |
| Subcontractor ruins RM | Scrap & Re-issue RM → back to Vendor Selection | Stock Entry (Scrap/Transfer) |
| Assembled/manufactured item fails QC | Scrap & Rework → back to Manufacturing | QA Inspection, Stock Entry |

---

## 6. INVENTORY

This lane covers two sub-processes: **Inbound (receiving)** and **Stock Management**.

---

### 6A. Inbound Receiving

#### Normal Flow
1. **Gate Entry** — stamp vendor invoice with: date, AWB no, courier, no. of boxes, material name, qty  
   *Doctype: Purchase Receipt (Draft)*
2. **Quarantine Zone** — receive goods and hold in quarantine area pending QC  
   *Doctype: Warehouse (Quarantine)*
3. **QC Inspection** — inspect items in quarantine zone  
   *Doctype: Quality Inspection*
4. **QC Signoff** — approve Quality Inspection  
   *Doctype: Quality Inspection (Submit)*
5. **GRN Generation** — create Goods Receipt Note after QC pass  
   *Doctype: Purchase Receipt (Submitted)*
6. **Handling Unit Creation** — assign Serial No / Batch No per item  
   *Doctype: Serial No, Batch*
7. **Bin Assignment + Putaway** — assign warehouse bin; show nearby empty bins if bin full or new product  
   *Doctype: Putaway Rule, Stock Entry*
8. → **Stockpile** (item now in warehouse stock)

#### Inbound Exceptions
| Exception | Trigger | Action | Doctype |
|-----------|---------|--------|---------|
| Invoice / Qty Mismatch at Gate | Gate Entry | Record discrepancy, hold for vendor clarification | Purchase Receipt |
| Inbound QC Fail | QC Inspection | Return Material & Debit Note → Return to Vendor | Quality Inspection, Purchase Return, Debit Note |
| Return to Vendor | QC Fail | Arrange return of failed goods, raise Debit Note, amend PO | Purchase Return, Debit Note, PO (Amendment) |
| Bin Full / New Product | Bin Assignment | Show nearby empty bins for alternative placement → retry putaway | Putaway Rule |

---

### 6B. Stock Management

#### Normal Flow
1. **Inventory Check** — evaluate projected quantity  
   *Doctype: Warehouse, Bin*
   - **Full inventory available** → Deplete Stock
   - **No inventory** → Planning Team (Budget Sheet) to trigger procurement/manufacturing
2. **Stockpile** — items stored in warehouse  
   *Doctype: Stock Entry (Material Receipt)*
3. **Deplete Stock** — issue/transfer items out of warehouse  
   *Doctype: Stock Entry (Material Issue / Transfer)*
   - For customer delivery: stock depletion linked to Delivery Challan creation (bidirectional dependency)
   - For outsourced assembly: raw materials sent to subcontractor

#### Stock Management Exceptions
| Exception | Trigger | Action | Doctype |
|-----------|---------|--------|---------|
| Phantom stock (physical stock missing) | Stockpile check | Stock Reconciliation & Re-check | Stock Reconciliation |
| Goods fail QC (assembled/manufactured) | Stockpile | Scrap or Rework Item | QA Inspection, Stock Entry |
| Wrong serial number at dispatch | Deplete Stock | Stock Recon at Site | Stock Reconciliation |
| Stock diversion | Deplete Stock | Stock Recon & Re-check | Stock Reconciliation |
| Is Delivery Note submitted? | Stock Diversion check | Yes → cancel DN, re-issue; No/Drafted → proceed | Delivery Note |
| Scrap & Rework | QC fail | Return to In-House Assembly | Stock Entry, Work Order |

---

## 7. DISPATCH

### Normal Flow — Outbound Preparation
1. **Dispatch Plan + Stock Allocation** — create dispatch plan, check and reserve stock  
   *Doctype: Delivery Note (Draft), Stock Reservation*  
   Triggered from: Planning (fin-budget-check) OR Outsourced Assembly path
2. **Picking** — pick items from warehouse bins per Pick List  
   *Doctype: Pick List*
3. **Outbound QC** — quality check before packing  
   *Doctype: Quality Inspection*
4. **Packing + Packlist** — pack items, create packing slip (QC Passed)  
   *Doctype: Packing Slip*
5. **Delivery Challan + Shipping Label** — create DC, attach shipping label  
   *Doctype: Delivery Note (Submit), Stock Entry*  
   *(At this point, stock is depleted — bidirectional dependency with Deplete Stock)*
6. → **Invoicing** (FINANCE lane) — generate Sales Invoice / IRN  
   *(Invoice must be raised before physical dispatch — GST e-invoicing compliance)*
7. **CAPEX: E-way Bill** *(if capital goods)* — generate e-way bill linked to Invoice IRN  
   *Doctype: E-way Bill, Sales Invoice*
8. **Dispatch and Invoicing** — physical handover of goods to transporter  
   *Doctype: Delivery Note, Sales Invoice, Purchase Receipt*

### Normal Flow — Post-Dispatch Routing
After physical dispatch, **Post-Dispatch Route?** diamond routes to:

| Route | Condition | Next Step |
|-------|-----------|-----------|
| **Installation Required** | Product needs on-site installation | → Successful Installation (INSTALLATION) |
| **Assembly Required** | Components need on-site assembly at customer premises | → On-Site Assembly (INSTALLATION) |
| **Direct Delivery / Order End** | Simple delivery, no further action needed | → End: Order Fulfilled (Payment Entry) |

### Dispatch Exceptions
| Exception | Trigger | Action | Doctype |
|-----------|---------|--------|---------|
| Low / no stock | Dispatch Plan | Create Material Request / Purchase Request → Raise PR to PROCUREMENT | Material Request |
| Customer refuses GRN | Dispatch and Invoicing | Return to Warehouse | Delivery Note, Sales Return |
| Partial inventory available | Dispatch and Invoicing | Dispatch available items only (Partial Customer Delivery) | Delivery Note |
| Lost / damaged in transit | Dispatch and Invoicing | Write-off & Claim | Journal Entry, Stock Entry |
| Serial No. Mismatch | Deplete Stock / Dispatch | Stock Recon at Site | Stock Reconciliation |
| Order returned by customer/vendor | DC+Shipping | Cancel invoice, raise Debit Note, same inward process (Gate Entry), retry dispatch | Delivery Note (Return), Sales Invoice (Cancel), Debit Note |

---

## 8. INSTALLATION

### Normal Flow — Installation
1. **Successful Installation** — log hours, obtain customer sign-off  
   *Doctype: Task, Timesheet, Stock Entry*
2. → **End: Installation Complete**
3. → **Invoice Paid** → **End: Order Fulfilled (Payment Entry)**

### Normal Flow — On-Site Assembly
1. **On-Site Assembly** — assemble components at customer site, obtain customer sign-off  
   *Doctype: Work Order, Stock Entry, Task*
2. → **End: Installation Complete**
3. → **Invoice Paid** → **End: Order Fulfilled (Payment Entry)**

### Installation Exceptions
| Exception | Action | Doctype |
|-----------|--------|---------|
| Dead on Arrival (DOA) | Sales Return + issue Replacement Delivery Note → Replacement Dispatch | Delivery Note (Return), Delivery Note |
| Breaks within warranty | Internal Cost, no customer invoice → Repaired (no charge) → End: Installation Complete | Warranty Claim, Maintenance Visit, Stock Entry |
| Out-of-warranty break | Quote → Fix → Invoice Parts & Labour → End: Installation Complete | Issue, Quotation, Sales Invoice |
| 3rd Party Installer fails SLA | Short-close Sub PO, reassign task in-house | PO (Service), Task, Project |

---

## Cross-Lane Dependencies

| From | To | Type | Label |
|------|----|------|-------|
| Start (Deal Desk) | Sales Forecast (Planning) | Bold | — |
| Is new customer? YES | Budget Sheet (Planning) | Bold | — |
| Is new customer? NO | Inventory Check (Inventory) | Bold | — |
| Inventory Check | Planning Budget Sheet | Bold | No inventory available |
| Planning fin-budget-check | In-House Assembly (Production) | Bold | Inhouse assembly |
| Planning fin-budget-check | Manufacturing (Production) | Bold | Manufacturing |
| Planning fin-budget-check | Dispatch Plan (Dispatch) | Bold | Outsourced Assembly |
| Planning fin-budget-check | Dispatch Plan (Dispatch) | Bold | Dispatch Plan |
| Planning fin-budget-check | PR Review (Procurement) | Bold | Budget Approved |
| Planning fin-budget-check | Stockpile (Inventory) | Bidirectional dotted | — |
| As-Is Procurement | Gate Entry (Inventory) | Bold | Procurement Complete |
| In-House Assembly | QC Inspection (Inventory) | Bold | Assembly Complete |
| In-House Manufacturing | QC Inspection (Inventory) | Bold | Manufacturing Complete |
| Outsourced Assembly | Gate Entry (Inventory) | Bold | Subcontracting Complete |
| Deplete Stock | Outsourced Assembly (Fulfillment) | Bold | Raw material dispatch for outsource assembly |
| Deplete Stock ↔ DC+Shipping | Bidirectional dotted | Stock depletion at DN |
| DC+Shipping | Invoicing (Finance) | Bold | Generate Invoice |
| Invoicing | Dispatch and Invoicing | Bold | Dispatch after Invoice |
| Invoicing | CAPEX E-way Bill | Dashed | If CAPEX item |
| Dispatch and Invoicing | Post-Dispatch Route? diamond | Bold | — |
| Post-Dispatch diamond | Successful Installation | Bold | Installation Required |
| Post-Dispatch diamond | On-Site Assembly | Bold | Assembly Required |
| Post-Dispatch diamond | End: Order Fulfilled | Bold | Direct Delivery / Order End |
| End: Installation Complete | End: Order Fulfilled | Bold | Invoice Paid |
| Exception: Low Stock | PR Review (Procurement) | Red dotted | Raise PR |
| Exception: Order Returned | Gate Entry (Inventory) | Red dotted | Same inward process + invoice cancel |
| DOA | Dispatch and Invoicing | Red dotted | Replacement Dispatch |
| Inbound QC Fail | Vendor Selection (Procurement) | Red dotted | Re-order |
| Damaged Goods (Production) | Quarantine Zone (Inventory) | Red dotted | — |
| Scrap/Rework (Inventory) | In-House Assembly (Production) | Red dotted | Scrap & Rework |
