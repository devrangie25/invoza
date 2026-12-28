# Phase 10 — Dashboard and Document Management

**Outcome:** A clear home for users to find and manage their business documents.

## Dashboard

- Summary of recent invoices and receipts.
- Primary create-invoice action.
- Recent document activity.
- Useful status summaries without turning MVP into a full accounting suite.

## Document management

- List, search, filter, sort, and paginate invoices and receipts.
- View document details and status.
- Download/print PDF.
- Duplicate a document into a new draft when allowed.
- Apply safe cancellation/voiding rules rather than deleting issued records.
- Show empty, loading, and error states.

## UX and security

Keep common actions prominent and tables usable on smaller screens. All list, search, detail, download, and mutation operations must enforce ownership server-side and through RLS.

## Exit criteria

Users can reliably locate, view, and manage their own documents without cross-account data exposure.
