# Visual Edge Facebook Page: Handover

**Page:** https://www.facebook.com/visualedgeadvertising
**Owner:** Tim Miller · **Prepared:** Dec 7, 2026 · **Status:** not started
**Goal:** Turn the dormant, outdated Visual Edge Facebook page into an accurate company profile. Then list it in the website schema, so Google and AI tools treat it as an official Visual Edge profile.

---

## Why this matters

- The page is linked to Visual Edge but has the wrong information on it. Anything that reads it (Google, ChatGPT, Perplexity, prospects) picks up wrong facts.
- Facebook is Day 4 of the Field Report cycle (16:9 video post) and runs the $1/day boost plan. Both need a credible company page behind them.
- **Do not add the page to the website schema (`sameAs`) until it's fixed.** `sameAs` tells machines "this account *is* Visual Edge, trust it." Listing a wrong page feeds them wrong facts.

---

## Decide first: the page username

The URL is currently `facebook.com/visualedgeadvertising`.

- **Keep it** unless a cleaner one (like `@visualedge`) is available and you want it.
- If you change it, do it **before** step 4. The schema has to point to the final URL, and changing it later means re-editing three sites.

---

## Step 1: Profile fields

Meta Business Suite → Settings → Page info (or Page → Edit details).

| Field | Set to |
|---|---|
| Name | **Visual Edge** (name changes can take a few days for Facebook to review) |
| Category | **Video Production Service**, with **Marketing Agency** as the second category |
| Intro / bio | The Field Report System for DFW construction and industrial firms. One shoot. Get found. Hire crews. |
| About / description | *(see below)* |
| Website | `https://visualedge.biz/?utm_source=facebook&utm_medium=social&utm_campaign=profile` |
| Phone | +1-817-242-4595 |
| Email | info@visualedge.biz |
| Location | Roanoke, TX. **Hide the street address.** Service area: Dallas–Fort Worth |
| Hours | Leave blank or set to "By appointment" |
| Action button | **Book Now** → `https://visualedge.biz/book?src=fb` |

**About text** (same as LinkedIn, so the two profiles match):

> Visual Edge films your best work on the jobsite and turns it into a weekly field report: a YouTube video, a blog post, LinkedIn and Facebook posts, and a Google Business Profile cut. Every piece is built so buyers find you in Google and AI search, and crews want to join you. We work with construction and industrial firms doing $5M+ a year across Dallas–Fort Worth. We also produce safety, training and recruitment videos. Veteran-owned. Founded in 2001 by Tim Miller.

**Brand rules:** don't mention the stem cell venture. Don't mention Roanoke Studio on this page; it has its own presence.

---

## Step 2: Images

| Asset | Spec | Source |
|---|---|---|
| Profile picture | 720×720 PNG, logo centered with padding (Facebook crops it to a circle) | Visual Edge logo |
| Cover photo | **1640×624** JPEG. Keep text inside the center 1230×624, because the edges are cropped on mobile | Rebuild the jobsite share card ("One shoot. Get found. Hire crews.") at this size |

Export both with **Save for Web (Legacy)**: Progressive **off**, Convert to sRGB **on**, Metadata **None**. (Regular Save As tucks a 160px hidden thumbnail inside the file, which broke the LinkedIn preview.)

---

## Step 3: Content and access

1. **Pinned post:** the most recent field report video, native 16:9, with a line of copy and the blog link in the first comment.
2. **Clean up:** archive or hide old posts that describe the old general-agency positioning.
3. **Instagram:** do **not** connect your personal @timmillervideo. It mirrors your personal Facebook and belongs to you, not the company. Leave Instagram unconnected unless Visual Edge gets its own account.
4. **VA access:** give your VA **partial access** to the page (content and messages, not full control) through Meta Business Suite → Settings → People. Don't share your login.
5. **Ads:** confirm the page is in the same Business Portfolio and ad account the $1/day boosts run from.

---

## Step 4: Add the page to the website schema (only after steps 1–2 are live)

Paste into the **visualedge.biz** Lovable project:

```
Change nothing else. Structured data only.

In src/seo/siteNodes.ts, in the Organization node (@id https://visualedge.biz/#organization), set "sameAs" to exactly:
["https://www.linkedin.com/company/visual-edge-advertising", "https://www.facebook.com/visualedgeadvertising"]
```

Paste into the **roanokestudio.com** Lovable project:

```
Change nothing else. Structured data only.

In the Visual Edge Organization node (@id https://visualedge.biz/#organization), set "sameAs" to exactly:
["https://www.linkedin.com/company/visual-edge-advertising", "https://www.facebook.com/visualedgeadvertising"]
```

If you changed the username, use the new URL in both prompts. Leave the Tim Miller Person node unchanged on every site. Your personal Facebook (`/timmillermedia`) stays there.

timmiller.net's Visual Edge entry has no `sameAs` list. Leave it that way.

---

## Step 5: Verify

- [ ] Facebook page shows the new name, category, About, website, phone, email, service area and Book Now button
- [ ] Book Now opens `visualedge.biz/book?src=fb`
- [ ] Cover and profile images look sharp on desktop and on a phone
- [ ] Both sites publish the `sameAs` update. Ask Claude to check the live schema on every page.
- [ ] Facebook Sharing Debugger → **Scrape Again** on visualedge.biz
- [ ] In GA4 a week later, check Acquisition for `utm_source=facebook` visits

---

## Reference

| Item | Value |
|---|---|
| Visual Edge Organization @id | `https://visualedge.biz/#organization` |
| Tim Miller Person @id | `https://visualedge.biz/#tim-miller` |
| LinkedIn company page | https://www.linkedin.com/company/visual-edge-advertising (updated Dec 7) |
| Shared schema file (visualedge.biz) | `src/seo/siteNodes.ts` |
| Main handoff doc | https://claude.ai/artifact/2G67xbaKiw7SodtkBJYe3M |
