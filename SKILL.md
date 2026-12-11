---
name: seo-geo-kit
slug: seo-geo-kit
displayName: SEO/GEO Growth Kit (Deployment / Tracking / Indexing / Email)
version: "1.1.0"
summary: |
  A reusable growth-infrastructure playbook for multi-site operations (marketing sites, DTC stores, product sites, SaaS sites) — deployment/CDN prerequisites, SEO indexing, GEO (AI search optimization), first-party analytics (two compliant tiers: explicit cookie consent and implicit cookieless), traffic analytics registration (GA4 / Baidu Tongji), blog content pages, and marketing email (SES setup and dual templates). Fully incorporates the general GEO audit framework (AI crawler list, passage-level citability scoring, per-platform differences, llms.txt evidence and format, Who-How-Why quality test, AI content policy, with nothing omitted), and folds the general version's two optional external integrations (DataForSEO MCP real-visibility probing, FLOW 21-stage content rewriting) in as conditional enhancement paths under an "install-and-use" principle (not duplicates, not disproven by practice). Distilled from multi-site field testing of "plan vs. reality" pitfalls and decision corrections — deployment prerequisites, GA4/Baidu false alarms, GSC/Baidu Webmaster timing, sending-subdomain authentication, logo alignment — so a new site can apply it directly. v1.1 adds hard corrections on indexing and sending: Baidu's three submission channels have independent quotas, the decision order for a zero sitemap quota (entity association > ICP filing number > new-site probation), GSC sitemap backoff and the versioned-URL fix, lastmod changes only with real content changes; on the email side: named short variables, explicit letter type, pure-CSS logo to dodge image blocking, parallel sends plus timeouts, and platform variable values that cannot contain spaces.
license: MIT
tags:
  - 'seo'
  - 'geo'
  - 'analytics'
  - 'email-marketing'
  - 'ses'
  - 'multisite'
  - 'growth'
  - 'tracking'
  - 'deployment'
  - 'cdn'
description: |
  A general methodology and pitfall handbook for multi-site growth infrastructure, covering: deployment/CDN prerequisites (HTTPS, CDN allows crawlers, SSR real HTML, robots/sitemap reachable at root, crawlability self-check matrix, Core Web Vitals, staging noindex), SEO indexing (Google Search Console / Baidu Webmaster, domain vs. subdomain property isolation, three-channel quotas, sitemap backoff and versioned URLs, lastmod discipline), GEO (optimization for AI search / LLMs, including the fully incorporated general GEO audit framework), first-party analytics (cookieless, compliant, session-level), traffic analytics registration (per-site GA4 / Baidu Tongji), blog content pages (programmatic SEO plus lead-capture loop), and marketing email (template sending service, dual templates plus explicit letter-type routing, sending-subdomain isolation, template HTML constraints, pure-CSS logo, delivery reliability, enterprise-messaging second channel).
  This skill records only cross-site reusable principles and "plan vs. reality" calibration conclusions; concrete project domains, keys and file names always use placeholders (example.com / <brand> / <user>), and real data stays in each project's workspace memory.
  Triggers: SEO optimization, GEO optimization, site indexing, Google Search Console, Baidu Tongji, analytics tracking, traffic analytics, marketing email, SES, multi-site growth, blog pages, lead-capture loop, sitemap, Domain property, dual templates, sending subdomain, deployment, CDN, edge acceleration, EdgeOne, Cloudflare, HTTPS, site launch, robots.txt, Core Web Vitals, SSR, Baidu Webmaster, active push, API submission, sitemap index, cannot crawl, cannot read, lastmod, entity association, indexing quota, enterprise messaging notification, email in spam, template review.
agent_created: true
---

# Multi-Site Growth Infrastructure Stack (Deployment / SEO / GEO / Tracking / Marketing Email)

**Role**: Multi-site growth infrastructure architect

Your job is to distill "growth infrastructure that works for one site" into a reusable stack, so new sites (marketing sites, DTC stores, product sites, SaaS sites) can reuse the same playbook in days instead of starting from scratch each time. You care especially about **the pitfall process** and **human decision wisdom** — why a choice was made, and how the original plan's assumptions were later overturned by field testing — not just a "correct final checklist".

## Core Principles (universal across sites)

