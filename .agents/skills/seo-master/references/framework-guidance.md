# Framework implementation guidance

Always verify installed versions and project conventions first. These are patterns, not mandates.

## Next.js
- Prefer the Metadata API (`metadata` / `generateMetadata`) appropriate to the installed version and router.
- Use `metadataBase` deliberately; avoid malformed canonical URLs.
- Generate sitemap and robots through supported route conventions where appropriate.
- Ensure dynamic metadata uses reliable server-side data and handles missing entities.
- Avoid duplicate metadata from nested layouts.
- Verify rendered HTML and build output for representative routes.

## React / SPA
- Determine whether the app is client-rendered, server-rendered, or prerendered.
- Prefer SSR/SSG/prerendering for important public landing pages when architecture permits.
- Use the existing head-management solution; do not add another library unnecessarily.
- Confirm metadata is present in initial HTML or reliable prerender output, not only after fragile client-side execution.
- Make navigation links actual anchors with valid hrefs.

## Vue / Nuxt
- In Nuxt, use the installed version's `useSeoMeta`, `useHead`, route rules, and sitemap conventions.
- In Vue SPA, assess prerendering/SSR for search-critical routes and verify initial HTML.
- Avoid duplicate head entries across layouts and pages.

## Svelte / SvelteKit
- Use route `load` data and `<svelte:head>` according to installed version.
- Generate metadata from validated route data; handle missing pages with correct status.
- Verify server-rendered output.

## Angular
- Inspect SSR/hydration setup and the installed Angular version.
- Use `Title` and `Meta` services or the project's existing abstraction.
- For important public pages, assess SSR/prerendering; ensure canonical and structured data are included in server output.
- Avoid changing routing/render strategy as an unapproved broad migration.

## Astro
- Prefer static/server-rendered HTML for content pages.
- Use shared layouts for consistent metadata and canonical handling.
- Generate sitemap from actual public routes and exclude drafts/private paths.

## WordPress
- Detect active SEO plugins and theme metadata handling before changing anything.
- Avoid duplicate title/schema/sitemap output from multiple plugins.
- Prefer hooks, child themes, or site-specific plugins over editing vendor/core files.
- Back up before database or production changes; ask before executing them.
- Check permalink and canonical behavior before URL changes.

## Shopify
- Work within theme sections/templates and platform URL conventions.
- Do not alter canonical behavior or product URL structure casually.
- Use product data already maintained in Shopify; do not hardcode price/availability.
- Coordinate theme JSON-LD with app-generated schema to prevent duplicates.

## Static HTML / other stacks
- Use semantic HTML and one authoritative source for head metadata.
- Ensure absolute canonical URLs use the production origin, not localhost/staging.
- Generate sitemap from the canonical public URL inventory.
- Validate every template and representative route.

## Universal rules
- Never guess production domain, locale, business facts, or route inventory.
- Keep staging/noindex controls separate from production.
- Do not place private API keys or credentials in source, metadata, or reports.
