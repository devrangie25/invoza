# Phase 7 — Invoice and Receipt Generation

**Outcome:** Users can create, manage, and issue accurate invoices and receipts.

## Invoice capabilities

- Create and edit drafts.
- Select or enter customer details.
- Add line items, descriptions, quantity, unit price, discounts, and supported tax fields where applicable.
- Calculate subtotal, discounts, taxes, and total using decimal-safe logic.
- Support invoice issue date, due date, notes, and payment instructions.
- Generate unique document numbers transactionally.
- Support lifecycle statuses such as draft, issued, paid, overdue, and cancelled where appropriate.

## Receipt capabilities

- Create a receipt from a recorded payment or as a standalone receipt where product rules allow.
- Capture payment date, amount, method, reference, and notes.
- Preserve a snapshot of issuer, customer, and line-item/payment details.
- Ensure receipt totals reconcile with the recorded payment.

## Critical financial rules

- Calculate authoritative totals on the server.
- Use PostgreSQL `NUMERIC` and decimal-safe application arithmetic.
- Do not trust client-calculated totals.
- Allocate document numbers transactionally; do not query latest number and increment in application code.
- Enforce uniqueness with database constraints.
- Preserve immutable snapshots after issue.
- Record state transitions and prevent unauthorized edits to issued documents.

## Scope exclusions

No accounting ledger, inventory, payroll, banking, tax filing, CRM, payment gateway, or subscription billing in the MVP.

## Exit criteria

Invoice and receipt creation, calculations, numbering, and lifecycle transitions are correct, transaction-safe, tested, and protected by ownership policies.
