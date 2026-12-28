# Invoza

**Invoicing made simple.**  
Create. Customize. Send.

Invoza is a modern, user-friendly invoice and receipt creation platform for freelancers, entrepreneurs, and small businesses.

## Product vision

Help small businesses create professional invoices and receipts quickly, customize their appearance, and manage their documents without needing complex accounting software.

## Planned technology stack

| Area | Technology |
|---|---|
| Application | Next.js App Router, React, TypeScript |
| UI | Tailwind CSS 4, shadcn/ui, Lucide React |
| Animation | Motion for React (`motion`) |
| Authentication | Supabase Auth |
| Database | Supabase PostgreSQL |
| File storage | Supabase Storage |
| Hosting | Vercel |
| Testing | Vitest, React Testing Library, Playwright |

## Authentication

Only email/password, Google sign-in, and Facebook sign-in are planned. Username and phone-based login are out of scope.

## Public pages

- `/` — marketing landing page.
- `/privacy` — Privacy Policy.
- `/terms` — Terms of Use.
- `/login` — sign in.
- `/signup` — create account.

## MVP scope

- Business profile and logo.
- Premade invoice and receipt templates.
- Invoice and receipt creation.
- Decimal-safe totals and transactional document numbering.
- PDF export and printing.
- Template customization.
- Dashboard and document management.
- Secure authentication and per-user data isolation.

## Non-goals for the initial release

No accounting ledger, inventory, payroll, banking, payment gateway, tax filing, CRM, public template marketplace, or subscription billing.

## Development plan

The full plan is maintained under [docs/development](docs/development/README.md).

1. Project Initialization and Architecture
2. UI/UX Foundation and Design System
3. Database Design and Security Foundation
4. Authentication and Account Management
5. Business Profile Management
6. Document Template Engine
7. Invoice and Receipt Generation
8. PDF Rendering and Printing
9. Template Customization Editor
10. Dashboard and Document Management
11. Security, QA, and Performance
12. Production Deployment and Launch

## Brand palette

| Token | Hex |
|---|---|
| Evergreen 950 | `#0B1D17` |
| Evergreen 800 | `#0F3D36` |
| Green 700 | `#0F6B58` |
| Teal 600 | `#1CA88A` |
| Mint 300 | `#7FE0C7` |
| Mint 100 | `#CFF5EA` |
| Warm neutral | `#F5F6F0` |

The application palette is separate from user-customizable invoice and receipt themes. Validate contrast before release.

## Security baseline

- Enforce authorization server-side and with Supabase RLS.
- Never expose Supabase service-role credentials in client code.
- Validate all inputs and uploaded files.
- Use private storage for user-owned assets.
- Use PostgreSQL `NUMERIC` and decimal-safe calculations for money.
- Preserve immutable snapshots of issued documents.
- Avoid arbitrary HTML/CSS/JS in templates.
- Never log credentials, tokens, or sensitive document data.

## Project status

Planning and architecture documentation baseline. Application implementation has not yet started.
