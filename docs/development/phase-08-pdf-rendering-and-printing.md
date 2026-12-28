# Phase 8 — PDF Rendering and Printing

**Outcome:** Reliable downloadable and printable documents.

## Tasks

- Evaluate server-side PDF rendering options compatible with Vercel runtime constraints.
- Build PDF generation from the same template renderer used by preview.
- Support page size, margins, page breaks, long descriptions, and multi-page documents.
- Provide a browser print fallback if server-side rendering constraints require it.
- Ensure generated PDFs contain the same immutable document snapshot as the issued record.
- Define private storage/retention rules if PDFs are persisted.
- Test generated files across common PDF viewers and printer settings.

## Security and reliability

- Prevent SSRF: do not accept arbitrary URLs for assets rendered by the server.
- Sanitize document text and validate image uploads.
- Avoid leaking one user's generated PDF to another.
- Test memory, execution time, concurrency, and file-size limits on Vercel.
- Do not report export success before the file is generated and accessible.

## Exit criteria

Documents export and print consistently, with correct content, totals, layout, and access controls.
