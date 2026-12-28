# Schema and Entities

The three sites describe the same three entities with the **same @ids**. That's what lets Google and AI tools treat Tim Miller, Visual Edge and Roanoke Studio as one person, one company and one division, not as separate, unrelated names.

## Shared @ids

| @id | Entity | Type | Canonical home |
|---|---|---|---|
| `https://visualedge.biz/#organization` | Visual Edge | Organization + ProfessionalService | visualedge.biz |
| `https://visualedge.biz/#website` | Visual Edge website | WebSite | visualedge.biz |
| `https://visualedge.biz/#tim-miller` | Tim Miller | Person | timmiller.net (Person `url`) |
| `https://roanokestudio.com/#business` | Roanoke Studio | LocalBusiness + ProfessionalService | roanokestudio.com |
| `https://roanokestudio.com/#website` | Roanoke website | WebSite | roanokestudio.com |
| `https://structuralintegritypod.com/#podcast` | Structural Integrity Podcast | PodcastSeries | structuralintegritypod.com |
| `https://structuralintegritypod.com/#website` | Podcast website | WebSite | structuralintegritypod.com |

The podcast connects through `publisher` → Visual Edge and `author` → Tim. Never `subOrganization`: it's a show, not a company. It doesn't reference Roanoke.

## Relationships

- Visual Edge `subOrganization` → Roanoke Studio
- Roanoke Studio `parentOrganization` → Visual Edge
- Tim Miller `worksFor` / founder of → Visual Edge
- visualedge.biz/services/podcast-production Service `isRelatedTo` → Roanoke Studio

Each relationship is declared on **all three sites**.

## Where each node is rendered

| Site | Renders |
|---|---|
| visualedge.biz | Every page: WebSite, Organization, Person, Roanoke stub (from `src/seo/siteNodes.ts`) |
| roanokestudio.com | Every page: Roanoke business, Roanoke WebSite, Visual Edge Organization (stub) |
| timmiller.net | ProfilePage → Person (full detail), Visual Edge Organization, Roanoke stub |

**Rule: if a page references an @id, that page must also define it.** A reference to a node that isn't on the page doesn't connect to anything.

## sameAs rules

`sameAs` tells machines that **this account *is* this entity.** It's not a list of related links.

| Entity | sameAs |
|---|---|
| Visual Edge (Organization) | `https://www.linkedin.com/company/visual-edge-advertising` **only**. Add `https://www.facebook.com/visualedgeadvertising` only after that page is rebuilt. |
| Tim Miller (Person) | Personal LinkedIn, YouTube @TimMillerMedia, Instagram @timmillervideo, Facebook /timmillermedia, Substack timmillervideo |
| Roanoke Studio | Google Maps CID URL |

- Personal accounts never go on the company entity, even when they post company content. The company still gets credit through `founder`/`worksFor` and through each VideoObject's `publisher`.
- Never put an outdated or inaccurate profile in `sameAs`. Machines take its facts as true.
- When Visual Edge gets its own YouTube channel or other accounts, add them to the Organization.

## VideoObject pattern

```json
{
  "@type": "VideoObject",
  "@id": "<page URL>#video-<YouTube or Vimeo ID>",
  "name": "<real title, not a filename>",
  "description": "<one sentence>",
  "thumbnailUrl": "https://i.ytimg.com/vi/<ID>/maxresdefault.jpg",
  "uploadDate": "<ISO 8601 with offset>",
  "duration": "PT#M#S",
  "embedUrl": "https://www.youtube.com/embed/<ID>"
}
```

Reference it from the page's WebPage `video` property. Get the upload date and duration from YouTube (or Vimeo's oEmbed for Vimeo videos). Never guess them.

- `uploadDate` must include the time and timezone offset. A date alone (`2026-12-04`) triggers two Search Console warnings.
- Every VideoObject needs a `description`.

**Who gets which role** (videos Visual Edge made for clients):

| Property | Value | Meaning |
|---|---|---|
| `author` | `{"@id": "https://visualedge.biz/#organization"}` | Made the video |
| `publisher` | `{"@id": "https://visualedge.biz/#organization"}` | Published it |
| `sourceOrganization` | The client Organization | Who it was made for |
| `mentions` | Any other company featured | Appears in it, but wasn't the client |

Never put a client in `author`. An `author` without a `url` also triggers a Search Console warning.

## Check after every publish

- [ ] Exactly **one** `<script type="application/ld+json">` per page
- [ ] No `[[` template placeholders
- [ ] Every `@id` referenced on the page is defined on the same page
- [ ] Visual Edge ↔ Roanoke relationship present
- [ ] Ignore schema and `noindex` tags that come from inside Vimeo or GHL iframes. They aren't part of your page.
