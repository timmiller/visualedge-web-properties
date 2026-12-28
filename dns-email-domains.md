# DNS, Email and Domains

**Last verified:** Dec 16, 2026

## roanokestudio.com (Namecheap, Advanced DNS)

**Email: Google Workspace (secondary domain).** There's no separate mailbox. `hello@` and `tim@roanokestudio.com` are **alternate addresses on `tim@visualedge.biz`**. Reply *as* hello@ from Gmail's From dropdown. ImprovMX is no longer used.

### Host records

| Type | Host | Value | Purpose |
|---|---|---|---|
| A | `@` | 185.41.148.219 | Lovable (was 185.158.133.1 before Dec 7) |
| A | `www` | 185.41.148.219 | Lovable |
| AAAA | `@` | 2a07:8240::219 | Lovable |
| AAAA | `www` | 2a07:8240::219 | Lovable |
| TXT | `_lovable` | lovable_verify=… | Lovable verification |
| TXT | `_lovable.www` | lovable_verify=… | Lovable verification |
| CNAME | `link` | brand.ludicrous.cloud | GHL branded domain (form and calendar) |
| CNAME | `fylzzv3irpbf` | gv-5xxk75vbnpadvl.dv.googlehosted.com | Workspace domain verification |
| TXT | `@` | google-site-verification=pLnz6… | Search Console |
| TXT | `@` | google-site-verification=p3wrcy… | Workspace |
| TXT | `@` | `v=spf1 include:_spf.google.com ~all` | **Root SPF. Only one allowed.** |
| TXT | `google._domainkey` | v=DKIM1; k=rsa; p=MIIBIj… (2048-bit) | Google DKIM. Authenticating since Dec 16 |
| TXT | `_dmarc` | `v=DMARC1; p=none; rua=mailto:hello@roanokestudio.com` | DMARC (monitor only) |
| CNAME | `email.mail` | mailgun.org | **GHL, never touch** |
| TXT | `mail` | v=spf1 include:spf.leadconnectorhq.com include:mailgun.org ~all | **GHL, never touch** |
| TXT | `k1._domainkey.mail` | k=rsa; p=MIGfMA0… | **GHL DKIM, never touch** |
| TXT | `_dmarc.mail` | v=DMARC1;p=none; | **GHL, never touch** |

### Mail settings (Custom MX)

| Host | Value | Priority |
|---|---|---|
| `@` | smtp.google.com | 1 |
| `mail` | mxa.mailgun.org | 10 (**GHL, never touch**) |
| `mail` | mxb.mailgun.org | 10 (**GHL, never touch**) |

### Lessons from the Dec 16 email outage

- Namecheap's Mail Settings section has its **own Save All Changes**. An MX record that isn't saved means mail bounces.
- **Two `v=spf1` records on the same host break SPF.** Edit the existing one; don't add a second.
- `k1._domainkey.mail` (GHL) and the old Google DKIM key both start `p=MIGf…`. Match on the **host name**, never on the value.
- Before deleting anything, compare against this table.

### Rollback (website only)

`@` A → 162.159.140.166 and `www` CNAME → sites.ludicrous.cloud (old GHL site).

## visualedge.biz

- Email: Google Workspace primary domain (`tim@`, `info@`; aliases `dev@`, `brandfilm@`).
- `link.visualedge.biz` = GHL **agency** branded domain.
- Site on Lovable. Record the DNS host and records here once they're confirmed.

## timmiller.net

- Site on Lovable. http → https 301 is working.
- Search Console domain property `sc-domain:timmiller.net`.

## structuralintegritypod.com (Cloudflare, all records DNS only)

| Type | Host | Value | Purpose |
|---|---|---|---|
| A | `@` and `www` | 185.158.133.1 | Lovable |
| TXT | `_lovable` and `_lovable.www` | lovable_verify=… | Lovable verification |
| MX | `@` | Google: aspmx.l.google.com (1), alt1 and alt2 (5), alt3 and alt4 (10) | Email |
| TXT | `@` | `v=spf1 include:_spf.google.com ~all` | SPF |
| TXT | `@` | google-site-verification=QND8J… | Google |

Verified Dec 28, 2026. No DMARC or Google DKIM record. **Website rollback:** `@` A → 209.87.149.103 (WordPress).

## Spare domains (redirects only, no sites)

| Domain | Where | Setup | Goes to |
|---|---|---|---|
| `weeklyfieldreports.com` (+ www) | Cloudflare | Proxied placeholder A records `@` and `www` → 192.0.2.1, plus a Single Redirect rule: all requests, 301 | `https://visualedge.biz/field-report-system?src=wfr` ✅ verified Dec 7 |
| `roanoke.studio` (+ www) | Namecheap | URL Redirect records, Permanent (301) | `https://roanokestudio.com/` ✅ verified. The tracking tag doesn't pass through |

Possible later use for weeklyfieldreports.com: a custom domain for the Substack newsletter.

## Search Console properties (all Domain properties)

`sc-domain:visualedge.biz` · `sc-domain:roanokestudio.com` · `sc-domain:timmiller.net`. Sitemaps submitted for all three on Dec 7.
