# 0028 — Sales-Order intake Silo 2 (AI-assisted PO + BOQ)

- **Type:** HITL (external AI integration + review-UX design)
- **Source:** `docs/prd/material-management-system-prd.md` (module: SOIntake, Silo 2)
- **ADRs:** [0011](../adr/0011-master-data-first-intake.md), [0012](../adr/0012-two-silo-so-intake.md)
- **User stories:** 22, 23.

## What to build

The AI-assisted intake silo, behind the same "draft SO" boundary as Silo 1. Upload the customer PO + an Autoplant-prepared BOQ; invoke an **external AI service** (separate API, not in this codebase) that returns structured PO metadata (PO number, due date, payment terms) and an item-level cross-check (which PO items appear in the BOQ, with quantity comparison). The AI **surfaces every deviation but resolves none**; a human (sales/sales-manager) opens a review screen showing every flagged issue, manually edits/confirms each — **no silent precedence rules** — before commit to a draft SO. HITL because it requires deciding the external AI contract/provider and reviewing the human-review UX. Demo: upload PO+BOQ, see flagged deviations, manually confirm, commit a draft SO.

## Acceptance criteria

- [ ] External AI contract/provider decided and integrated behind an interface (mockable).
- [ ] AI returns structured PO metadata + item-level cross-check; it never auto-resolves deviations.
- [ ] Every flagged deviation lands in a manual review queue; no silent precedence ("PO wins"/"BOQ wins").
- [ ] A human must confirm before commit; committed draft SO is identical in shape to Silo 1's output.
- [ ] Master-data-first hard-stop still applies (no inline create).
- [ ] External-behaviour tests cover deviation surfacing, manual-confirm-before-commit, and draft-SO parity with Silo 1.

## Blocked by

- 0010 — Sales-Order intake Silo 1