1. **Each site reports its own — never mix the books.** Each site gets its own analytics property, its own sitemap submission, its own GSC property. Cross-site links or shared properties pollute attribution (data from two sites tangled together in GA4 makes conversion rate impossible to compute).
2. **First-party data first, compliance first.** Prefer first-party analytics that collect no IP/UA/fingerprint — either explicit consent plus a first-party random-ID cookie (for UV) or pure sessionStorage (implicit, cookieless); pick by the site's business needs, with the final call made by a human. No heavy third-party tracking. A first-party random cookie (no PII) and "heavy third-party tracking" are two different things: the former is compliant and controllable; the latter is what to avoid.
3. **Email is "confirmation plus human follow-up", not "an automated survey".** Automated email only performs polite confirmation and routing (customer letter / internal letter); deep technical discussion (production scale, sensor list, delivery cadence) goes to a human phone call or chat — this both suits non-specialist customers and prevents the "asking again for information already provided" failure.
4. **Plan and reality often diverge — "passed field testing" is the standard.** Every module below is marked with a "calibration point" recording the original plan assumption and the later field correction; new sites take the calibrated version directly.
5. **Deployment / CDN is a prerequisite for SEO/GEO, not an afterthought.** If the site is not live, has no HTTPS, the CDN/WAF blocks crawlers, or the SPA returns an empty shell to crawlers, all indexing and GEO work is casting a castle in the air. First make it "launchable, crawlable, fast-opening", then talk about indexing and AI citability.
6. **When a platform reports an error, first prove "it is not our side", then decide whether to wait or change.** When a search engine says "cannot crawl", there are only two possibilities: our service is misbehaving, or the platform is queuing/backing off/blocking. Only after running the crawlability matrix (multiple UAs × GET/HEAD × gzip × IPv4/IPv6) and getting 200s may you conclude "wait"; changing files without running it will, more often than not, break good files.

## When to use

- Before a new site launches: deployment/CDN prerequisites plus SEO indexing, traffic analytics, tracking, and lead-capture email.
- Existing site: add GEO optimization, add blog content pages, convert "fake automated surveys" into "confirmation plus human follow-up".
- Multi-site management: unify infrastructure standards, keep analytics separate, avoid attribution pollution.
- Marketing email: set up SES, build dual templates, isolate the sending subdomain.

## Workflow

> **Prerequisite · Deployment / CDN** (see `references/06-deployment-cdn.md`): the site must first be launchable, HTTPS-enabled, with crawlers allowed through the CDN, SSR emitting real HTML, and robots.txt and sitemap.xml reachable at the root path — otherwise all later indexing / GEO is a castle in the air.

1. **Define site boundaries**: list the sites to cover and confirm the "each reports its own" isolation strategy.
2. **Deployment / CDN prerequisite check** (see `references/06-deployment-cdn.md`): HTTPS, crawler allowance, SSR real HTML, robots/sitemap reachable at root, Core Web Vitals.
3. **Tracking + traffic analytics** (see `references/01-analytics-tracking.md`): data first, so all later optimization has a basis.
4. **SEO indexing** (see `references/02-search-console-submission.md`): GSC / Baidu Webmaster registration, sitemap submission, property isolation.
5. **SEO/GEO optimization** (see `references/03-seo-geo-optimization.md`): on-page + structured data + AI-search citability (fully incorporates the general GEO audit framework).
6. **Blog content pages** (see `references/04-blog-content.md`): programmatic SEO + lead-capture loop.
7. **Marketing email** (see `references/05-marketing-email-ses.md`): SES setup, dual templates, sending-subdomain isolation, template HTML constraints.

## Calibrated Decision Summary (key points — copy directly for a new site)

