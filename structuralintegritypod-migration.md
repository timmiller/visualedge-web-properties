# structuralintegritypod.com: WordPress → Lovable

**Status:** Done, live Dec 28, 2026. Current facts are in [structuralintegritypod-com.md](structuralintegritypod-com.md).

The to-do list is in [open-items.md](open-items.md#podcast-site). This file holds the facts.

## Current site

| Item | Finding |
|---|---|
| Platform | WordPress + Elementor |
| Pages | Homepage + 6 episode pages (`podcast` post type) |
| Junk in the sitemap | `/sample-page/` and `/hello-world/` (WordPress defaults). **Don't rebuild these.** |
| Podcast RSS | **Not served by WordPress.** `/feed/podcast/` returns 404. There is no audio feed: the show is YouTube only (confirmed Dec 24), so the DNS move can't break one. |
| YouTube | @StructuralIntegrityPod |
| Linked from | timmiller.net (PodcastSeries schema and link), visualedge.biz footer |

### Old episode URLs (redirect these)

```
/podcast/the-computer-said-it-was-fine-it-wasnt-civil-engineering-reality/
/podcast/the-cios-blueprint-for-private-equity-and-real-estate-development/
/podcast/high-tech-leak-detection-the-power-of-aerial-thermal-roofing-inspections/
/podcast/building-a-foundation-construction-culture-and-the-value-of-time/
/podcast/the-5-year-assumption-method-real-estate-investing-and-va-loan-strategies-with-andrew/
/podcast/roofing-integrity-and-business-growth/
```

Decided Dec 24: the new site uses `/episodes/<slug>`. Each old path gets a 301 to its match in the table below. The new site strips trailing slashes, so redirects must handle both forms.

## New build (checked Dec 24, 2026)

`https://structural-sound-bytes.lovable.app` · upgraded and republished Dec 24 · episodes stored in the Lovable Cloud database (`episodes` table) · routes: `/`, `/episodes`, `/episodes/:slug`

| Old path under `/podcast/` | New path under `/episodes/` | YouTube ID |
|---|---|---|
| `the-computer-said-it-was-fine-it-wasnt-civil-engineering-reality` | `computer-said-it-was-fine-civil-engineering-reality` | K0v-z41t75Q |
| `the-cios-blueprint-for-private-equity-and-real-estate-development` | `cio-private-equity-real-estate-development` | 6vRf1kwZlP4 |
| `high-tech-leak-detection-the-power-of-aerial-thermal-roofing-inspections` | `commercial-roofing-thermal-drone-inspections-cole-miller` | wCN-6Fqr08Q |
| `building-a-foundation-construction-culture-and-the-value-of-time` | `david-abbott-structural-integrity-construction-relationships` | 9oBrqMxdx0s |
| `the-5-year-assumption-method-real-estate-investing-and-va-loan-strategies-with-andrew` | `5-year-assumption-method-real-estate-investing-va-loan-strategies` | XR3kwVkIgQw |
| `roofing-integrity-and-business-growth` | `roofing-integrity-business-growth` | jxQkClNe3eI |

Guest form (GHL, link.visualedge.biz): new build `21nD1KK0K96rt1WVcRZW`. The WordPress Contact link uses `4yrPOLzHqIrsgqPVlD9q`.

### DNS before the move (Cloudflare nameservers)

| Type | Host | Value |
|---|---|---|
| A | `@` | 209.87.149.103 (WordPress; use this to roll back) |
| MX | `@` | Google: aspmx.l.google.com (1), alt1 and alt2 (5), alt3 and alt4 (10) |
| TXT | `@` | `v=spf1 include:_spf.google.com ~all` |
| TXT | `@` | google-site-verification=QND8JIPX92RXhaXUhd9DwW_n4f6LfbA4JOd7M12yTx8 |

No record exists for `www`, `_dmarc` or `google._domainkey`.

## Plan

1. ~~Confirm the feed host~~ Done: YouTube only, no RSS feed.
2. **Pull the content:** episode titles, descriptions, guest names, YouTube IDs and show notes from the six pages.
3. **Build in Lovable** on the temporary URL:
   - Homepage: show intro, hero video, latest episodes, subscribe links, a "Be a guest" call to action
   - `/episodes/<slug>` for each episode: embedded YouTube video, summary, guest, key points, transcript or FAQ
   - `/about` (host: Tim Miller), `/guest`, and a legal page if a form collects data
4. **Schema:**
   - `PodcastSeries` with `@id` `https://structuralintegritypod.com/#podcast` (already live on timmiller.net), author/host → `https://visualedge.biz/#tim-miller` (the same Person @id)
   - Each episode: `PodcastEpisode` + `VideoObject`, `partOfSeries` → `#podcast`
   - Include a Person stub for Tim (same @id) so references resolve on every page
   - Visual Edge as `publisher` (one link, not a brand merge). **Not `subOrganization`:** the podcast is a show, not a company
5. **Hero video:** use the compressed files (below) with a poster image and autoplay muted loop.
6. **Before switching DNS:** compare the old and new sitemaps, check all 6 old URLs redirect in one step, and set up GA4 and the OG image (Save for Web export).
7. **Switch DNS** to Lovable. Keep any email records as they are.
8. **After:** submit `sitemap.xml` in Search Console, request indexing for the homepage and all 6 episodes, and update the podcast's site link on timmiller.net if it changed.

## Hero video (ready)

| File | Size | Use |
|---|---|---|
| `pod-hero-720.mp4` | 1.5 MB | Desktop, 1280×720, 30 fps, no audio |
| `pod-hero-540.mp4` | 0.7 MB | Mobile, 960×540 |
| `pod-hero-poster.jpg` | 100 KB | Poster frame |

The first black frame is trimmed so the loop is seamless.

```
Change nothing else.

Replace the hero video with the uploaded files:
- Desktop (min-width 768px): /pod-hero-720.mp4
- Mobile (under 768px): /pod-hero-540.mp4
- Poster: /pod-hero-poster.jpg

Use <video autoplay muted loop playsinline preload="metadata" poster="/pod-hero-poster.jpg">, pick the source by screen width, and keep the existing overlay, text and layout. Add aria-hidden="true" since the video is decorative.
```

## Open questions

- [x] Where is the RSS feed hosted? Nowhere. YouTube only.
- [ ] Is a guest application form wanted, and if so, does it go through GHL?
- [ ] Is each episode's page also its Day 2 blog post (Field Report System workflow)?
