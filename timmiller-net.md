# timmiller.net

**Role:** Tim Miller's personal profile and bio, and the canonical home of the Tim Miller entity.
**Platform:** Lovable · single page · **Last verified:** Dec 16, 2026

## Page

| URL | Notes |
|---|---|
| `/` | Only page. Title: "Tim Miller \| Founder, Visual Edge \| Field Reports for DFW Construction" |
| `/llms.txt` | Plain-text summary for AI crawlers: bio, Navy service, work history, awards, related sites, social profiles |
| `/robots.txt` | Allows all crawlers. Points to the sitemap and llms.txt |
| `/sitemap.xml` | 1 URL. Submitted to Search Console Dec 7 |

## Schema

- **ProfilePage** with `mainEntity` → the Tim Miller Person (`https://visualedge.biz/#tim-miller`, the same @id as the other sites).
- Person `url` = `https://timmiller.net/`.
- Person `image` = the visualedge.biz headshot: `https://visualedge.biz/__l5e/assets-v1/72830ce2-2261-4970-aed8-f5501d64cf80/tim-miller-founder-visual-edge.webp`. Not the share card.
- Person `sameAs`: LinkedIn (timmillervideo), Instagram (timmillervideo), Facebook (timmillermedia), YouTube (@TimMillerMedia), Substack (timmillervideo), and the podcast's YouTube (@StructuralIntegrityPod).
- Includes Navy service (Fire Control Technician 1986–1992, Mass Communication Specialist 1st Class 2007–Mar 2022, NSWG-4), awards (Telly ×2, WorldFest-Houston, ADDY, Pollie) and the PodcastSeries for Structural Integrity Podcast.
- Visual Edge Organization node: `@type` [Organization, ProfessionalService], logo, `subOrganization` → `https://roanokestudio.com/#business`. No `sameAs` list here, on purpose.
- Roanoke Studio stub node included, with `parentOrganization` → Visual Edge.

## Social share

- Image: `/og/timmiller-og.jpg`. "Your jobsite already proves you're the best." Tim in hi-vis on a jobsite.
- ⚠️ No `og:image:alt`. ⚠️ The file has a hidden thumbnail inside, so re-export it with Save for Web as `timmiller-og-v2.jpg` (see open items).

## Links out

- To visualedge.biz (company), roanokestudio.com (studio), structuralintegritypod.com (podcast).
- Booking: `https://visualedge.biz/book?src=bio` (redirects to `/lets-talk?src=bio`).
- Optional: one line linking to `https://visualedge.biz/ai-data-licensing?src=bio` (prompt below).

```
Change nothing else.

In the "Ready to Build Your Authority?" section, add one line of body text under the existing paragraph, matching its style:
"New: find out whether your company's records qualify for AI data licensing." Link the words "AI data licensing" to https://visualedge.biz/ai-data-licensing?src=bio
```
