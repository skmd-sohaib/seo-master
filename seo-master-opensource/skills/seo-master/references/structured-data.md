# Structured data rules

## Principles
- Structured data describes visible, accurate page content. It is not a mechanism to claim eligibility or force rich results.
- Prefer JSON-LD unless the project has a sound reason to use another supported format.
- Use the most specific valid Schema.org type supported by the actual content.
- Keep markup synchronized with rendered content and source-of-truth data.
- Do not invent properties or use irrelevant types to chase search features.
- Avoid duplicate/conflicting graphs from themes, plugins, apps, and custom code.

## Common mappings
- Organization / WebSite: genuine organization/site identity; use verified names, URLs, logos, and contact details.
- Article / BlogPosting: real article, headline, author, publication/modification dates, and image.
- Product: real product data. Price, currency, availability, SKU, brand, and identifiers must match the page and current catalog.
- BreadcrumbList: visible navigation hierarchy and correct item URLs.
- LocalBusiness: only a real eligible business/location with accurate visible details.
- Event: genuine event with accurate date, location, status, and offers where applicable.
- VideoObject: video actually available on the page with accurate metadata.
- Recipe: genuine recipe content and accurate ingredients/instructions.
- JobPosting: genuine open role; remove/update when no longer valid.
- FAQPage / HowTo: do not add solely for rich results; check current Google feature eligibility and use only when content and policy genuinely qualify.

## Validation
- Parse JSON-LD as JSON.
- Check required fields and types against current official documentation.
- Check URLs, dates, currencies, and enumerated values.
- Test representative pages with Schema.org Validator and Google's Rich Results Test when available.
- Report warnings separately from errors. Valid syntax does not guarantee rich-result display.
