# Schema Suggestions — Layer 7: Outbound & finance

**Consumed by issues:** [0019](../issues/0019-dispatch-staging.md), [0020](../issues/0020-invoice-hard-gate-and-eway-bill.md), [0021](../issues/0021-credit-note-and-eway-bill-cancel.md), [0022](../issues/0022-payments-and-credit-limit.md)
**ADRs:** [0008](../adr/0008-sell-prices-not-mastered.md), [0015](../adr/0015-annual-budget-cycle.md), [0019](../adr/0019-invoice-fires-at-dispatch-hard-gate.md)

---

## DispatchNote + DispatchItem + DispatchSerial — `KEEP` + staged lifecycle

- **KEEP** the DN header (customer, SO ref, vehicle/LR, transporter, `dispatchMode`) and lines + serials.
- **ADD seed statuses** for the staging sequence: `PICK → PACK → OUT_CHECK → DN_CUT → INVOICE_GATE → RFD → LABEL → LOADED_GATE_EXIT(601) → ACKNOWLEDGED`. Each stage a configurable actor.
- **Invariant (service-enforced):** at **Pick**, a manufactured-FERT serial is blocked unless it carries the **production-completion** marker ([06-inbound.md](06-inbound.md)); trading goods exempt. **Movement 601** moves stock to the customer parking spot and sets `TRANSIT`; **diversion is blocked past 601** ([08](08-exceptions-and-special-lines.md)).
- **Invariant (service-enforced):** single-shot dispatch is default; **partial requires Dispatch-Head approval**; per-SO staging timing (lazy default / eager opt-in) is recorded on the SO; customer acknowledgment → SO `CLOSED` (payment doesn't gate closure).
- **TDD anchors:** extract `pickGate(serial, lineType) → ok | blocked` (FERT must be production-complete) — red-test blocked-unbuilt vs allowed-built vs trading-exempt. Assert 601 posts the movement and flips diversion-allowed=false (fake movement port).

---

## Invoice + InvoiceItem — `KEEP` + hard-gate & immutability

- **KEEP** `Invoice`/`InvoiceItem` with 3-value totals, e-invoice IRN/QR fields, `dueDate`.
- **Invariant (service-enforced, [ADR 0019](../adr/0019-invoice-fires-at-dispatch-hard-gate.md)):** the invoice **fires at dispatch as a blocking gate** — the truck cannot leave until it exists. Once fired it is **locked** (Hard limit) — reductions only via `CreditNote`, never in-place edits. e-Way Bill generated **only when capex AND value > ₹50k** (threshold configurable). Software (NLAG) invoices at SO confirm. `REPLACEMENT_INVOICE` tagged + linked to original + CN.
- **CHANGE:** invoice unit price = the **agreed SO price** (`PricingCondition`), never a sell-price master ([ADR 0008](../adr/0008-sell-prices-not-mastered.md)).
- **Invariant (DB-enforced):** no update path on a fired invoice (status guard); `Invoice.invoiceNumber` unique.
- **TDD anchors:** extract `ewayBillRequired(isCapex, invoiceValue, threshold) → bool` — pure, red-test the capex×₹50k matrix. Assert gate-exit is blocked until invoice fired (fake dispatch); assert a fired invoice rejects edits.

---

## CreditNote — `ADD`

Old phase docs mention credit notes but no model. Add it as the only way to reduce a fired invoice.

- **ADD `CreditNote`** (`againstInvoiceId`, lines or full, reason, status DRAFT→POSTED). **Never modifies/cancels the original invoice** (Hard limit, [ADR 0019](../adr/0019-invoice-fires-at-dispatch-hard-gate.md)).
- **Invariant (service-enforced):** CN value uses the **original SO unit price**, not inventory valuation; GST-portal interaction (and e-Way-Bill within-24h cancel vs reverse) is encapsulated here — other modules call this service, not GST APIs.
- **TDD anchors:** assert original invoice is untouched after a partial/full CN (read-back equality). Extract `ewayBillAction(originalGeneratedAt, now) → CANCEL | REVERSE` (24h window) — pure, red-test the boundary against an injected `now`.

---

## PaymentEntry + PaymentReference — `KEEP`

- **KEEP** `PaymentEntry` (INCOMING/OUTGOING, party, amount, method, txnRef) + `PaymentReference` allocations.
- **Invariant (service-enforced):** allocation supports 1-to-1 / 1-to-many / partial; marks `PaymentSchedule`/`PaymentObligation` PAID; the IMS **records** payments only (bank transfer out-of-band); vendor production gates on advance-PAID ([04-procurement-budget.md](04-procurement-budget.md)).
- **TDD anchors:** extract `allocate(payment, openSchedules[]) → allocations[]` pure fn; red-test full, partial, and over-payment. Assert obligation flips to PAID only on Finance-confirmed receipt.

### Customer credit limit (issue 0022) — `ADD` behaviour (no new master price)

- **Invariant (service-enforced):** enforced at **SO confirm**; exposure = confirmed-not-invoiced + invoiced-not-paid (drafts/cancelled excluded); tiny configurable overshoot auto-passes; larger blocks pending **CEO override** (logged + tagged `credit-override`); payment reduces exposure only on Finance-confirmed receipt (no "pending payment" state).
- **TDD anchors:** extract `creditCheck(exposure, newSoValue, limit, overshootPct) → PASS | BLOCK_NEEDS_OVERRIDE` — pure, red-test within-limit, tiny-overshoot auto-pass, large-overshoot block. Test the override path tags the SO.

---

### Net deltas this layer makes

ADD: dispatch staging lifecycle + pick production-gate, `CreditNote`, replacement-invoice linkage, credit-limit gate. CHANGE: invoice immutability + at-dispatch hard gate; price from PO not master. KEEP DN/Invoice/Payment core.
