# structuralintegritypod.com: WordPress → Lovable

**Status:** Planned · **Assessed:** Dec 7, 2026

## Current site

| Item | Finding |
|---|---|
| Platform | WordPress + Elementor |
| Pages | Homepage + 6 episode pages (`podcast` post type) |
| Junk in the sitemap | `/sample-page/` and `/hello-world/` (WordPress defaults). **Don't rebuild these.** |
| Podcast RSS | **Not served by WordPress.** `/feed/podcast/` returns 404. Confirm where Apple and Spotify pull the feed from before changing DNS. |
| YouTube | @StructuralIntegrityPod |
| Linked from | timmiller.net (PodcastSeries schema and link), visualedge.biz footer |

### Episode URLs (keep these exact paths)

```
/podcast/the-computer-said-it-was-fine-it-wasnt-civil-engineering-reality/
/podcast/the-cios-blueprint-for-private-equity-and-real-estate-development/
/podcast/high-tech-leak-detection-the-power-of-aerial-thermal-roofing-inspections/
/podcast/building-a-foundation-construction-culture-and-the-value-of-time/
/podcast/the-5-year-assumption-method-real-estate-investing-and-va-loan-strategies-with-andrew/
/podcast/roofing-integrity-and-business-growth/
```

Matching the paths, including the trailing slash, means no redirects are needed and no search history is lost.

## Plan

1. **Confirm the feed host:** Spotify for Creators, another host, or YouTube only. Write it down here.
2. **Pull the content:** episode titles, descriptions, guest names, YouTube IDs and show notes from the six pages.
3. **Build in Lovable** on the temporary URL:
   - Homepage: show intro, hero video, latest episodes, subscribe links, a "Be a guest" call to action
   - `/podcast/<slug>/` for each episode: embedded YouTube video, summary, guest, key points, transcript or FAQ
   - `/about` (host: Tim Miller), `/guest`, and a legal page if a form collects data
4. **Schema:**
   - `PodcastSeries` with `@id` `https://structuralintegritypod.com/#series`, author/host → `https://visualedge.biz/#tim-miller` (the same Person @id)
   - Each episode: `PodcastEpisode` + `VideoObject`, `partOfSeries` → `#series`
   - Include a Person stub for Tim (same @id) so references resolve on every page
   - Visual Edge as `publisher` or `productionCompany` (one link, not a brand merge)
5. **Hero video:** use the compressed files (below) with a poster image and autoplay muted loop.
6. **Before switching DNS:** compare the old and new sitemaps, check all 6 URLs resolve, and set up GA4 and the OG image (Save for Web export).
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

- [ ] Where is the RSS feed hosted?
- [ ] Is a guest application form wanted, and if so, does it go through GHL?
- [ ] Is each episode's page also its Day 2 blog post (Field Report System workflow)?
