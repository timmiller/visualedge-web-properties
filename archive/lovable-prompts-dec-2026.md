# Archive: Lovable Prompts, Dec 2026

All four prompts below were pasted, published and verified live on Dec 7, 2026. They're kept for reference, mainly for the exact node contents. Moved here from the retired Claude Doc status board on Dec 16, 2026.

---

## A. visualedge.biz: link Roanoke as a division

```
Connect Roanoke Studio as a division of Visual Edge. Change only the items below. No other copy, styling or layout changes.

1. SCHEMA (wherever the https://visualedge.biz/#organization node is rendered):
- Add to the Organization node: "subOrganization": [{"@id": "https://roanokestudio.com/#business"}]
- Add this node to the same @graph:
{"@type": ["LocalBusiness", "ProfessionalService"], "@id": "https://roanokestudio.com/#business", "name": "Roanoke Studio", "url": "https://roanokestudio.com/", "description": "Podcast and video production studio in Roanoke, Texas, for DFW construction and industrial companies. A division of Visual Edge.", "telephone": "+1-817-993-4923", "address": {"@type": "PostalAddress", "streetAddress": "14040 Chaparral Lane", "addressLocality": "Roanoke", "addressRegion": "TX", "postalCode": "76262", "addressCountry": "US"}, "parentOrganization": {"@id": "https://visualedge.biz/#organization"}, "sameAs": ["https://www.google.com/maps?cid=8320905936341346532"]}

2. /services/podcast-production:
- In the hero, link the words "meet at a local studio" to https://roanokestudio.com/studio (same tab, normal text-link styling).
- In that page's Service JSON-LD node, add "isRelatedTo": {"@id": "https://roanokestudio.com/#business"}.
```

## B. roanokestudio.com: Texas Build Lab VideoObject

```
Change nothing else. Structured data only.

On / and /podcast-production, add a VideoObject for the Texas Build Lab video (YouTube ID l2zwZn1edfM) to that page's existing JSON-LD @graph. Use the same pattern and fields as the existing j9FHk92Kxt4 VideoObject, with these values:
- @id: "<page URL>#video-l2zwZn1edfM"
- name: "Why Foundations Crack in Texas (It Starts Underground)"
- description: "A Texas Build Lab episode with StabilTech on why Texas foundations crack and how the problem starts in the soil underneath."
- thumbnailUrl: "https://i.ytimg.com/vi/l2zwZn1edfM/maxresdefault.jpg"
- uploadDate: "2026-04-24T12:10:00-07:00"
- duration: "PT24M27S"
- embedUrl: "https://www.youtube.com/embed/l2zwZn1edfM"

Add {"@id": "<page URL>#video-l2zwZn1edfM"} to that page's WebPage "video" array. Keep exactly one JSON-LD script per page.
```

## C. roanokestudio.com: field report example

```
Change nothing else. Keep the current video (rwGZVcl9gj4) and its title.

1. COPY. On /field-report-videos, in the "See a Field Report" section, add one line of body text directly under the video player, in the same style as other body text on the page:
"Filmed for StabilTech on an active Dallas jobsite. Their crew pressure-injects STX90 up to 10 feet deep so expansive clay can't heave the foundation above it."

2. SCHEMA. In that page's VideoObject (@id https://roanokestudio.com/field-report-videos#video-rwGZVcl9gj4), change only these fields:
- description: "A field report filmed for StabilTech on an active Dallas jobsite: deep pressure injection of STX90 to stop expansive clay from heaving a foundation."
- uploadDate: "2026-02-19T20:40:12-08:00"
- thumbnailUrl: "https://i.ytimg.com/vi/rwGZVcl9gj4/maxresdefault.jpg"
- add duration: "PT5M14S"

Keep exactly one JSON-LD script on the page.
```

## D. visualedge.biz: shared nodes on every page

```
Change nothing else. Structured data only. No copy, layout or styling changes.

1. SHARED NODES. Create one source file for these four nodes and render them in the JSON-LD @graph of every route: the https://visualedge.biz/#website WebSite, the https://visualedge.biz/#organization Organization (with subOrganization), the https://visualedge.biz/#tim-miller Person, and the https://roanokestudio.com/#business stub. Use the exact node contents currently on the home page. Never render a node twice on one page.

2. ONE BLOCK PER PAGE. On the home page, remove the second <script type="application/ld+json"> (the Vimeo hero VideoObject named "visualedge-hero") and move it into the main @graph with "@id": "https://visualedge.biz/#hero-video" and "name": "Visual Edge: Video-First Growth for Construction & Industrial Leaders". Keep its other fields.

3. WEBPAGE NODE. On every route that has no WebPage-type node, add one: "@type": "WebPage", "@id": "<page URL>#webpage", "url", "name" (the page's <title>), "isPartOf": {"@id": "https://visualedge.biz/#website"}, "about": {"@id": "https://visualedge.biz/#organization"}. /field-reports keeps its CollectionPage; /legal and /book keep theirs.

4. IDS. Give each BreadcrumbList "@id": "<page URL>#breadcrumb" and reference it from that page's WebPage "breadcrumb". Give every VideoObject that has no @id one in the form "<page URL>#video-<YouTube or Vimeo ID>".

Result: exactly one JSON-LD script per page, and every @id referenced on a page is defined on that page.
```