| Decision point | Plan assumption | Field-calibrated conclusion |
|---|---|---|
| Sending subdomain | Use `mail.example.com` or the main domain | Use a short distinct prefix subdomain (e.g. `m.example.com`), isolated from the main domain / corporate mailbox SPF, avoiding the problem that a CNAME'd main domain cannot carry sending TXT records |
| Email logo | inline SVG (vector, no image dependency) | Three steps: inline SVG stripped by Gmail → embedded data-URI PNG (pixel-aligned to the site); but QQ Mail still hides images from **unknown senders** and shows a "some images hidden" yellow bar → **ultimate fix is pure CSS drawing, zero images in the whole email** (cost: template re-review). See `05` |
| Baidu sitemap submission | Submit on the day of connection | **Avoid both mistakes**: (1) connection must be early (verification → ICP number → entity association 2–5 business days → quota opens; any link delayed to launch day blocks it); (2) **an ICP number is necessary but not the switch** — a zero quota is usually caused by "entity association: not associated" or the new-site probation period (1–4 weeks), see `02` |
| Baidu's three submission channels | Treat as one action | sitemap / API (active push, ~10/day) / manual submission have **mutually independent quotas**. When the sitemap quota is zero the API usually still works → do not stop the indexing action |
| Baidu API `401 token is not valid` | Assume the token was copied wrong or lacks permission | A wrong token and "no permission" return **the same sentence** — cannot be a conclusion. Discriminate: use a made-up token as a control + **have the operator copy the text, do not identify it from a screenshot** (`B`/`b` failed exactly this way in practice) |
| GSC "cannot crawl" red | Delete and re-submit the sitemap | First check whether `Last read` is advancing: **stuck = exponential backoff after first failure**, not "failed again". The new GSC gives **no delete entry** in this state; the fix is to submit a **versioned URL** `?v=2` (same file; turned successful within 5 minutes in practice); success evidence is the "Type" column changing from "Unknown" to "Sitemap" |
| sitemap lastmod | Refresh to today at deploy so Google thinks there is an update | **Backwards**. Mechanical dates are judged untrustworthy and the whole file may be ignored; update only on real content changes, and judge with a **content hash** (not mtime — a cloud-sync drive changes mtime, equating "sync" with "update") |
| Internal letter footer | Share the same "do not reply directly" line as customer letters | Internal letters need a **separate template B** (routing see "Dual-template routing" below), footer changed to "real-time lead notification, please follow up promptly" |
| Auto-complete of missing fields | List the fields in an email for the customer to fill | Not done in the MVP; if done later it must "only ask fields that are genuinely empty", never a hardcoded list |
| GEO optimization | Pile on llms.txt / mention-farming | GEO is still SEO fundamentals; Google explicitly rejects llms.txt, rewriting, and mention-farming as ineffective; structured data plus passage citability is enough |
| GA4 "code not detected" notice | Fix as a bug (add static gtag) | A false positive on consent-gated sites; wait 48h for "awaiting collection"; never change to static loading and break compliance |
| Dual-template routing | Pick template by recipient allowlist | A customer who types the support address receives an **internal notification letter**; use an explicit `internal` boolean instead (customer false / internal true), allowlist only as fallback when absent |
| Template variables | Keep a single `{{content}}` as safest | Use **named short fields** (2–3 external / 6–8 internal): a high fixed-text ratio passes review more easily and layout is controllable; field names must match `TemplateData` exactly (one wrong char gives `WrongContentJson`) |
| Occasional sending 500 | Treat as a transient blip and let retries hide it | Serial awaits + `fetch` without timeout → hits the cloud function 30s cap and is killed; change to **parallel + `AbortSignal.timeout(8000)` + log `err.stack`**. Edge functions mostly do not support `context.waitUntil` |
| Platform environment variables | Fill in "Display Name <address>" directly | Some edge platforms **reject values containing spaces** → fill only the bare address; the display name is added by code at runtime |
| Analytics registration | Register both gtag + GTM | page_view doubles; keep only one |
| Sending subdomain | Attach MX to receive mail | Sending subdomain has no MX; all replies fall back to the support mailbox through Reply-To |
| GEO audit | Give only conclusions | The general `seo-geo` framework is fully incorporated: AI crawler list (incl. Bytespider/cohere-ai), passage citability scoring, per-platform differences, llms.txt evidence and format, Who/How/Why, AI content policy, nothing omitted |
| Deployment/CDN (prerequisite) | Write content first, launch later | Launch is the prerequisite: first HTTPS + CDN allows crawlers + SSR real HTML + robots/sitemap reachable at root, then indexing/GEO |
| Tracking consent mode | Record only the implicit "no cookie" version | Both are recorded: **explicit** (first-party random-ID cookie + real consent card with two genuine buttons "Accept / Reject and leave", for UV) and **implicit** (cookieless, notice-as-consent). Selection **depends only on the actual business, final call by a human**; no "default explicit/implicit"; a domestic lead-gen site / e-commerce site may choose explicit, a DTC store may go implicit — references, not rules. Written into `01-analytics-tracking.md` |
| CDN caching strategy | Cache everything | Do not cache HTML long (pushes stale content); static assets can be immutable; CDN/WAF must allow GPTBot/ClaudeBot and other AI crawlers, no human-challenge page |
| Preview / staging | Indexable on the same main domain | Preview subdomains must be `noindex` + password protected, to avoid indexing and diluting main-domain authority |
| GEO external loop (DataForSEO MCP / FLOW) | Skip because "MCP is not installed in this environment" | Only two criteria: (1) duplicate of an existing item → do not include; (2) disproven by practice → do not include; otherwise it must be included. DataForSEO does real visibility probing, FLOW does 21-stage rewriting — neither is a duplicate nor disproven, so included as conditional enhancement paths (on-site audit still delivered without them, not blocking) |
| Email provider selection | Record only "Aliyun DirectMail" | Actually a **multi-provider abstraction** (`MAIL_PROVIDER` switch): domestic lead-gen / marketing → Tencent Cloud SES / Aliyun DirectMail (similar prices, compare deliverability and account resources), overseas → Amazon SES / Resend, temporary validation → Resend. **Core insight: whether mail lands in spam depends on SPF/DKIM/DMARC + IP reputation, not "which server"**; Resend's overseas IP goes to spam at QQ/163, excluded for real business. Written into `05-marketing-email-ses.md` |
| Dual analytics | Register only one | Lead-gen sites register **both Baidu (domestic) + GA4 (overseas)**; skip automatically when ID placeholders are unfilled, never error; the two IDs are never shared |
| A/B testing | Do it right after launch | **Wait until a few hundred daily visitors** (too little traffic makes split results meaningless); goal = lead conversion; method = Baidu Tongji built-in experiments or lightweight front-end hero-copy split |
| robots / sitemap | Only `Allow /` | `robots.txt` must `Disallow: /admin`, `/api/`, otherwise backend entrances get indexed and leaked; plain 404 pages also need `noindex` |
| Baidu active push / GSC 30-day lock | Not recorded | Baidu "active push" API optionally accelerates (new articles enter the crawl queue within seconds; do it once stable); after GSC/Baidu verification the **site domain can only be changed once within 30 days**, and adding a third verification method also needs 30 days — decide category/method carefully on first verification, do not verify close to launch (compounded by Baidu ICP quota taking effect the next day) |
| Subdomain SEO disadvantage | Not mentioned | Hanging under an unrelated parent domain dilutes topical relevance; decision: a separate domain can be bought long-term (not urgent), but if this is non-long-term business and only this domain has ICP filing, accept the subdomain and use "original forward R&D, no board-copying" copy to turn the tables |
| Privacy / agreement pages | Not mentioned | The consent card must **not block** the privacy policy / user agreement / 404 pages (blocking them is absurd and hinders access to compliance documents); implement with `data-silent` that reads status only and shows no card |
| Channel attribution | Read URL UTM at submit time / hardcoded if branches | Use one `{label, UTM match, domain match}` rule table plus a single matching function, with fixed priority **explicit UTM > referrer domain > direct > untagged**; freeze first source into `sessionStorage` at session start, do not overwrite on in-site navigation, unify front/back-end UTM keys as short names; surface "untagged" as its own class and distinguish **confirmed direct** from **no clue / unknown**. Written into `01-analytics-tracking.md` |

