# SEO Site Indexing (GSC / Baidu Webmaster / sitemap / property isolation)

## General principle: each site reports its own

Multiple sites (several independent sites or sub-sites under one main domain) must **keep analytics and indexing separate**. Cross-linking, sharing a GSC property, or sharing a sitemap all pollute attribution — data from two sites tangled together in GA4 makes the conversion rate useless.

## Google Search Console: Domain property vs URL-prefix property

GSC has two property types:

- **URL prefix** (e.g. `https://sub.example.com`): covers only this exact prefix, simple verification (HTML file / meta tag).
- **Domain** (e.g. `example.com`): covers **all protocols (http/https) and all subdomains under that domain, including future sub-subdomains**, verified with a DNS TXT record.

**Calibrated decision**:

- When one main domain hosts several **business-isolated** sub-sites (e.g. `sub-a.example.com` for site A, `sub-b.example.com` for site B), **do not create one Domain property to see everything** — that mixes two sites into one dashboard, violating "each reports its own".
- Correct approach: create a **separate "Domain" property for each sub-site, but fill in only that sub-site's subdomain** (e.g. Domain property filled with `sub-a.example.com`, not the root `example.com`). That Domain property automatically covers all protocols and future sub-subdomains under `sub-a` (e.g. `en.sub-a.example.com`), requiring no repeated verification, without swallowing sibling sites.
- The root domain / other sub-sites each create their own property later.
- **When the parent domain itself also needs a property, use "URL prefix" not "Domain"**: otherwise sibling sub-sites under the same main domain get swallowed into the same dashboard.

## Baidu Webmaster Platform: three channels, three independent quotas

The most common beginner mistake is treating "submission" as one action. In reality there are three mutually independent channels, **each with its own threshold; one being blocked does not mean another is blocked**:

| Channel | Location | Quota | Threshold |
|---|---|---|---|
| **sitemap submission** | General Indexing -> Sitemap | Daily quota, often 0 for new sites | Site verification + **entity association** + ICP filing number (see below) |
| **API submission (active push)** | General Indexing -> API Submission | ~10/day in practice, `remain` field returned in real time | Just obtain the access token (token), **does not depend on sitemap permission** |
| **Manual submission** | General Indexing -> Manual Submission | Shares quota with API | Same as API |

**Key calibration (once taken for granted and gotten wrong)**: when the sitemap quota is zero, **API submission usually still works**. One site's sitemap showed "today's submission limit 0", all buttons greyed out, yet the same account pushed 10 URLs via token and all returned `success` — meaning the account itself has "general indexing" permission, and the sitemap is **another independent gate**. **So when sitemap is blocked, do not stop the indexing action — start using the API channel first.**

### Decision order for a zero sitemap quota (check in this order, do not start from the ICP number)

1. **Is the site verified** (verification file/tag still live, opens with 200; a later deploy dropping the file invalidates verification).
2. **Is the entity "associated"** <- the most common real blocker. The site properties page explicitly says "Associated entity: not associated", and the page note says "**once the site is associated with an entity, resources can be submitted** and there is a chance to enjoy fast search inclusion". After submitting the association, review takes about **2–5 business days**; if it does not pass in time, chase the review or resubmit — it will not pass automatically.
3. **Is the ICP filing number filled in** (entity filing number / site filing number, distinguished by field name: an entity filing number has no `-N` suffix, a site filing number does). **Note: filling in the filing number is not equal to unlocking submission permission**, it is only one of the necessary items.
4. **Is it in the new-site probation period**: about 1–4 weeks after a site is added (community experience is mostly 7–14 days), the system disables the sitemap quota by default, showing 0 while retaining 1 existing-file quota. **This is not a fault, not a qualification problem, and not throttling; appeals are useless — you can only nurture the site and wait for it to open up on its own.**

> Troubleshooting discipline: of these four, only item 1 is **something we can fix**; 2/3 are human actions, 4 can only be waited out. Do not spend time changing the sitemap file format — a format error reports "cannot parse", not quota 0.

### API submission (active push) practical points

