# Deployment / CDN Prerequisites (the foundation of SEO / GEO)

## Why it is a prerequisite

> If the site is not live, has no HTTPS, the CDN/WAF blocks crawlers, or the SPA returns an empty shell to crawlers, all the indexing and GEO work is a castle in the air. First make "launchable, crawlable, fast-opening" solid, then talk about indexing and AI citability.

Deployment/CDN is not "post-launch finishing optimization"; it is a **prerequisite** for SEO/GEO. This file gives a cross-site reusable prerequisite checklist and pitfall calibrations. All example domains use `example.com` / `<brand>` placeholders.

## 1. HTTPS is a hard threshold

- Site-wide HTTPS; HTTP always 301-redirects to HTTPS. Mixed content (HTTP resources in an HTTPS page) makes the browser report "not secure", breaks the lock icon, and affects ranking.
- Certificate auto-renewal must be reliable (letting it expire = whole site unreachable = dropped from the index).
- HSTS can be enabled optionally (`Strict-Transport-Security`), but once on, subdomains are also forced to HTTPS; before deploying subdomains confirm they can also serve HTTPS (see "Multi-site notes").

## 2. Crawlers get "real HTML", not an empty shell

- **AI crawlers and many regular crawlers do not execute JavaScript**. For an SPA/client-only-rendered page, crawlers get an empty `<div id="root">`, nothing to index.
- You must use **SSR (server-side rendering) or SSG (pre-rendered static HTML)**, so the first-screen HTML already contains the title, body text, and structured data.
- `?_escaped_fragment_` or a modern SSR framework both work; the key is "curl gets HTML directly and you can see the body". Self-check: `curl -A Googlebot https://example.com/ | grep -c "body-keyword"` should be > 0.

## 3. CDN caching strategy (the most common pitfall)

| Resource | Recommended Cache-Control | Reason |
|---|---|---|
| HTML pages | `no-cache` or short TTL (e.g. `max-age=300`) | Long HTML caching pushes **edited pages to stale**, crawlers/users see old content; slow refresh after publishing |
| Static assets (JS/CSS/images/fonts) | `public, max-age=31536000, immutable` | Hash-fingerprinted, safe to cache long |
| `robots.txt` / `sitemap.xml` | Short TTL or `no-cache` | These two files **must take effect quickly after changes**; long caching makes new directives lag |

- **Compression**: enable Brotli (preferred) / Gzip to significantly reduce transfer size and speed things up (good for Core Web Vitals).
- **Protocols**: enable HTTP/2, HTTP/3 (QUIC); multiplexing improves first paint.
- **Pitfalls**: CDN sets the wrong Content-Type for `sitemap.xml` (should be `application/xml` or `text/xml`) -> some platforms refuse to read it; CDN caches `robots.txt` too long -> changes do not take effect.

## 4. robots.txt / sitemap.xml must be reachable at the root path

- `https://example.com/robots.txt` and `https://example.com/sitemap.xml` must be **directly accessible**, return 200, with correct Content-Type.
- If generated dynamically by edge functions/serverless (e.g. EdgeOne / Cloudflare Workers), confirm the route does not depend on login state and is not blocked by WAF.
- For multiple sites, **each reports its own**: submit `example.com/sitemap.xml` and sub-site `sub.example.com/sitemap.xml` to their respective GSC properties, never shared (see `02-search-console-submission.md`).
- The `X-Robots-Tag` response header also controls indexing (especially useful for non-HTML resources).
- **`robots.txt` must `Disallow` backend entrances and API paths** (e.g. `/admin`, `/api/`): otherwise backend login gates and endpoints get indexed, leaking the backend entrance and internal structure. Template: `Disallow: /admin.html`, `Disallow: /api/`. This is a separate matter from "each reports its own" — even a single site must block the backend.

## 4.5 Crawlability self-check matrix (turn "platform says cannot crawl" into a decidable conclusion)

When GSC / Webmaster reports "cannot crawl", there are only two possibilities: **our side is misbehaving**, or **the platform is queuing/backing off/blocking**. Unless you prove the former is clean, you will spend all your time blindly changing files — **run this matrix first, then conclude**.

| Dimension | Values to cover | Expected |
|---|---|---|
| User-Agent | Normal browser / `Googlebot` / `Baiduspider` / target AI crawlers | All 200 |
| Request method | `GET` / `HEAD` | All 200 |
| Protocol version | `HTTP/1.0`, `HTTP/1.1`, `HTTP/2` | All 200 |
| Content encoding | none / `gzip` / `br` | All 200, `Content-Encoding` matching `Content-Length` |
| IP protocol | Test IPv4 and **IPv6 separately** | Both connect (search engines use a lot of IPv6; testing only IPv4 misses real faults) |
| Query string | with `?v=2` and without | Same content returned (prerequisite for versioned sitemap) |

Also check these response headers/statuses:

- `Content-Type` must be `application/xml` (or `text/xml`), not `text/html`;
- **No `X-Robots-Tag: noindex`** (fatal for a sitemap, yet easily added along with global security headers);
- Not blocked by WAF / human challenge; blocking rules should only hit internal files, not accidentally `/robots.txt`, `/sitemap.xml`;
- Status code must not be 3xx (sitemap best served directly as 200, not via redirects).

**Boundary of the conclusion (important)**: a local `curl` 200 only proves "the file can be served", **not "Google can crawl it"**. In a proxy environment `remote_ip` may even show a loopback address, so you are not testing the real chain. **Only two final criteria**: the platform's own live test (GSC "URL Inspection -> Test live URL") or whether the platform-reported `Last read` is advancing.

