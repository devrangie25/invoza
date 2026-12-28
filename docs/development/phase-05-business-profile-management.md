# Phase 5 — Business Profile Management

**Outcome:** Users can maintain the business identity used in generated documents.

## Tasks

- Build first-login onboarding to collect business name, contact information, address, and optional business logo.
- Allow editing business profile details after onboarding.
- Support one business profile per account in the initial UI.
- Store logos in a private Supabase Storage bucket with validated upload constraints.
- Generate safe, short-lived access URLs for private assets.
- Preview how business details appear on supported templates.
- Keep profile data separate from immutable snapshots of issued documents.

## Security and validation

- Verify the authenticated user owns the business.
- Validate lengths, formats, and upload limits on the server.
- Never accept arbitrary remote URLs for server-side document rendering.
- Apply RLS and private storage policies.

## Exit criteria

Users can create and update their business profile and upload a logo safely. Changes to the profile do not alter previously issued documents.
