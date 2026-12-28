# Phase 3 — Database Design and Security Foundation

**Outcome:** Secure and scalable Supabase data foundation.

## Tasks

- Define PostgreSQL schema and relationships for profiles, businesses, customers, document templates, invoices, receipts, and document line items.
- Use UUID primary keys and explicit ownership/business relationships.
- Use PostgreSQL `NUMERIC` for monetary values; never floating-point for persisted currency arithmetic.
- Add indexes for ownership, lookup, status, and date queries.
- Add constraints for required fields, valid statuses, unique document numbers within the appropriate business/document series, and referential integrity.
- Create RLS policies for every user/business-owned table.
- Write cross-user isolation tests using at least two separate users.
- Keep private files in private Storage buckets with ownership policies and short-lived signed URLs.
- Store issued-document snapshots to preserve historical business/customer/document details.
- Add audit-relevant timestamps and carefully scoped audit records where useful.

## Security requirements

- Never expose Supabase service-role credentials to client code.
- Do not trust client-supplied user or business IDs without verifying ownership.
- Apply least-privilege grants and RLS.
- Validate file metadata and size; do not trust MIME type alone.
- Do not store secrets in tables readable by clients.
- Test anonymous, authenticated, owner, and non-owner access paths.

## Deliverables

Schema migrations, RLS policies, storage policies, seed data, database diagram, and security tests.

## Exit criteria

All ownership boundaries are enforced by the database, money uses exact decimal types, and cross-tenant access tests pass.
