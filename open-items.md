# Open Items

**As of Dec 26, 2026.** Highest priority first. This is the only to-do list. Tick items off here.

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

Move structuralintegritypod.com to Lovable as a Visual Edge property. Build: `structural-sound-bytes.lovable.app`. Facts and reasons: [structuralintegritypod-migration.md](structuralintegritypod-migration.md). Do these in order.

**Decide**
- [x] Episode URLs: use `/episodes/<slug>`, with 301 redirects from the 6 old `/podcast/` addresses.
- [x] Audio feed: none. YouTube only until the show gets traction (Dec 24).
- [ ] Should the podcast site link to Roanoke Studio? Default is no.

**Fix before the domain moves**
- [x] Upgrade the Lovable project (published and rechecked Dec 24: homepage, /episodes, one episode).
- [x] All 6 old `/podcast/` URLs (with trailing slash) land on the right `/episodes/` page (checked Dec 26). Confirm the status is 301, and the no-slash form, after the domain moves.
- [x] `/sitemap.xml` live with 8 URLs (Dec 26).
- [ ] Add `/llms.txt`. It returns 404.
- [x] One canonical and one set of Open Graph tags per page (fixed by the upgrade).
- [x] Shared schema on every page: one script, every @id resolves (checked 8 pages, Dec 26).
- [ ] Finish the episode schema: @ids, breadcrumbs, and full VideoObject (name, description, uploadDate, duration).
- [ ] Write descriptions for the 5 episodes without one (all but Tom Hoover).
- [ ] Put transcripts in the page HTML. They load only after a click.
- [x] Episode page date matches the schema (fixed by the upgrade).
- [ ] Add a top menu: Episodes, Be a Guest, Contact.
- [ ] One H1 per episode page. There are two now.
- [ ] Host bio: "Founder of Visual Edge," not "Growth Partner at Visual Edge Advertising."
- [ ] Add Privacy, Terms and Contact links to the footer. The guest form already links to visualedge.biz/legal.
- [ ] **Fix the Be a Guest form in GHL:** no email field; the placeholders show Tim's name, a phone number and his company; one checkbox covers both terms and texts. Then test it end to end.
- [ ] Add GA4, counting page views once per route.
- [ ] Add a 1200×630 share card (current image is 1280×1280) with alt text. Optional: the compressed hero video.
- [ ] Load the homepage episode list with the page. It appears only after JavaScript runs.
- [ ] Fix the Mike Eyman quote: "our Cat" should be "RCAT."

**Move the domain (Cloudflare)**
- [ ] Back up the WordPress site and media. Keep the hosting for 30 days.
- [ ] Connect the root and `www` in Lovable, then replace only the root A record. Leave MX, SPF and the Google verification record alone.
- [ ] Check all 6 episode URLs, http, https and www, and that email still arrives.

**Connect it to the family**
- [ ] visualedge.biz: add the PodcastSeries node to `src/seo/siteNodes.ts` with `publisher` → Visual Edge.
- [ ] timmiller.net: add `publisher` → Visual Edge to its existing PodcastSeries node.
- [ ] Search Console: add the domain property, submit the sitemap, request indexing for the homepage and 6 episodes.
- [ ] Add DMARC, and turn on Google DKIM if this domain sends email.
- [ ] Write `structuralintegritypod-com.md`, and update README.md, schema-entities.md and dns-email-domains.md.

## Later

- [ ] Podcast: add an audio feed (Apple, Spotify) once the YouTube show has traction.
- [ ] Give `generate_lead` a value in GA4 (average deal value × close rate) once the $500/mo paid push starts.
- [ ] Register `videoLocation` as a custom dimension in Roanoke's GA4 property.
- [ ] Add Google Tag Manager only when Meta or LinkedIn pixels are added.
- [ ] If the field report price moves to $7,500: update both sites the same day, and consider raising the ICP to $10M+.
- [ ] Optional: a GHL branded link domain for SMS links if Roanoke texts start including links.

## Done (Dec 7–22)

Schema unified across all three sites · Roanoke ↔ Visual Edge parent/child on every page · timmiller.net uses the headshot and links Roanoke · Organization sameAs trimmed to LinkedIn · sitemaps submitted for all three · 7 missing pages requested · Roanoke GHL branded domain `link.roanokestudio.com` · lead, booking and reschedule tests passed · A2P verified · Roanoke email moved to Google Workspace (MX, SPF, DKIM, DMARC) · new VE share card and homepage description · weeklyfieldreports.com and roanoke.studio redirects · AI licensing VideoObject live · podcast hero video compressed (17 MB → 1.5 MB) · VE GA4 double-counted page views fixed (`send_page_view: false`, route tracker only) · Search Console video schema alerts fixed on visualedge.biz and roanokestudio.com, live Dec 22 (full timestamps, durations, hero description, author and client roles) · view guarantee removed from visualedge.biz and roanokestudio.com, filming schedule set to two visits a month, new homepage message, `/lets-talk`, `/thank-you` and `/schedule` live, `/book` redirected, v3 share card, all verified Dec 22.
