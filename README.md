# Tim Miller Web Properties: Source of Truth

**Owner:** Tim Miller · **Last verified:** Dec 16, 2026

This repo is the single source of truth. Any tool (Claude, Cursor, etc.) reads and updates these files here; nothing else is kept in sync.

This repo documents the three live websites and the domains around them. Each site is a separate Lovable project. These files hold the facts that don't live in the code: IDs, DNS, tracking, schema rules, brand rules and what's still open.

---

## The three sites

| Site | Role | Platform | Doc |
|---|---|---|---|
| **visualedge.biz** | The company. Strategy and the Field Report System. | Lovable | [visualedge-biz.md](visualedge-biz.md) |
| **roanokestudio.com** | Production division. The barn studio in Roanoke, TX, and on-site shoots. | Lovable | [roanokestudio-com.md](roanokestudio-com.md) |
| **timmiller.net** | Tim's personal profile and bio. | Lovable | [timmiller-net.md](timmiller-net.md) |

Coming next: **structuralintegritypod.com**, moving from WordPress to Lovable. See [structuralintegritypod-migration.md](structuralintegritypod-migration.md).

## How they connect

```
                 Tim Miller (Person)
                 @id visualedge.biz/#tim-miller
                 home: timmiller.net
                        │ founder / worksFor
                        ▼
                 Visual Edge (Organization)
                 @id visualedge.biz/#organization
                 legal: Visual Edge Advertising, LLC
                        │ subOrganization
                        ▼
                 Roanoke Studio (LocalBusiness)
                 @id roanokestudio.com/#business
                 DBA of Visual Edge Advertising, LLC
```

All three sites use **the same @ids** for these three entities, so Google and AI tools see one person, one company and one division. Full rules: [schema-entities.md](schema-entities.md).

## Other files

| File | What's in it |
|---|---|
| [schema-entities.md](schema-entities.md) | Shared @ids, node contents, sameAs rules, schema checklist |
| [dns-email-domains.md](dns-email-domains.md) | DNS for each domain, the email setup, GHL branded domain, spare-domain redirects |
| [open-items.md](open-items.md) | Everything still to do, in priority order |
| [visualedge-facebook-page.md](visualedge-facebook-page.md) | Plan to rebuild the Visual Edge Facebook page |
| [structuralintegritypod-migration.md](structuralintegritypod-migration.md) | WordPress → Lovable plan for the podcast site |
| [archive/](archive/) | Finished Lovable prompts kept for reference |

---

## Brand rules (apply to every site)

1. **Keep Visual Edge and Roanoke Studio separate.** There are three approved links between them, and no others:
   - the "A division of Visual Edge" link on Roanoke
   - the schema parent/child link (`parentOrganization` / `subOrganization`)
   - the "meet at a local studio" link on visualedge.biz/services/podcast-production
2. **Never copy text between the two sites.** Each writes its own copy.
3. **Roanoke's design matches visualedge.biz.**
4. **Never mention the stem cell venture** on any of these properties.
5. **Pricing must match on both sites. Change both on the same day.**
   - Podcast: Launch $3,500 · Episode $2,500 · Episode + Article $3,000 · extra same-day episode $1,750
   - Field reports: "Plans start at $6,000/mo" (may move to $7,500)
6. **ICP:** DFW construction and industrial firms, $5M+ revenue. If the price moves to $7,500, reconsider raising this to $10M+, and change it on both sites.

## How changes get made

- **Lovable prompts are small and start with "Change nothing else."** One topic per prompt.
- **Lovable editor changes aren't live until you click Publish.**
- Claude can work in GHL and Namecheap through the built-in browser.
- **After every publish, check the live site.** For schema: exactly one JSON-LD script per page, no `[[` placeholders, and every `@id` referenced on a page is defined on that page.
- **Scraping tools merge in embedded iframes.** Vimeo players and GHL forms carry their own `noindex` and schema tags. Before calling something broken, check whether a tag is in the page itself or inside an iframe.
- **Share images:** export with Photoshop **Save for Web (Legacy)**: JPEG, Progressive **off**, Convert to sRGB **on**, Metadata **None**, 1200×630. A regular Save As tucks a 160px hidden thumbnail inside the file, and LinkedIn shows that thumbnail instead of the real image. When replacing a share image, give the new file a **new filename** (`-v2`) so Facebook and LinkedIn fetch it fresh.

## Instructions for Claude (paste into the Claude Project's instructions)

> I'm Tim Miller. These files describe my three websites (visualedge.biz, roanokestudio.com, timmiller.net), all built in Lovable. Be direct and concise; push back with reasons. Write Lovable prompts as small, paste-ready blocks that start with "Change nothing else." After I publish, check the live site (schema: one JSON-LD script per page, every @id resolves). Follow the brand rules in README.md: keep Visual Edge and Roanoke separate except the three approved links, never copy text between them, and never mention the stem cell venture. Treat open-items.md as the only to-do list. Work from the GitHub repo timmiller/visualedge-web-properties, and update and push the files when something is finished.
