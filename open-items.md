# Open Items

**As of Dec 22, 2026.** Highest priority first. This is the only to-do list. Tick items off here.

## Now

- [ ] **Click Validate Fix in Search Console** (Videos report). visualedge.biz: missing `description`, missing `url` in `author`. roanokestudio.com: both `uploadDate` issues. The fixes are live and verified Dec 22.
- [ ] Optional: request indexing for `visualedge.biz/`, `roanokestudio.com/studio` and `roanokestudio.com/podcast-production` so Google sees the fixes sooner.
- [ ] **Request indexing for `visualedge.biz/ai-data-licensing`** in Search Console → URL Inspection. The page and its VideoObject are live, but Google hasn't found the page yet.
- [ ] **Rename the AI licensing video on Vimeo** from "Get Paid for Your Company Records_720p" to "Get Paid for Your Company's Records: AI Data Licensing Explained" (matches the schema), and add the description and tags.
- [ ] **Close ImprovMX**, or remove roanokestudio.com from it. Nothing points there anymore.

## Search

- [ ] **visualedge.biz service pages** (video marketing, recruitment, safety): still "Discovered, currently not indexed." Re-requested Dec 14. Speed it up by linking each page from a LinkedIn post or blog post when its field report goes live.
- [ ] **roanokestudio.com/field-report-videos**: "Unknown to Google" despite being in the sitemap. Re-requested Dec 14.
- [ ] Recheck Search Console around Dec 21–28.

## Social share images

- [ ] **LinkedIn still shows a 160px card for visualedge.biz.** The live `og-image-v2.jpg` is clean, so LinkedIn is reusing its old copy. Test: inspect `visualedge.biz/services/construction-safety-video` in LinkedIn's Post Inspector. If that shows full-size, the homepage clears on its own within about 7 days.
- [ ] **Re-export the Roanoke card** with Save for Web (Metadata None, Progressive off) → `og-image-v2.jpg`, upload it, point og:image at it, then rescrape in Facebook and LinkedIn.
- [ ] **Re-export the timmiller.net card** the same way → `og/timmiller-og-v2.jpg`, and add `og:image:alt`: "Tim Miller, founder of Visual Edge, filming on a DFW jobsite in a hi-vis vest."

## Entity and social

- [ ] **Rebuild the Visual Edge Facebook page.** Follow [visualedge-facebook-page.md](visualedge-facebook-page.md), then add it to the Organization `sameAs` on visualedge.biz and roanokestudio.com.
- [ ] Optional: add the AI licensing line to timmiller.net (prompt in [timmiller-net.md](timmiller-net.md)).

## Podcast site

- [ ] **Move structuralintegritypod.com to Lovable.** See [structuralintegritypod-migration.md](structuralintegritypod-migration.md).

## Later

- [ ] Give `generate_lead` a value in GA4 (average deal value × close rate) once the $500/mo paid push starts.
- [ ] Register `videoLocation` as a custom dimension in Roanoke's GA4 property.
- [ ] Add Google Tag Manager only when Meta or LinkedIn pixels are added.
- [ ] If the field report price moves to $7,500: update both sites the same day, and consider raising the ICP to $10M+.
- [ ] Optional: a GHL branded link domain for SMS links if Roanoke texts start including links.

## Done (Dec 7–22)

Schema unified across all three sites · Roanoke ↔ Visual Edge parent/child on every page · timmiller.net uses the headshot and links Roanoke · Organization sameAs trimmed to LinkedIn · sitemaps submitted for all three · 7 missing pages requested · Roanoke GHL branded domain `link.roanokestudio.com` · lead, booking and reschedule tests passed · A2P verified · Roanoke email moved to Google Workspace (MX, SPF, DKIM, DMARC) · new VE share card and homepage description · weeklyfieldreports.com and roanoke.studio redirects · AI licensing VideoObject live · podcast hero video compressed (17 MB → 1.5 MB) · VE GA4 double-counted page views fixed (`send_page_view: false`, route tracker only) · Search Console video schema alerts fixed on visualedge.biz and roanokestudio.com, live Dec 22 (full timestamps, durations, hero description, author and client roles).
