# structuralintegritypod.com

**Role:** The Structural Integrity Podcast, hosted by Tim Miller. A show published by Visual Edge, not a division.
**Platform:** Lovable (`structural-sound-bytes.lovable.app`) · live since Dec 28, 2026 · **Last verified:** Dec 28, 2026

## Pages

| URL | Notes |
|---|---|
| `/` | Homepage |
| `/episodes` | All episodes |
| `/episodes/<slug>` | 6 episodes, stored in the Lovable Cloud `episodes` table |
| `/podcast/<old-slug>` | Redirects from WordPress. Map: [structuralintegritypod-migration.md](structuralintegritypod-migration.md) |
| `/sitemap.xml` | 8 URLs, built from the episodes table |
| `/llms.txt` | Plain-text summary for AI tools, built from the episodes table |

- YouTube only (@StructuralIntegrityPod). No audio feed.
- Guest form: GHL `21nD1KK0K96rt1WVcRZW`, loads from link.visualedge.biz.
- Privacy and Terms link to visualedge.biz/legal.
- No link to Roanoke Studio.

## Schema

One JSON-LD script per page with PodcastSeries (`#podcast`), WebSite (`#website`), Visual Edge and Tim. Episode pages add PodcastEpisode (`#episode`), VideoObject (`#video-<YouTube ID>`), WebPage (`#webpage`) and BreadcrumbList (`#breadcrumb`). Shared rules: [schema-entities.md](schema-entities.md).

### Adding an episode

Fill in these fields in the `episodes` table. If any is empty, the page gets no VideoObject.

- `description`: one or two sentences, about 150 characters
- `video_uploaded_at`: YouTube's upload time with its offset, e.g. `2026-03-29T13:15:00-07:00`
- `video_duration`: e.g. `PT28M35S`

## Social share

- `/` and `/episodes`: `/images/si-podcast-og-v1.jpg`, 1200×630, baseline JPEG, no hidden thumbnail.
- Episode pages: their YouTube thumbnails.
- Alt text: "Tim Miller interviewing a guest on hay bales inside a steel barn for the Structural Integrity Podcast."

## Tracking

| Item | Value |
|---|---|
| Tag Manager | `GTM-598F7L7B` |
| GA4 | `G-ENESPQTYEM`, loaded by Tag Manager. Enhanced measurement counts page changes, so don't add a separate route tracker or page views double-count |
| Search Console | Domain property, linked to GA4 |

DNS: [dns-email-domains.md](dns-email-domains.md).
