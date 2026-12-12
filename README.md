# seo-geo-kit (EN)

A reusable growth-infrastructure playbook for multi-site operations: marketing sites, DTC stores, product sites, and SaaS sites. This is the English source tree; the Chinese package is published separately.

## What it covers

- Deployment / CDN prerequisites: HTTPS, crawler allow-lists, SSR real HTML, root-reachable robots.txt and sitemap, a crawlability self-check matrix, Core Web Vitals, and staging `noindex`.
- SEO indexing: Google Search Console and Baidu Webmaster, domain vs. subdomain property isolation, independent submission-channel quotas, sitemap backoff and versioned URLs, and `lastmod` discipline.
- GEO (generative engine optimization): optimization for AI search and LLMs, with a built-in GEO audit framework.
- First-party analytics: cookieless, compliant, session-level tracking.
- Traffic analytics registration: per-site GA4 / Baidu Tongji.
- Blog content pages: programmatic SEO plus a lead-capture loop.
- Marketing email: template sending service, dual templates with explicit letter-type routing, sending-subdomain isolation, template HTML constraints, a pure-CSS logo, delivery reliability, and an enterprise-messaging second channel.

All examples use `example.com`, `<brand>`, and `<user>` placeholders. No real domains, keys, or project data are included.

## Layout

- `SKILL.md` - entry point, role, decision order, and reference anchors.
- `references/01-analytics-tracking.md` - first-party analytics.
- `references/02-search-console-submission.md` - indexing submission and quotas.
- `references/03-seo-geo-optimization.md` - SEO and GEO optimization.
- `references/04-blog-content.md` - blog content pages and lead capture.
- `references/05-marketing-email-ses.md` - marketing email and sending service.
- `references/06-deployment-cdn.md` - deployment and CDN prerequisites.

## License

PolyForm Noncommercial License 1.0.0 — free for noncommercial use; commercial use requires a separate license from the rights holder. See `LICENSE` for the full text and copyright notice.