## 4.6 sitemap file hygiene (5-minute self-check before submission)

- **No BOM**: `xxd | head -1` first bytes should be `3c 3f` (`<?`); a BOM makes some parsers reject the file.
- **XML parseable**: run a real parser (not eyeballing), confirm the `<urlset>` namespace is correct and tags closed.
- **All entry URLs return 200**: a 404/301 mixed into the sitemap lowers the credibility of the whole file.
- **Consistent scope**: only canonical, indexable pages; no `noindex` pages, parameter pages, or backend pages.
- **Single file <=50,000 entries / <=50MB** (Baidu stricter: 50,000 entries / 10MB, and **no sitemap-index nesting**).

## 5. Redirect / canonicalization hygiene

- HTTP->HTTPS, and pick a single canonical of www or bare domain, unify with 301; avoid http vs https and www vs bare each having a copy treated as duplicate content.
- Keep trailing slashes consistent (pick `/blog/` or `/blog` as canonical, 301 the other).
- **No redirect loops**, never 301 crawlers to the homepage (soft 404).
- Mark canonical pages with `<link rel="canonical">`; paginated/filtered pages use `noindex` or canonical back to the list.

## 6. CDN/WAF must never block crawlers

- Allow `Googlebot`, `Bingbot`, and AI crawlers `GPTBot`, `OAI-SearchBot`, `ChatGPT-User`, `ClaudeBot`, `PerplexityBot`, `Bytespider` (Bytespider especially for domestic sites, otherwise Doubao/Douyin cannot crawl).
- **Do not put "human challenge pages" (JS challenges/CAPTCHA) on crawlers** — they cannot pass, effectively blocking the site.
- Rate limits/bans must exclude normal crawler UAs; killing Googlebot by mistake directly drops indexing.
- Edge-firewall **blocking rules** (e.g. block dotfiles, `node_modules/`, private paths) must **only hit internal files, not accidentally `/robots.txt`, `/sitemap.xml`, or public pages**.

## 7. Core Web Vitals / speed

- Page speed is a ranking factor; CDN nearest-node serving + compression + image optimization (WebP/AVIF, lazy loading, responsive sizing) directly improve LCP/CLS/INP.
- Large images, uncompressed JS, render-blocking third-party scripts are common deductions.
- **Compress hero/large images to under 200KB and convert to WebP / AVIF**: a 2MB+ hero image directly destroys LCP (especially mobile). Keep the picture, only compress and convert, under 200KB; use `<picture>` + `srcset` responsive, first image under 200KB is a hard target.

## 8. Availability and high availability

- Frequent downtime/timeouts cause demotion or even temporary removal from the index; CDN nearest nodes and failover improve availability.
- Use 503 + `Retry-After` for maintenance windows; do not hand crawlers a pile of 404s.

## 9. Multi-region / internationalization

- CDN edge nodes near the user base reduce latency (important for global sites).
- Mark multilingual/multi-region relationships with `hreflang` to avoid mutual content copying being treated as duplicates.
- If using geo-DNS, confirm search engines can crawl each regional version normally.

## 10. Preview / staging must be noindex + authenticated

- Preview subdomains (e.g. `preview.example.com`, temporary `*.edgeone.app` domains) **must be `noindex` + password protected**, otherwise they get indexed, dilute the main domain's authority, and may cause duplicate-content problems.
- Double insurance: `robots.txt` disallow + `X-Robots-Tag: noindex` header, plus an access password; before launch confirm the preview domain is not indexed.
- **Plain 404 pages also need `noindex`**: nonexistent paths return a real 404 with `X-Robots-Tag: noindex` (or in-page meta), to avoid dead links being indexed as normal pages; also build a branded 404 page with "Back to home", good for both UX and SEO.
- **Consent cards / interception logic must not block privacy policy, user agreement, 404 pages**: those pages exist for users to read compliance documents; adding consent interception is absurd and hinders document accessibility (see `01-analytics-tracking.md`'s rule on no interception for privacy pages).

## 11. Edge-platform practical points (EdgeOne and similar)

- Before deploy, use build hooks / deploy scripts to move credentials and private files to an isolated system area, ensure the public package contains no keys (edge middleware should backstop-block dotfile-prefixed files, `node_modules/`, `cloud-functions/`, `.env` etc.).
- `robots.txt` / `sitemap.xml` output by edge functions or static routes at the root path; confirm not accidentally hit by DENY rules.
- After publishing self-check objectively (HTTP status / ETag / whether key HTML contains the body), then submit to GSC/Baidu.

## New-site reuse prerequisite checklist

1. Site-wide HTTPS, HTTP->HTTPS 301, no mixed content.
2. `curl` gets HTML directly with body text and structured data visible (SSR/SSG in place).
3. `robots.txt` / `sitemap.xml` root path 200 reachable, correct Content-Type, not long-cached.
4. HTML short-cached, static assets immutable; Brotli + HTTP/2/3 enabled.
5. Allow Googlebot/Bingbot + AI crawler UAs, no challenge pages.
6. Single canonical (https/bare or www), no redirect loops, correct canonical.
7. Preview subdomain `noindex` + authentication.
8. After deploy objective self-check passes (status / ETag / key HTML), then enter GSC/Baidu indexing flow.
9. Run `robots.txt` / `sitemap.xml` through the **crawl matrix** (multiple UAs × GET/HEAD × gzip × IPv4/IPv6), all 200, correct `Content-Type`, no `X-Robots-Tag: noindex`.
10. sitemap **no BOM, XML parseable, all entries 200**; `lastmod` updates only on real content changes, deploy script never overwrites.