- Endpoint shape: `http://data.zz.baidu.com/urls?site=<site-with-protocol>&token=<access-token>`, `POST`, `Content-Type: text/plain`, body has one **absolute URL** per line.
- `{"remain":9,"success":1}` means 1 succeeded and 9 remain today; `remain` is the only reliable source of the remaining quota, and is not shown on the page.
- **The token is case-sensitive, and a wrong character returns the same sentence as "no permission"**: `{"error":401,"message":"token is not valid"}`. So on a 401 you cannot distinguish "token copied wrong" from "permission not enabled"; two ways to discriminate:
  1. Fill in an **obviously made-up token** as a control; if the response is identical -> the error is generic wording and cannot be a conclusion;
  2. If still unclear, **have the operator copy the token as text, do not identify it from a screenshot** (`B`/`b`, `O`/`0`, `l`/`I` are nearly indistinguishable in screenshots; this is exactly where practice failed).
- `{"error":400,"message":"site is not valid"}` is a site-parameter problem; `over quota` means the quota is exhausted. **Route by the message, do not treat everything as a token error.**
- Push strategy: **do not repeatedly push the same batch of URLs**; repeat pushing does not speed up indexing, it only wastes today's quota. On the day a new article is published, push that article plus the pages it references, within the daily quota.
- Platform semantics: push is "accelerated discovery", **not a guarantee of indexing**; do not take `success` as an indexing result.

### sitemap forms Baidu supports

- Only **single-level urlset**, **does not support nested sitemap indexes**. When multilingual/multi-module content is split into several sub-files, either merge into one or submit only the most important sub-file.
- Single-file cap: 50,000 URLs / 10MB.

## sitemap submission discipline (cross-site general)

- **Submit per domain**: `https://sub-a.example.com/sitemap.xml`, `https://sub-b.example.com/sitemap.xml`.
- **Forbidden** to put multiple sites into one sitemap, or submit to the same GSC/Webmaster property.
- After content pages (blog) update, actively push (API) or resubmit; do not wait passively for crawling.
- The `Sitemap:` line in `robots.txt` must point to **the address currently actually readable** — changing the sitemap address but forgetting robots means guiding crawlers to the broken address once a day.

## Three truths of GSC "cannot read / cannot crawl" (do not change files on seeing red text)

These three states look alike but have completely different causes; **misjudgment makes people break good files**:

| Symptom | Real cause | Handling |
|---|---|---|
| Red right after submission, `Discovered pages = 0`, `Last read` ≈ submission time | **The row was created first, crawl results not yet filled back** — an intermediate state | Wait a few hours to a day, do nothing |
| Red for a long time, `Last read` **no longer changes from then on** | The first crawl really failed once (404 / 5xx / site not live at the time), then entered **exponential backoff**: retry intervals grow longer, possibly no visit for over a week | See "backoff stuck" fix below |
| `Last read` is changing, `Discovered pages` still 0 | Crawled but **parse failed** (invalid XML, returned HTML, wrong Content-Type) | Check the file itself |

Only two criteria matter: **is `Last read` changing** (unchanged = no visit since, not "failed again"), and **can "URL Inspection -> Test live URL" fetch it with 200** (yes = chain is fine, problem is queueing/backoff).

> Common misreading: seeing red assumes "every crawl failed". In fact most are "pending, no retry"; `Last read` stuck a week ago is ironclad evidence.

### How to rescue a backoff-stuck sitemap: versioned URL (preferred)

GSC backs off crawls that failed, and **the new GSC offers no "Remove sitemap" entry in the "cannot crawl" state** (the `⋮` on the right only has a greyed-out "View indexed pages"). Cannot delete, cannot re-submit — the correct fix is **give Google an address it has never seen**:

- Submit `https://example.com/sitemap.xml?v=2` — content is **byte-identical** to the no-parameter version (before submitting, md5-compare yourself to confirm the server returns the same file for the query string), but to Google it is a **brand-new resource**, entering a new queue, unaffected by the old address's backoff.
- Field test: the same file, the original address stuck for 7 days with no movement, the versioned URL turned to "Success · Discovered N pages" **within 5 minutes**.
- Success evidence in two places: the "Type" column changes from "Unknown" to "Sitemap" (meaning it was not just fetched but parsed), and the homepage's URL Inspection shows the `Sitemap` field automatically filled with the new address (meaning Google has attributed pages to that sitemap).
- **Do not**: repeatedly re-submit the same address (does not trigger a retry, only piles up duplicate records), repeatedly delete and rebuild (the new version does not even offer a delete entry).

