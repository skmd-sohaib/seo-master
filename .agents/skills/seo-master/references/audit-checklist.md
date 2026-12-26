# SEO audit checklist

Use what applies; record N/A with a reason. Audit representative templates and important URLs, not just the homepage.

## Discovery and crawling
- `robots.txt` is reachable and does not unintentionally block important resources or routes.
- XML sitemap(s) contain canonical, indexable, successful URLs only; include accurate `lastmod` only when meaningful.
- Internal links use crawlable anchors with descriptive, natural text.
- Important pages are reachable through internal links; identify orphan pages when crawl data exists.
- Navigation, pagination, facets, filters, and infinite scroll expose useful crawl paths without creating crawl traps.
- Redirect chains/loops are absent; redirects use appropriate status codes.
- 404/410 behavior is correct; soft 404 patterns are reviewed.
- Canonical URLs are absolute, consistent, self-referential where appropriate, and point to the preferred indexable URL.
- HTTP/HTTPS, host variants, trailing slash, casing, and parameter behavior are consistent.
- Private, staging, account, search-results, and duplicate utility pages are handled intentionally.

## Indexability and rendering
- Important pages return successful status codes and are not accidentally `noindex`.
- Robots directives and `X-Robots-Tag` are intentional.
- Canonical and robots metadata are present in rendered HTML where expected.
- Primary content, links, and metadata are available in rendered output.
- JavaScript-dependent navigation/content has a robust crawlable fallback where needed.
- Hydration/render errors do not remove key content.
- Language/region variants have coherent canonical and hreflang relationships.

## On-page
- Unique, descriptive title per indexable page.
- Useful meta description; do not treat it as a guaranteed ranking factor.
- One clear primary page heading; heading hierarchy is logical, not mechanically forced.
- Main content satisfies the page's search intent and is easy to scan.
- Descriptive URLs; avoid unnecessary URL changes.
- Images have useful alt text when informative; decorative images use empty alt.
- Links have descriptive context; avoid generic repeated anchors where clarity suffers.
- Dates, authors, product facts, and claims are accurate.
- Duplicate, thin, outdated, or cannibalizing pages are assessed before merging/removing.

## Content quality and intent
- Page offers first-hand usefulness, clear expertise where relevant, and original value.
- Content is accurate, current where needed, and transparently attributed.
- Search intent is identified (informational, navigational, commercial investigation, transactional, local).
- Topic coverage is natural and complete; avoid keyword stuffing and artificial density targets.
- Claims involving health, finance, law, safety, or other high-stakes topics receive appropriate expert review.
- No scaled, repetitive, or doorway content produced solely for search traffic.

## Structured data
- JSON-LD matches visible page content and the correct page/entity type.
- Required/recommended properties follow current Schema.org and search feature documentation.
- No fabricated reviews, aggregate ratings, prices, availability, authors, dates, or credentials.
- Structured data is syntactically valid and has no contradictory duplicate entities.
- Eligibility is not promised; validate with appropriate tools where available.

## Images and media
- Correct dimensions and responsive variants are served.
- Modern formats/compression/lazy loading are used appropriately.
- Above-the-fold/LCP images are not unintentionally lazy-loaded.
- Width/height or aspect ratio prevents layout shifts.
- Alt text communicates image meaning, not keyword lists.
- Video content has useful titles/descriptions and discoverability metadata when applicable.

## Performance and page experience
- Measure LCP, INP, and CLS using field data when available; lab tests are diagnostic, not field proof.
- Identify render-blocking resources, oversized JS/CSS, fonts, and images.
- Avoid unnecessary third-party scripts.
- Ensure mobile usability, readable text, stable layout, and accessible interactions.
- Do not claim a passing Core Web Vitals assessment from a single Lighthouse run.

## Local SEO
- Business name, address, phone, hours, service area, and categories are accurate and consistent where relevant.
- Location pages are genuinely useful and distinct; no city-name doorway templates.
- LocalBusiness subtype and properties are truthful and visible.
- Do not fabricate proximity, reviews, service areas, or local presence.
- Business Profile actions require owner authorization; do not make changes automatically.

## Ecommerce
- Product and variant URLs/canonicals are intentional.
- Product name, description, image, price, currency, availability, and identifiers match visible/current data.
- Category pages offer useful navigation and unique value.
- Faceted navigation is controlled without blocking useful discovery.
- Breadcrumbs and product relationships are coherent.
- Out-of-stock/discontinued handling reflects actual business policy.
- Merchant feeds and free listing requirements are separate from on-page implementation.

## International
- Each localized page has correct language/region targeting.
- hreflang values are valid, reciprocal, and self-referencing as appropriate.
- Canonicals do not collapse distinct localized pages incorrectly.
- Language switchers link to equivalent content where available.
- Do not machine-generate low-quality translations.

## Measurement
- Search Console property and analytics configuration are not assumed.
- Separate impressions, clicks, CTR, average position, conversions, and revenue.
- Compare equivalent date ranges and account for seasonality, migrations, and tracking changes.
- Annotate deployments and major SEO changes.
