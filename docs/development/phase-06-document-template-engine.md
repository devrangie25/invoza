# Phase 6 — Document Template Engine

**Outcome:** A reusable renderer for professional invoice and receipt templates.

## Tasks

- Define a versioned template schema.
- Build a rendering contract that separates document data, template layout, and style configuration.
- Build a small set of polished templates with consistent layout rules.
- Support standard page sizes and print-safe margins.
- Provide professional neutral defaults and configurable document colors.
- Keep application interface tokens separate from document theme settings.
- Keep template rendering deterministic across browser preview and PDF output.
- Validate template IDs and configuration against an allowlist.

## Security

- No arbitrary HTML, executable template expressions, or user-supplied scripts.
- Strictly validate configuration.
- Avoid untrusted remote assets in server-side rendering.
- Ensure templates cannot access other users' data.

## Exit criteria

A template can render valid document data consistently in preview and export, with safe customization boundaries.