> Long-term strategy: keep the versioned URL as primary (and point `robots.txt`'s `Sitemap:` line at it too); to force a re-read later increment the version to `v=3`, `v=4`, **do not touch that backed-off primary address again**.

## sitemap lastmod discipline (once written backwards)

**Wrong approach (early plan, voided)**: the deploy script refreshed all `<lastmod>` to the deploy date, reasoning "make Google think there is new content".

**Why wrong**: refreshing every entry's date on every deploy declares to search engines "all pages change daily". Google's official line is that **`lastmod` is trusted only when "consistently accurate"**; mechanically changing daily gets it ignored entirely — wasting the only scheduling signal and possibly harming the credibility of the whole sitemap.

**Correct approach**:

- `lastmod` **updates only when page content really changes**; the deploy script **never overwrites it** (the deploy script only validates: legal format, not later than today, warn if all entries share the same day).
- Maintain lastmod with an explicit command based on **content hash**: hash unchanged -> date unchanged, hash changed -> record today. **Do not use file mtime** — if the workspace is on a cloud-sync/network drive, sync events change mtime, equating "sync" with "content update" and repeating the same pitfall.
- On first inclusion there is no historical hash; seed once from file mtime (preserving the real historical date), do not bulk-refresh to today.

## Known "not problems" (do not spend more time checking)

- **HSTS `includeSubDomains`**: applies only to the host sending the header and its subdomains, cannot touch the parent/sibling domains, and does not affect multi-site isolation.
- **Backend session cookies**: host-only (no Domain attribute), siblings cannot read them, no session cross-talk.
- **http->https recorded by GSC as "Page automatically redirects"**: an informational hint, not an error; the canonical is https. A cleaner option is 301 (most edge platforms' "Force HTTPS" is 301), but skipping it does not affect indexing.
- **New site has only single-digit "Indexed" pages**: normal. Sitemap is a discovery channel, indexing is a separate pipeline; do not equate "submitted successfully" with "all indexed".

## Reuse checklist for a new site

1. New-site subdomain -> create an independent GSC Domain property (fill in only that subdomain).
2. Verify each subdomain separately in Baidu Webmaster; **first check whether "associated entity" is associated**, then discuss quota.
3. Before submitting the sitemap: `curl` confirm 200 + `application/xml` + valid XML + no BOM + all URLs return 200.
4. First submission fails and stays stuck for a week -> go straight to `?v=2` versioned URL, do not repeatedly re-submit.
5. When quota is 0 **use API submission first (10/day)**, do not stop indexing.
6. Analytics (GA4 data stream / Baidu Tongji ID) each newly created, never shared; if cross-site links appear, add the other domain to GA4's "unwanted referrals".

## SEO reality of a subdomain under an "unrelated" parent domain

If the site can only hang under a subdomain of a filed parent domain whose main business is unrelated, it will "suffer": domain trust / topical relevance diluted by the parent, and the English name may collide with an overseas site of the same name.

**Decision calibration**: (1) long term, buy a separate domain (tens of RMB/year for .cn), but **not urgent** — finish the zero-cost basic indexing first; (2) if the business is "supplement household income, non-long-term" and only this one domain in the company has ICP filing, accepting the subdomain is fine, do not buy a separate domain; (3) use "turn the tables" copy to pull search intent away from competitors (e.g. explicitly "original forward R&D, no board-copying" to differentiate from board-copying competitors). The key trade-off is "availability of ICP filing vs. purity of domain topic" — judge by the business's long-term nature, do not spend money hard for empty SEO purity.

## Connection timing (pitfalls of time)

- **Baidu Webmaster connection must be early**: verification -> ICP number -> entity association (2–5 business days) -> quota opens; any link delayed to launch day will block indexing.
- **After GSC / Baidu verification, the "site domain" and "third verification method" have a 30-day lock**: decide the category/method carefully on first verification, do not change repeatedly.
- **Baidu HTTPS certification is a separate async tool**: "verifying" does not block site verification, no need to wait for it.
