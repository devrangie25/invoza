# Invoza — Development Plan

**Invoicing made simple.** Create. Customize. Send.

This directory contains the 12-phase implementation plan for Invoza, a modern invoice and receipt creation platform for freelancers, entrepreneurs, and small businesses.

## Product identity

- Name: **Invoza**
- Tagline: **Invoicing made simple.**
- Personality: clear, trustworthy, modern, approachable, efficient.
- Initial release: free. Subscription/payment infrastructure is deferred until product validation.

## Architecture baseline

- Next.js App Router, React, TypeScript.
- Tailwind CSS 4, shadcn/ui, Lucide React.
- Supabase Auth, PostgreSQL, and Storage.
- Vercel hosting.
- Vitest, React Testing Library, and Playwright.
- Modular monolith; no MVP microservices.

## Phase sequence

1. [Project Initialization and Architecture](phase-01-project-initialization-and-architecture.md)
2. [UI/UX Foundation and Design System](phase-02-ui-ux-foundation-and-design-system.md)
3. [Database Design and Security Foundation](phase-03-database-design-and-security-foundation.md)
4. [Authentication and Account Management](phase-04-authentication-and-account-management.md)
5. [Business Profile Management](phase-05-business-profile-management.md)
6. [Document Template Engine](phase-06-document-template-engine.md)
7. [Invoice and Receipt Generation](phase-07-invoice-and-receipt-generation.md)
8. [PDF Rendering and Printing](phase-08-pdf-rendering-and-printing.md)
9. [Template Customization Editor](phase-09-template-customization-editor.md)
10. [Dashboard and Document Management](phase-10-dashboard-and-document-management.md)
11. [Security, QA, and Performance](phase-11-security-qa-and-performance.md)
12. [Production Deployment and Launch](phase-12-production-deployment-and-launch.md)

## Global requirements

- Public website includes a marketing landing page at `/`, Privacy Policy at `/privacy`, and Terms of Use at `/terms`.
- Authentication offers **only** email/password, Google, and Facebook.
- The signup form collects only email and password, plus the required legal acknowledgement; business details are collected during onboarding.
- Use Motion for React (Motion Dev) for restrained and accessible animations.
- Application brand palette must remain independent from user-customizable invoice/receipt colors.
- Enforce authorization server-side and through Supabase RLS.
- Never expose service-role credentials client-side.
- Preserve immutable snapshots of issued documents.
- Use PostgreSQL `NUMERIC` and decimal-safe monetary calculations.
- Validate all public inputs, uploads, OAuth callbacks, and template configurations.
- Do not claim legal, tax, or regulatory compliance without suitable review.
