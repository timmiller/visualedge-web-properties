# Open Items

**As of Dec 28, 2026.** Highest priority first. This is the only to-do list. Tick items off here.

## Now

- [ ] **Click Validate Fix in Search Console** (Videos report). visualedge.biz: missing `description`, missing `url` in `author`. roanokestudio.com: both `uploadDate` issues. The fixes are live and verified Dec 22.
- [ ] Optional: request indexing for `visualedge.biz/`, `roanokestudio.com/studio` and `roanokestudio.com/podcast-production` so Google sees the fixes sooner.
- [ ] **Request indexing for `visualedge.biz/ai-data-licensing`** in Search Console → URL Inspection. The page and its VideoObject are live, but Google hasn't found the page yet.
- [ ] **Rename the AI licensing video on Vimeo** from "Get Paid for Your Company Records_720p" to "Get Paid for Your Company's Records: AI Data Licensing Explained" (matches the schema), and add the description and tags.
- [ ] **Close ImprovMX**, or remove roanokestudio.com from it. Nothing points there anymore.

## Positioning change (started Dec 22)

- [ ] **Confirm the lead form works end to end:** alert, opportunity, lead email, SMS only with consent, Target Companies saved.
- [ ] **Confirm A2P approval for the Visual Edge sub-account** before sending the follow-up text.
- [ ] **Block holidays on the booking calendar.** Dec 24, 25 and 26 showed as open on Dec 22.
- [ ] **Check the one-pager and pricing sheet** for the old view guarantee and filming schedule.
- [ ] Update the LinkedIn company About text to the new message.
- [ ] Decide on the `/lets-talk` headline. "Tell us who you want to work for" can read like a job application. Option: "Let's talk."
- [ ] **Build the subs and vendors page** (StabilTech as proof).
- [ ] Later: GC page, after one or two GC interviews are filmed. Copy is Version A in the Project doc `construction-bd-video-positioning.md`.

## Search

- [ ] **visualedge.biz service pages** (video marketing, recruitment, safety): still "Discovered, currently not indexed." Re-requested Dec 14. Speed it up by linking each page from a LinkedIn post or blog post when its field report goes live.
- [ ] **roanokestudio.com/field-report-videos**: "Unknown to Google" despite being in the sitemap. Re-requested Dec 14.
- [ ] Recheck Search Console around Dec 21–28.

## Social share images

- [ ] **Refresh the new visualedge.biz card (`og-image-v3.jpg`)** in LinkedIn Post Inspector and Facebook Sharing Debugger.
- [ ] **Re-export the Roanoke card** with Save for Web (Metadata None, Progressive off) → `og-image-v2.jpg`, upload it, point og:image at it, then rescrape in Facebook and LinkedIn.
- [ ] **Re-export the timmiller.net card** the same way → `og/timmiller-og-v2.jpg`, and add `og:image:alt`: "Tim Miller, founder of Visual Edge, filming on a DFW jobsite in a hi-vis vest."

## Entity and social

- [ ] **Rebuild the Visual Edge Facebook page.** Follow [visualedge-facebook-page.md](visualedge-facebook-page.md), then add it to the Organization `sameAs` on visualedge.biz and roanokestudio.com.
- [ ] Optional: add the AI licensing line to timmiller.net (prompt in [timmiller-net.md](timmiller-net.md)).

## Podcast site

**Live on Lovable since Dec 28, 2026.** Facts: [structuralintegritypod-com.md](structuralintegritypod-com.md). Migration history: [structuralintegritypod-migration.md](structuralintegritypod-migration.md).

**Decide**
- [x] Episode URLs: use `/episodes/<slug>`, with 301 redirects from the 6 old `/podcast/` addresses.
- [x] Audio feed: none. YouTube only until the show gets traction (Dec 24).
- [ ] Should the podcast site link to Roanoke Studio? Default is no.

