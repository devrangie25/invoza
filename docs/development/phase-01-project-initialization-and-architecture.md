# Phase 1 — Project Initialization and Architecture

**Outcome:** A maintainable, secure foundation for Invoza.

## Product identity

- **Name:** Invoza
- **Positioning:** Simple, modern invoicing for freelancers, entrepreneurs, and small businesses.
- **Tagline:** Invoicing made simple.
- **Supporting phrase:** Create. Customize. Send.
- Use `Invoza` consistently in UI, metadata, docs, packages, and repository references.

## Architecture decisions

- Frontend/application: Next.js App Router, React, TypeScript.
- UI: Tailwind CSS 4, shadcn/ui, Lucide React.
- Backend platform: Supabase Auth, PostgreSQL, and Storage.
- Hosting: Vercel.
- Testing: Vitest, React Testing Library, and Playwright.
- Architecture: modular monolith; no microservices for the MVP.
- Initial product model: one business profile per account in the UI, with `business_id` relationships to preserve a path to multi-business support.
- Initial release is free. Defer subscription billing and payment infrastructure until there is a validated need.

## Initial repository structure

```text
invoza/
├── docs/development/
├── public/
├── src/
├── supabase/
├── tests/
├── README.md
└── ...
```

## Route groups and page inventory

Separate public marketing routes, authentication routes, and protected application routes.

Public routes:
- `/` — marketing landing page.
- `/privacy` — Privacy Policy.
- `/terms` — Terms of Use.
- `/login` — login.
- `/signup` — registration.

Protected routes will include dashboard, business profile, templates, invoices, receipts, and settings.

Legal pages must be reachable from the public landing page and authentication screens. The landing page should clearly explain the product, key benefits, a primary signup call-to-action, and links to login and legal pages.

## Security architecture

- Treat the browser as untrusted.
- Enforce access control server-side and with RLS.
- Never expose Supabase service-role keys in browser code.
- Use least-privilege access and validate external authentication claims through Supabase Auth.
- Define secure redirect/callback allowlists for OAuth.
- Do not log passwords, OAuth tokens, access tokens, or sensitive customer data.
- Add rate limits/abuse controls to authentication and public endpoints where appropriate.

## Deliverables

Initialized Next.js/TypeScript application, repository conventions, safe environment variable documentation, route/module architecture, baseline linting/formatting/tests, and architecture decision records.

## Exit criteria

The repository has a reproducible local setup, clear architecture boundaries, safe environment handling, and an agreed route/page inventory. No secrets are committed.
