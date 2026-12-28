# Phase 4 — Authentication and Account Management

**Outcome:** Simple, secure account access using only email/password, Google, and Facebook sign-in.

## Supported authentication methods

The login and signup experience must offer only:

1. Email and password.
2. Continue with Google.
3. Continue with Facebook.

Do not add username login, phone-number login, magic links, passkeys, or other providers unless explicitly approved in a later product decision.

## Login page

- Email field.
- Password field with show/hide control.
- Sign in button.
- Continue with Google button.
- Continue with Facebook button.
- Link to create an account.
- Link to password recovery.
- Links to Privacy Policy and Terms of Use.
- Clear validation and authentication error states.

## Signup page

- Email field.
- Password field.
- Create account button.
- Continue with Google button.
- Continue with Facebook button.
- Link to sign in.
- Required acknowledgement that links to Privacy Policy and Terms of Use.
- Explain email verification where enabled.
- Do not require a confirm-password field unless usability testing or security requirements justify it.

No name, username, phone number, or other profile fields are required at signup. Ask for business details during business onboarding instead.

## Supabase Auth implementation

- Use Supabase Auth for email/password and OAuth.
- Configure Google and Facebook OAuth credentials in Supabase and provider consoles.
- Register exact callback URLs for local, preview, and production environments.
- Validate OAuth callback state and use secure redirect allowlists.
- Use secure session handling appropriate to Next.js App Router.
- Implement email verification and password recovery.
- Provide clear messages for duplicate email, invalid credentials, expired verification link, and provider cancellation.
- Ensure account linking behavior is deliberate and does not enable account takeover.
- Ensure logout invalidates the session appropriately.

## Security requirements

- Never log passwords, tokens, provider secrets, or full authentication payloads.
- Keep OAuth client secrets server-side/provider-side only.
- Apply rate limits and anti-abuse controls.
- Use generic responses where detailed account existence disclosure could create enumeration risk; still provide understandable guidance in the UI.
- Require server-side authorization for all protected routes and data operations.

## Testing and exit criteria

Test email/password success and failures, duplicate email, verification, password recovery, Google OAuth, Facebook OAuth, callback errors, provider cancellation, session refresh/expiry, logout, and protected-route access. Only the three agreed methods must be exposed to users.