**Fix before the domain moves**
- [x] Upgrade the Lovable project (published and rechecked Dec 24: homepage, /episodes, one episode).
- [x] All 6 old `/podcast/` URLs (with trailing slash) land on the right `/episodes/` page (checked Dec 26). Confirm the status is 301, and the no-slash form, after the domain moves.
- [x] `/sitemap.xml` live with 8 URLs (Dec 26).
- [x] `/llms.txt` live, built from the episodes table (verified Dec 28).
- [x] visualedge.biz `/llms.txt` rewritten to match the Dec 22 message (verified Dec 28).
- [x] roanokestudio.com `/llms.txt` live (verified Dec 28). All four sites now have one.
- [ ] Optional: in timmiller.net `/llms.txt`, change the booking link from `/book?src=bio` to `/lets-talk?src=bio`. The old link still redirects.
- [x] One canonical and one set of Open Graph tags per page (fixed by the upgrade).
- [x] Shared schema on every page: one script, every @id resolves (checked 8 pages, Dec 26).
- [x] Episode schema finished: VideoObject, WebPage and breadcrumbs, verified on all 6 pages (Dec 28).
- [x] Episode descriptions written; spot-checked live on 2 of 5 (Dec 28).
- [x] Transcripts are in the page HTML.
- [x] Episode page date matches the schema (fixed by the upgrade).
- [x] Top menu: Episodes, Be a Guest, Contact.
- [x] One H1 per episode page.
- [x] Host bio says Founder.
- [x] Footer links: Privacy, Terms, Contact.
- [x] Be a Guest form: fields, separate text consent and test submission done (per Tim, Dec 28).
- [x] GA4 live through Tag Manager (verified Dec 28).
- [ ] Deferred by Tim Dec 28: track guest form submissions as a GA4 `generate_lead` event. The form is in an iframe, so GA4 can't see it submit. Likely fix: a thank-you page.
- [x] Share card `/images/si-podcast-og-v1.jpg` live with alt text on `/` and `/episodes` (Dec 28).
- [x] LinkedIn Post Inspector picks up the new card, title and full-width layout (Dec 28).
- [ ] Paste the homepage link into a LinkedIn draft and check the image is sharp. If it is, drop the Roanoke and timmiller.net re-exports under "Social share images."
- [ ] Run the homepage through Facebook Sharing Debugger.
- [ ] Optional: the compressed hero video.
- [x] Homepage episode list.
- [x] Mike Eyman quote (RCAT) and Cole Miller (guest, not host) corrected.

**Move the domain (Cloudflare)**
- [ ] Confirm the WordPress backup exists. Cancel that hosting no earlier than Jan 27, 2027.
- [x] Root and `www` connected; email records untouched (Dec 28).
- [x] http, www and all 6 old URLs land on the right https pages (Dec 28).
- [ ] Send a test email to this domain, if it's used for email.

**Connect it to the family**
- [x] visualedge.biz: PodcastSeries node with `publisher` → Visual Edge (verified Dec 28).
- [x] timmiller.net: `publisher` → Visual Edge on PodcastSeries (verified Dec 28).
- [x] Search Console property set up and linked to GA4 (per Tim, Dec 28).
- [ ] Search Console: confirm the sitemap is submitted, and request indexing for the homepage and 6 episodes.
- [ ] Add DMARC, and turn on Google DKIM if this domain sends email.
- [x] Repo docs updated.

## Later

- [ ] Podcast: add an audio feed (Apple, Spotify) once the YouTube show has traction.
- [ ] Give `generate_lead` a value in GA4 (average deal value × close rate) once the $500/mo paid push starts.
- [ ] Register `videoLocation` as a custom dimension in Roanoke's GA4 property.
- [ ] Add Google Tag Manager only when Meta or LinkedIn pixels are added.
- [ ] If the field report price moves to $7,500: update both sites the same day, and consider raising the ICP to $10M+.
- [ ] Optional: a GHL branded link domain for SMS links if Roanoke texts start including links.

## Done (Dec 7–22)

Schema unified across all three sites · Roanoke ↔ Visual Edge parent/child on every page · timmiller.net uses the headshot and links Roanoke · Organization sameAs trimmed to LinkedIn · sitemaps submitted for all three · 7 missing pages requested · Roanoke GHL branded domain `link.roanokestudio.com` · lead, booking and reschedule tests passed · A2P verified · Roanoke email moved to Google Workspace (MX, SPF, DKIM, DMARC) · new VE share card and homepage description · weeklyfieldreports.com and roanoke.studio redirects · AI licensing VideoObject live · podcast hero video compressed (17 MB → 1.5 MB) · VE GA4 double-counted page views fixed (`send_page_view: false`, route tracker only) · Search Console video schema alerts fixed on visualedge.biz and roanokestudio.com, live Dec 22 (full timestamps, durations, hero description, author and client roles) · view guarantee removed from visualedge.biz and roanokestudio.com, filming schedule set to two visits a month, new homepage message, `/lets-talk`, `/thank-you` and `/schedule` live, `/book` redirected, v3 share card, all verified Dec 22.
