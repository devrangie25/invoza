# Phase 12 — Production Deployment and Launch

**Outcome:** Deploy Invoza safely to production and prepare for an initial free launch.

## Infrastructure

- Create separate Supabase projects for development/staging and production.
- Configure Vercel project and environment variables per environment.
- Configure production domains, HTTPS, and redirects.
- Configure Google and Facebook OAuth redirect URLs for production.
- Apply reviewed Supabase migrations through a controlled process.
- Verify private Storage buckets and RLS policies.
- Configure backups, monitoring, and alerting.

## Public website and legal readiness

- Publish the product landing page at the root route.
- Publish Privacy Policy and Terms of Use.
- Ensure public pages are responsive, accessible, and discoverable.
- Verify footer/header links and legal links from login/signup.
- Have legal content reviewed for target jurisdictions and actual data practices before public launch. Do not claim regulatory/tax compliance without appropriate validation.

## Launch checklist

- Production smoke tests for registration/login, OAuth, password recovery, onboarding, invoice creation, PDF export, and document access.
- Verify transactional document numbering.
- Verify email deliverability for authentication emails.
- Verify monitoring does not collect passwords, tokens, or sensitive document contents.
- Verify backup and recovery procedure.
- Prepare incident response and rollback runbook.
- Publish support/contact details and product status information.
- Launch the initial free product; keep subscription/payment infrastructure deferred.

## Exit criteria

Production environment is isolated, secure, monitored, recoverable, and passes smoke tests. Legal pages are published and reviewed; the free initial release is ready.
