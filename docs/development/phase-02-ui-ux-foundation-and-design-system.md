# Phase 2 — UI/UX Foundation and Design System

**Outcome:** An accessible, responsive, consistent design system for Invoza.

## Brand identity

- Product: **Invoza**
- Tagline: **Invoicing made simple.**
- Supporting phrase: **Create. Customize. Send.**
- Personality: clear, trustworthy, modern, approachable, efficient.
- Wordmark: clean modern sans-serif with strong small-size legibility.
- App icon: distinctive receipt/document symbol with a subtle currency cue; do not copy existing brands or reference artwork.
- Keep wordmark and app icon independently usable.

## Color palette

The green-to-mint visual reference is the basis for the application palette.

| Token | Hex | Use |
|---|---|---|
| Evergreen 950 | `#0B1D17` | Primary text, dark navigation, strong emphasis |
| Evergreen 800 | `#0F3D36` | Secondary dark surfaces and headings |
| Green 700 | `#0F6B58` | Brand surfaces and selected states |
| Teal 600 | `#1CA88A` | Primary action accent, links, active indicators |
| Mint 300 | `#7FE0C7` | Subtle highlights and charts |
| Mint 100 | `#CFF5EA` | Soft backgrounds and selected surfaces |
| Warm neutral | `#F5F6F0` | Main application background |
| White | `#FFFFFF` | Cards, forms, document work surfaces |

Keep the interface mostly neutral with evergreen/teal accents. Use deeper shades for small text when contrast requires it. Do not use pale mint text on white. Keep success, warning, error, and informational colors semantically distinct.

The application palette must remain separate from each user's invoice/receipt theme.

## UX principles

- Make invoice creation the clearest primary workflow.
- Use plain language and progressive disclosure.
- Keep common actions visible and predictable.
- Show actionable field errors close to the field.
- Confirm destructive or irreversible actions.
- Design document editing primarily for desktop while supporting core creation and viewing on mobile.
- Include loading, empty, error, and success states.

## Public website design

- Build a polished, responsive marketing landing page for Invoza at `/`.
- Explain what Invoza does and who it helps.
- Show the key workflow and product benefits (create, customize, send).
- Include clear calls to action for signup and login.
- Include reusable public header and footer, with links to Privacy Policy and Terms of Use.
- Do not imply capabilities that are not yet implemented.
- Optimize for mobile, accessibility, and page performance.

## Legal page design

Create readable, accessible layouts for:
- `/privacy` — Privacy Policy.
- `/terms` — Terms of Use.

Use an effective date and version/update date. Draft content must describe the actual product data practices and be reviewed before public launch; do not invent compliance claims.

## Authentication page design

The login/signup experience must offer only:
- Email and password.
- Continue with Google.
- Continue with Facebook.

Login includes email, password, sign-in action, password recovery link, signup link, and legal links.

Signup includes email, password, account creation action, sign-in link, legal links, and acknowledgement of Privacy Policy and Terms of Use. Do not add username, phone, or profile fields. Business details are collected during onboarding.

## Motion and animation

Use **Motion for React (Motion Dev)** as the standard animation library:
- Install `motion` and import from `motion/react` in client components.
- Use CSS transitions for simple hover color/border changes.
- Use Motion for purposeful enter/exit, dialog, menu, toast, panel, and editor layout transitions.
- Prefer opacity and transform; avoid expensive layout animation where possible.
- Keep animation short and restrained; never delay critical actions or suggest a save succeeded before the server confirms it.
- Respect `prefers-reduced-motion` and preserve functionality when motion is reduced.
- Keep Next.js Server Components where possible; isolate interactive animations in client boundaries.
- Test on lower-powered mobile devices.

## Accessibility

Use semantic HTML, labels, keyboard navigation, visible focus states, sufficient contrast, accessible dialogs, and reduced-motion support. Never rely on color alone to communicate status.

## Deliverables and exit criteria

Semantic design tokens, responsive public/app shells, reusable component foundation, Motion variants/utilities, accessible landing/login/signup/legal page designs, and visual QA at desktop/tablet/mobile sizes.
