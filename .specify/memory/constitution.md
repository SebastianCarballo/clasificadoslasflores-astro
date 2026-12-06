<!-- Sync Impact Report
Version change: 1.0.0 → 2.0.0 (static-first delivery replaces mandatory SSR for all pages)
Modified principles: IV. Performance and Simplicity
Added sections: Static prerendering as the default for cacheable public pages.
Removed sections: Requirement to preserve server-rendering for public page delivery.
Follow-up TODOs: None.
-->

# Clasificados Las Flores Constitution

## Core Principles

### I. Local Utility First

The site MUST help residents find local businesses and services with clear paths from
search and categories to useful business details and contact. Mobile usability and
short, understandable Spanish copy are required because the directory serves local
visitors on varied devices and connection quality.

### II. Business Information Must Be Trustworthy

Business, category, plan, price, and contact details MUST come from project data or an
approved source; agents MUST NOT invent listings, testimonials, prices, or verification
claims. Sample listings MUST remain clearly identified as demonstrations. Plan
hierarchy and commercial rules MUST be preserved unless explicitly approved.

### III. Accessible and Mobile-First by Default

Pages MUST use semantic structure, meaningful labels, keyboard-visible focus, descriptive
accessible names, and responsive layouts. Color MUST NOT be the only way to communicate
meaning. Interactive controls MUST remain usable on narrow screens and with assistive
technology.

### IV. Static-First Performance and Simplicity

Public pages backed by build-time content MUST be prerendered and served as static
assets. Server execution MUST be limited to routes that need request-time behavior or
an explicitly documented response-cache requirement. The site MUST use optimized
assets and minimal client-side JavaScript. New runtime dependencies or external
services MUST be justified by user value and an evaluated simpler alternative.
Build-size and performance regressions MUST be measured rather than assumed.

### V. Secure and Predictable Interactions

User-submitted contact data MUST be validated on the server as well as in the browser.
Abuse controls and safe error handling MUST be preserved. Secrets and unnecessary
personal data MUST NOT be exposed in client code or collected for quality measurement.

## Technical Constraints

- Use Astro, TypeScript strict, and Tailwind CSS for the static site; keep required
  request-time behavior in minimal Vercel functions.
- Keep business, category, and plan content aligned with the existing schemas and types.
- Preserve local SEO, canonical metadata, structured data, sitemap, and robots behavior.
- Avoid adding production JavaScript or dependencies for capabilities already provided
  by native browser and platform features.
- Keep `DESIGN.md` as the visual source of truth and validate visual-system changes with
  `pnpm design:lint`.

## Development Workflow

- Review the applicable specification, plan, constitution, and project documentation
  before implementation.
- Keep changes focused and preserve existing business behavior.
- Validate with `pnpm check` and `pnpm smoke`; run targeted Playwright tests for
  affected user journeys and `pnpm design:lint` for visual-system changes.
- Report pre-existing failing checks separately from regressions introduced by a change.
- Document any justified exception to a MUST principle in the implementation plan.

## Governance

This constitution governs feature specifications, plans, implementation tasks, and code
changes. Amendments require a documented rationale, an incremented semantic version,
and review of affected templates and active specifications. MAJOR denotes an
incompatible governance change, MINOR a new or materially expanded principle, and PATCH
a clarification that does not change policy. Every implementation must check alignment
with the constitution and explain any approved exception. This constitution takes
precedence over conflicting project practices.

**Version**: 2.0.0 | **Ratified**: 2026-12-05 | **Last Amended**: 2026-12-05
