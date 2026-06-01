# ADR 0012: Two-Silo Sales-Order Intake (Excel-First, AI-Assisted Later)

- **Status:** Accepted
- **Date:** 2026-05-29
- **Deciders:** Single owner / business stakeholder (Autoplant)

---

## Context

Sales Orders can originate either from a clean Autoplant-coded spreadsheet or from a raw customer PO that uses the customer's own part names and needs translation into Autoplant's product codes. These two intake mechanisms have very different mechanics — one is a deterministic parse, the other involves an external AI cross-check — but everything downstream of "save as draft" is identical. The system must decide whether to build them as one screen or two, and which to build first.

## Decision

**Sales Orders enter through one of two distinct intake silos. The intake mechanism differs; everything downstream of "save as draft" is the same.**

### Silo 1 — Direct Excel upload (implement first)

A sales user fills a standard Autoplant Excel template entirely in Autoplant's own product codes / customer codes / quantities, uploads it; the system parses, validates, and commits to a draft SO. **No AI matching.** This is the workhorse path for v1.

### Silo 2 — Customer PO + internal BOQ, AI-assisted (implement later)

The user uploads **two documents**: the **Customer PO** (for PO number, due/expiry date, payment terms, and the customer's own part codes) and a **BOQ prepared by Autoplant sales** (the same items in Autoplant's product codes — sales is accountable for this translation). An **external AI service** (separate API, not part of this codebase) returns structured PO metadata and an item-level cross-check (which PO items appear in the BOQ, with quantity comparison).

- The AI performs **sanity-check / validation** (did sales translate correctly), **not** free-text matching.
- **The AI surfaces every deviation but resolves none.** A human (sales / sales-manager) opens a review screen showing every flagged issue, manually checks/edits each, and explicitly confirms before commit.
- **No silent precedence rules** ("PO wins over BOQ", "master wins over PO") — every contested value lands in the manual review queue.
- The internal SO number is Autoplant's own counter (not from either document); where it is allocated is TBD.

## Alternatives Considered

### Alternative A — One unified intake screen handling both (rejected)

- **Con:** the deterministic-parse path and the AI-cross-check path have different validation, review, and confirmation flows; merging them would couple the simple workhorse path to the AI integration and delay v1.

### Alternative B — Build the AI-assisted silo first (rejected)

- **Con:** depends on an external AI API and a heavier review UX; the Excel path delivers the core SO pipeline sooner and de-risks everything downstream. Excel-first lets Silo 2 slot in later behind the same "draft SO" boundary.

### Alternative C — Let the AI auto-resolve mismatches with precedence rules (rejected)

- **Con:** silent precedence would commit a wrong quantity or price without a human catching it; Autoplant requires a deliberate human confirmation on every flagged deviation.

## Consequences

### Positive

- **v1 ships the core SO pipeline fast** via the deterministic Excel path.
- **The AI integration is isolated** behind the "draft SO" boundary — it can be added without touching downstream allocation/procurement/dispatch.
- **Human accountability is preserved** — sales owns the translation; a human confirms every AI-flagged deviation.

### Negative

- **Two intake code paths** to maintain once Silo 2 lands.
- **Silo 2 depends on an external AI service** outside this codebase (availability, contract, format coupling).

### Neutral

- Both silos honour the master-data-first rule ([ADR 0011](0011-master-data-first-intake.md)) — neither creates masters inline.

## References

- `CONTEXT.md` → "Sales Order Intake — two silos"
- Related: [ADR 0011](0011-master-data-first-intake.md)
