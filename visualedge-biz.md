# visualedge.biz

**Role:** The company site. Strategy, the Field Report System and services.
**Legal entity:** Visual Edge Advertising, LLC · founded 2001 · veteran-owned
**Platform:** Lovable · **Last verified:** Dec 16, 2026

## Business details (NAP)

| Field | Value |
|---|---|
| Location | Roanoke, TX (city only, no street address) |
| Phone | +1-817-242-4595 |
| Email | info@visualedge.biz |
| Booking | https://visualedge.biz/book |
| ICP | DFW construction and industrial firms, $5M+ revenue |

## Pages (sitemap, 12 URLs)

| URL | Indexed? (as of Dec 14) | Notes |
|---|---|---|
| `/` | ✅ | Hero: "One shoot. Get found. Hire crews." |
| `/field-report-system` | ✅ | Main offer page. Target for weeklyfieldreports.com |
| `/field-reports` | ✅ | CollectionPage |
| `/field-reports/who-owns-your-construction-company-website` | ✅ | "Playbook" article |
| `/services/podcast-production` | ✅ | Links "meet at a local studio" → roanokestudio.com/studio |
| `/services/construction-video-marketing` | ⏳ Discovered, not crawled | Re-requested Dec 14 |
| `/services/construction-recruitment-video` | ⏳ Discovered, not crawled | Re-requested Dec 14 |
| `/services/construction-safety-video` | ⏳ Discovered, not crawled | Re-requested Dec 14 |
| `/audit` | ✅ | Free Digital Plumbing Audit |
| `/ai-data-licensing` | ⏳ New, not yet indexed | Linked from the nav dropdown. VideoObject live Dec 16. Request indexing in Search Console. |
| `/book` | ⏳ | GHL calendar embed |
| `/legal` | ⏳ | Terms, SMS terms and privacy |

Not in the sitemap and noindexed on purpose: the one-pager and the pricing sheet (sales collateral).

## Schema

- **Shared nodes live in one file: `src/seo/siteNodes.ts`.** WebSite, Organization, Person and the Roanoke stub render on every page from this file.
- Each page: exactly one JSON-LD script, with its own WebPage (`<url>#webpage`), BreadcrumbList (`<url>#breadcrumb`) and its Service, FAQPage and VideoObject nodes as needed.
- VideoObject @ids follow `<page URL>#video-<YouTube or Vimeo ID>`.
- Homepage client videos use the role rules in [schema-entities.md](schema-entities.md#videoobject-pattern). `#video-vjczf7sWIJI` (Post-Tension Myth) was made for StabilTech and mentions Azul Custom Homes (azulcustomhomes.com), which has the same owner.
- Video schema verified live Dec 22, 2026.
- Homepage hero video: `https://visualedge.biz/#hero-video` (Vimeo).
- `/ai-data-licensing` video: `#video-1254356093` (Vimeo 1254356093, 1:54, uploaded Dec 10, 2026).
- Organization `sameAs` = **LinkedIn company page only.** Add Facebook after the page is rebuilt (see [visualedge-facebook-page.md](visualedge-facebook-page.md)).
- Shared entity rules: [schema-entities.md](schema-entities.md).

## Social share (Open Graph)

| Item | Value |
|---|---|
| Default image | `https://visualedge.biz/og-image-v2.jpg`. Jobsite card, 1200×630, baseline JPEG, no metadata |
| Alt text | "One shoot. Get found. Hire crews. The Field Report System for DFW construction and industrial firms, by Visual Edge." |
| Homepage description | "One shoot. Get found. Hire crews. The Field Report System films your best work on the jobsite so DFW construction and industrial firms get found and hire faster." |
| Facebook | Rescraped Dec 7. Shows the new card. |
| LinkedIn | ⚠️ Still showing a 160px image (old saved copy). See open items. |

## Search Console (domain property `sc-domain:visualedge.biz`)

- Sitemap submitted Dec 7: `https://visualedge.biz/sitemap.xml`, read successfully.
- Dec 14: 7 pages indexed (up from 4). 120 impressions since Nov 24, 0 clicks, average position 33.6. Top queries: "visual edge," "field reporting," "architect field report," "video production podcast."
- The "not indexed" list also includes GHL widgets (link.visualedge.biz), old subdomains (book., app., missdallas.) and http/www redirects. Those are expected; ignore them.

## Related domains and subdomains

| Host | What it is |
|---|---|
| `link.visualedge.biz` | GHL **agency** branded domain (forms and booking widgets) |
| `book.visualedge.biz`, `app.visualedge.biz`, `missdallas.visualedge.biz` | Legacy GHL subdomains. Not part of the site |
| `weeklyfieldreports.com` | 301 → `/field-report-system?src=wfr` (Cloudflare) |

## Tracking conventions

- Query tag `?src=` for internal and partner links: `?src=roanoke`, `?src=bio`, `?src=wfr`, `?src=fb`.
- Full UTMs for social profile links: `?utm_source=facebook&utm_medium=social&utm_campaign=profile`.
- **GA4 page views (`G-DB0RCYW0FV`):** the in-app route tracker is the only source of `page_view` (once on first load, once per route change). The Google tag in `index.html` is set to `send_page_view: false`, and Enhanced measurement → "Page changes based on browser history events" is off. Don't turn either back on, or page views double-count. Fixed Dec 16; GA4 traffic before Dec 16 is inflated.
