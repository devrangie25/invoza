# Phase 11 — Security, QA, and Performance

**Outcome:** A secure, tested, accessible, and performant release candidate.

## Security verification

- RLS isolation tests across multiple accounts.
- Authentication and OAuth configuration review.
- Session and password recovery tests.
- CSRF, XSS, open redirect, and injection review.
- Storage access and signed URL review.
- Authorization checks for every server action/API route.
- Rate limiting and abuse controls.
- Dependency and secret scanning.
- Safe logging and error handling.
- Review privacy disclosures and data retention/deletion workflows.

## Functional QA

- Public landing page and responsive navigation.
- Login/signup via email/password, Google, and Facebook.
- Privacy Policy and Terms of Use links and rendering.
- Business onboarding/profile.
- Template selection and customization.
- Invoice/receipt calculation, numbering, and status transitions.
- PDF preview, export, and printing.
- Cross-browser and mobile checks.

## Accessibility and performance

Keyboard-only navigation, screen-reader labels, contrast, focus states, reduced-motion tests, Core Web Vitals checks, and optimization of images, fonts, route bundles, and rendering.

## Release blockers

Do not release with cross-user data access, critical/high exploitable vulnerabilities, incorrect financial calculations, duplicate issued document numbers, unauthorized state changes, wrong-user private file access, silent alteration/loss of issued documents, broken authentication callbacks, or missing/inaccessible legal pages.

## Exit criteria

Critical user journeys pass, security tests pass, legal pages are available, and no release-blocking defect remains.