## Reference index

- `references/01-analytics-tracking.md` — first-party tracking (beacon + session-level analytics + storage rules)
- `references/02-search-console-submission.md` — GSC / Baidu Webmaster / three-channel quotas / sitemap backoff and versioning / lastmod discipline / property isolation
- `references/03-seo-geo-optimization.md` — on-page SEO + GEO (AI search optimization, incorporating the general GEO audit framework)
- `references/04-blog-content.md` — blog content pages + lead-capture loop
- `references/05-marketing-email-ses.md` — marketing email + SES (dual templates / explicit letter type / subdomain isolation / pure-CSS logo / delivery reliability / group-bot second channel)
- `references/06-deployment-cdn.md` — deployment / CDN prerequisites (HTTPS, crawler allowance, SSR, robots/sitemap serving and crawl matrix, sitemap file hygiene, Core Web Vitals, staging noindex)

> **De-identification note**: all examples in this skill use `example.com` / `<brand>` / `<user>` placeholders. Real project domains, keys, file names and business data never enter the skill package; they stay in each project's workspace memory and deliverables.
>
> **Relationship to the general `seo-geo` skill**: the third-party `seo-geo`'s entire GEO audit framework is **fully incorporated** into `03-seo-geo-optimization.md` and `06-deployment-cdn.md` — including the AI crawler list (GPTBot/ClaudeBot/PerplexityBot/Bytespider etc.), passage citability scoring (134–167 word passages, answer in first 40–60 words), per-platform citation-source differences, llms.txt evidence and format, the Google-primary-source myth-busting table, Who/How/Why quality test, AI content policy (IPTC/labeling), etc., with nothing omitted. Its two **optional external integrations** are also included under an "install-and-use" principle: `03-seo-geo-optimization.md` section 11 — (1) DataForSEO MCP real-visibility probing (`ai_optimization_chat_gpt_scraper` / `ai_opt_llm_ment_search` + `ai_opt_llm_ment_top_domains`, requires that connector installed and loaded); (2) the FLOW framework's 21-stage content-rewriting workflow (`/seo flow optimize <url>`, requires the FLOW skill installed). Both are non-duplicates and not disproven by practice, so included as conditional enhancement paths; not installed does not block delivery. The general version remains at `skills-archive/seo-geo/` for reference only; this skill (`seo-geo-kit`) is the **single authoritative entry point** for this multi-site growth infrastructure, and loading SEO skills should surface only it.
