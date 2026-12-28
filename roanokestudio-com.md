# roanokestudio.com

**Role:** Production division. The steel-barn podcast and video studio in Roanoke, TX, plus on-site shoots across DFW.
**Legal:** DBA of Visual Edge Advertising, LLC, with its own A2P registration
**Platform:** Lovable (temp URL `roanoke-studio-showcase.lovable.app`) · Live since Dec 4, 2026 · **Last verified:** Dec 16, 2026

## Business details (NAP)

| Field | Value |
|---|---|
| Address | 14040 Chaparral Lane, Roanoke, TX 76262 |
| Phone | (817) 993-4923 |
| Email | hello@roanokestudio.com |
| Hours | Mon–Sat 8am–6pm |
| Google Maps | CID 8320905936341346532 · https://www.google.com/maps?cid=8320905936341346532 |
| Geo | 32.983978, -97.2643459 |

## Pages (sitemap, 6 URLs)

| URL | Indexed? (as of Dec 14) |
|---|---|
| `/` | ✅ |
| `/studio` | ✅ |
| `/podcast-production` | ✅ |
| `/field-report-videos` | ⏳ "Unknown to Google," re-requested Dec 14 |
| `/contact` | ✅ |
| `/legal` | ✅ |

`/llms.txt`: plain-text summary for AI tools, live Dec 28. Update it by hand when services or studio details change. No pricing in it, on purpose.

`/thank-you` is noindexed and left out of the sitemap. `/privacy-policy` and `/sms-terms-of-service` redirect to `/legal`.

## Code locations (Lovable)

| What | File |
|---|---|
| Schema | `src/data/schema.ts` |
| Field report title and site data | `src/data/site.ts` |
| Pricing (cards and schema share the same data) | Change the page, and the schema follows |

## Schema

- One @graph per page. Every reference resolves.
- `#business` (LocalBusiness + ProfessionalService): `parentOrganization` → Visual Edge, sameAs/hasMap → Maps CID, geo, logo, priceRange, contactPoint.
- Each page adds WebPage, BreadcrumbList, and its Service, FAQPage and VideoObject nodes.
- Video schema on /studio and /podcast-production verified live Dec 22, 2026.
- Visual Edge Organization `sameAs` = LinkedIn company page only.

### Videos

| YouTube ID | Title | Channel | Uploaded | Used on |
|---|---|---|---|---|
| j9FHk92Kxt4 | Mobile Podcast Setup in an Industrial Shop \| Roanoke Studio | Tim Miller | 2026-12-04 (1:07) | /studio, /podcast-production |
| l2zwZn1edfM | Why Foundations Crack in Texas (It Starts Underground), Texas Build Lab | StabilTech Soil | 2026-04-24 (24:27) | /, /podcast-production |
| rwGZVcl9gj4 | Texas Clay vs. STX90: Stopping 15 Inches of Soil Heave (field report for StabilTech) | StabilTech Soil | 2026-02-19 (5:14) | /field-report-videos, with caption |

## Lead capture (GHL)

| Item | Value |
|---|---|
| Sub-account (location) | `kIDBmyUKuWlNBvDTy1JV` |
| Branded domain | `link.roanokestudio.com` (CNAME → `brand.ludicrous.cloud`) |
| Form | "Roanoke Studio - Book a Session (Website 2026)" · `Wp2Z7bWBuAeckiU2S4cU` · loads from link.roanokestudio.com |
| Calendar | "Roanoke Studio - 30-Min Session Call" · slug `roanoke-session-call` · embed `link.roanokestudio.com/widget/booking/SpKS5c64WpdCbKVv6pkF` · Google Meet, Mon–Fri 9–4 CT, auto-confirm |
| Redirect | Form and calendar → `/thank-you` |
| Consent tag | `sms opt-in` (added only when the consent box is checked) |
| Workflows | "Roanoke Website - New Lead", "- SMS Opt-in Confirmation", "- Session Call Booked" (re-entry and multiple opportunities on) |
| A2P | Brand BNc64529… Approved (Standard, Verified) · campaign C6F0XIX Verified, LOW_VOLUME |
| SMS rule | **Never send a contact more than 4 texts a month.** /legal promises that. |
| Tested Dec 7 | Lead, booking, reschedule: email and SMS all delivered |

Minor: `form_embed.js` loads twice on /contact. Harmless.

## Tracking

| Item | Value |
|---|---|
| GA4 property | "Roanoke Studio" · 567374738 · stream **G-XSTR3G9S7P** (inside the Visual Edge GA4 account, on purpose) |
| Key events | `phone_click`, `generate_lead` |
| Other events | `book_session_click` (link_location), `email_click`, `outbound_click` (link_url, link_label), `video_play_click` (videoLocation) |
| `generate_lead` | Fires on /thank-you, and breaks out of the iframe if it loads inside the form |
| Search Console | `sc-domain:roanokestudio.com`, linked to GA4. Sitemap submitted Dec 7 (6 URLs) |
| Dec 14 results | 8 indexed, **first 3 clicks**, 59 impressions, average position 3.3. Queries: "film and music roanoke tx," "podcast studio near me" |

## Google Business Profile

- Website link: `https://roanokestudio.com/?utm_source=google&utm_medium=organic&utm_campaign=gbp`
- Services: Podcast Production, Executive Interview Recording, Construction Field Report Video, Podcast Editing & Clip Production
- Says "30+ years." Barn photos added.

## Social share

- `/og-image.jpg`, 1200×630. ⚠️ Has a hidden 160px thumbnail inside. Re-export it with Save for Web as `og-image-v2.jpg` (see open items).
- Alt text: "Two-camera podcast set inside an open steel barn at Roanoke Studio"

## Related domains

- `roanoke.studio` → 301 to roanokestudio.com (Namecheap URL redirect). Tracking tag isn't passed through.

DNS and email for this domain: [dns-email-domains.md](dns-email-domains.md).
