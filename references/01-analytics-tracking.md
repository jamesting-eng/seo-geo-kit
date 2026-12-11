# First-Party Analytics (beacon + session-level statistics)

## Why instrument yourself instead of relying only on Baidu/GA

Third-party analytics (Baidu Tongji, GA4) can see "search terms" and "industry benchmarks", but they are **disconnected from the lead form** — they cannot answer "which piece of content brought in the inquiry". The goal of self-built first-party analytics is to connect the chain:

```
Entry (which page / source) -> On-page behavior (dwell, scroll, click) -> Lead (form submission)
```

Only then can you compute the real conversion rate of "attributable leads / sessions" and answer the question the founder cares about most: "Did the content investment pay off?"

## Architecture (minimum viable)

- **Front-end tracking script**: mounted on all public pages (about a dozen), not on admin/backend pages. Uses `navigator.sendBeacon` to send events asynchronously to the event-receiving endpoint.
- **Event-receiving endpoint** (e.g. `/api/track`): receives events and writes to storage (see "Storage iron rules" below).
- **Aggregation/statistics endpoint** (e.g. `/api/admin/stats`): shown by tab in the backend "Traffic Analytics" panel.

## Compliance iron rules (both consent modes are legal — choose by real business scenario, not only one)

> **Both modes are legal (important)**: in practice there are an **implicit mode** (no cookies, no consent gate, notice counts as consent) and an **explicit mode** (first-party cookie + real consent card); this skill records both. **Choose by the actual business scenario, with a human making the final call** — do not record only one and do not preset a default.

### Implicit mode (cookieless, notice as consent)

- No cookies, no IP / UA / fingerprint collection; the session ID lives only in `sessionStorage` (cleared when the tab closes), so **full statistics require no consent box**.
- The notice bar only informs ("continuing to browse counts as consent") and does not block browsing.
- **Cost**: weaker compliance footing ("notice as consent" does not hold in strong-privacy jurisdictions); no cross-session UV (only tab-level sid).
- **Fits**: sites in lenient jurisdictions, purely internal product decisions, fully anonymous data, and willing to accept a weaker compliance posture.

### Explicit mode (first-party cookie + real consent card)

- **Real consent card**: both are genuine buttons — only "Accept and continue" records; "Reject and exit" leaves the site directly (redirects to an exit page). **No decorative "fake reject but still can browse", and no default check of "continuing browsing means consent"**.
- After consent, write one **first-party cookie (random ID, no personal information, ~12 months)** to compute **unique visitors UV**; the session ID `sid` still lives only in `sessionStorage` (dies when the tab closes).
- The beacon **only sends data after consent**, silent before that. Bots (bot UA) skip the card entirely and are not counted — they are not visitors, and the card only interferes with the indexing snapshot.
- The card states the collection scope clearly (no name/company/phone collected, no IP/UA recorded, not used for advertising) and links to the privacy policy.
- **Cost**: rejecters leave the site -> zero statistics for those visitors (a gap in the numbers); the beacon must boot only after the consent event fires.
- **Fits**: lead-gen sites / e-commerce / strong-privacy jurisdictions facing real customers — giving visitors a **real choice** is more robust than "continue means consent" and the brand stands firmer.

### Selection judgment (explicit vs implicit)

- Selection **depends only on the actual business**; there is no "which is more correct / which is the default": lead-gen / transactions, strong-privacy jurisdictions (e.g. EU), and sites wanting to project a professional compliant posture lean explicit; pure content exposure, internal/anonymous, lenient-jurisdiction sites lean implicit.
- **The final judgment belongs to a human** (the site owner decides per this site's business); the skill gives dimensions only, no conclusion, and does not preset a default for any site.
- Reference examples (not rules): a domestic lead-gen site chose explicit, a DTC store may go implicit — same methodology, each site decides for itself.

> A first-party cookie (random ID, no PII) and "heavy third-party tracking" are two different things: the former is compliant and controllable; only the latter should be avoided. The principle remains "first-party first, lightweight, compliant", not "never write cookies at all".

### No consent interception on privacy / agreement pages

The consent card (whether an explicit card or implicit notice bar) **must not block the privacy policy / user agreement pages**. Those pages exist precisely for users to read compliance documents; intercepting them both defeats the purpose and creates the absurd situation of "you must consent before you can read the privacy policy". Implementation: give privacy/agreement pages `data-silent` (read consent status only, show no card); 404 pages likewise (pages that should not be interrupted read status only, show no card).

### Note on consent-mechanism evolution (for the record, to avoid re-litigating later)

The consent mechanism flip-flopped in practice: early explicit card -> once changed to "continuing to browse counts as consent" implicit bottom bar -> later changed back to an explicit card. This shows **both modes switch back and forth with business/compliance judgment; there is no eternal default**. Record whatever is actually deployed on a given site as truth, and **do not take one site's current choice as a stack-wide default that misleads other sites** — this skill serves multi-site reuse, and selection must be decided by each site's owner per their own business; the skill does not decide for them.

## Dual analytics: domestic Baidu + overseas GA4

Lead-gen sites usually **register both analytics**: Baidu Tongji for domestic (the main battlefield), GA4 for overseas traffic (organic Google / overseas exposure); conclusions are read separately and not mixed.

- **Robust registration**: the site ID in analytics scripts uses a placeholder; **when unreplaced, skip automatically and never error** (a page with no ID works perfectly, tracking just does not fire). Forgetting to fill in the ID on a new site must not break the whole page — this is mandatory.
- Baidu Tongji and GA4 each get their own ID, **never shared**; consistent with the property-isolation principle for GSC / Baidu Webmaster (see `02-search-console-submission.md`).

## A/B testing (when and how)

A/B is not useful the moment a site launches — **wait until a few hundred daily visitors**; too little traffic makes split results statistically meaningless, pure churn.

- Goal event is uniformly **lead conversion** (not click-through rate).
- Pick one of two methods: (1) Baidu Tongji's built-in experiment feature; (2) lightweight front-end split (two hero copies shown randomly, variant reported with the lead UTM, compared in the backend).
- Do not force it at low traffic; first do P0 content like "cases / testimonials / transparent pricing" to lift the baseline conversion rate, then discuss split optimization.

## Storage iron rules (the core pitfall)

> Blob / object storage has **no atomic append**. Reads and writes are "whole-file overwrites".

**Forbidden: read-modify-write aggregation**: read the old statistics, add one, write back — under concurrent requests this silently loses data (later writes overwrite earlier ones).

**Correct approach**: one event, one file, plus `onlyIfNew` (write only if absent). All aggregation is computed at read time; no intermediate state is cached.

## Metric definitions (to avoid absurd values)

- **Conversion rate = attributable leads / sessions**, numerator and denominator both from the same event set.
- **Old leads without a sid**: counted separately in `unmatched` and flagged in the panel, **never folded into the numerator** — otherwise you get jokes like "conversion rate 200%".
- Known limitations (state honestly, do not hide):
  - Sessions are counted per tab (multiple tabs = multiple sessions); **implicit mode has no cross-session UV** (only the sessionStorage sid), **explicit mode can compute unique visitors UV thanks to the first-party `vid` cookie**;
  - Dwell time may be missing on a crash;
  - Blocking extensions will miss a small number of events.

## General channel-attribution principles (reusable across sites)

> Attribution is upstream of "metric definitions": however accurate the math, a wrong source judgment wastes it all. The three below are general principles distilled from "plan assumption -> field calibration", independent of any specific site or channel list; channel examples are always generalized (a social platform / an e-commerce platform / a content community / offline materials), never a fixed list.

### 1. Use a "data-driven rule table", not hardcoded if branches

- **Plan assumption**: judge channels in code one by one with `if (source === ...)`, adding a branch for every campaign.
- **Field calibration**: branches pile up, order becomes sensitive, a missed channel silently falls into the fallback, and every addition requires a full regression. **Change to one config table + a single matching function**: each row is `{label, UTM match, referrer domain match}`, and the matching function walks the table once by priority, recognizing no specific channel names.
- **Benefit**: adding an operation (switching social ad platform, adding offline materials, adding an e-commerce entry) means one config row, zero logic changes; rules are enumerable, unit-testable, and directly reviewable by operations.
- **Priority is fixed at four levels and written only in the matching function**: explicit UTM > referrer domain > direct > untagged. Do not scatter priority across business code, or the same source will be judged differently on different pages.

### 2. First source must be "frozen at session level", not read from the URL only at submit time

- **Plan assumption**: reading the current address bar's UTM at lead submission is enough.
- **Field calibration**: visitors often enter through a parameterized URL, browse a few pages, then submit; in-site navigation washes out URL parameters, so **reading at submit time yields an empty source and attribution is distorted overall**. This kind of data loss is the most subtle — the data is still there, just all sources are empty, and the report looks "normal".
- **Correct approach**: at session start (first landing), write a snapshot of `UTM parameters / first external referrer domain / first landing page` into `sessionStorage`; **in-site navigation does not overwrite it**; at lead submission / reporting read this snapshot, not the then-current address bar.
- **Key-name discipline**: front-end and back-end UTM keys must both use the short names `source / medium / campaign / term / content`; do not write `utm_source` on one side and read `source` on the other (or vice versa). Inconsistent keys equal silently dropped fields and are extremely hard to debug.

### 3. "Untagged channel" must be exposed explicitly, not silently degraded to "direct"

- **Plan assumption**: unclassifiable sources go to "direct", keeping the report clean.
- **Field calibration**: operations forgetting UTM tags is a high-frequency event; if you swallow it into "direct", missing tags never show up in the report, **the problem persists and nobody notices**. "Untagged" must be its own class in the report, countable and drillable, as quality feedback on operations work.
- **Also distinguish two kinds of "empty"**: **confirmed direct visit** (session exists, source signal clearly empty) and **no clue / unknown** (missing snapshot, source unretrievable, abnormal fallback) listed separately, not merged into one "direct". The former is real traffic, the latter is a data-quality problem; mixing them pollutes both the conversion numerator and the credibility of the metric denominator.

## Calibration points

- Originally we wanted to "aggregate into one JSON to save storage"; after field-testing concurrent data loss we changed to one event per file. Storage cost exchanged for data correctness — worth it.
- Counting sessions per tab is a deliberate simplification (no cross-session identifier, keeping compliance), not a bug, but it must be noted in the panel.

## Registration pitfall calibration (GA4 / Baidu Tongji, field review)

- **GTM container ID is not a GA4 measurement ID**: users often hand over `GTM-XXXX` as the GA4 ID. GTM is a "tag manager" and produces no analytics data itself; what you need is the GA4 Measurement ID starting with `G-`. Two paths, pick one: (1) use a GTM container with a "GA4 Configuration" tag (All Pages) plus a lead-event tag inside it; (2) connect `gtag.js` directly (simpler). Confusing the two causes "code installed but zero data in the backend".
- **On consent-gated sites, the GA4 "Set up Google tag" wizard will permanently report "tag not detected" — a false positive**: the wizard crawls the homepage's raw HTML for the string `googletagmanager.com/gtag/js`, but on consent-gated sites gtag is dynamically created by JS only after the user clicks "Accept"; crawlers do not click Accept -> never found. **Do not change gtag to static loading to clear this red** (that breaks consent gating / compliance). Wait up to 48 hours for "awaiting data collection", which is normal.
- **CSP allowlist (missing entries silently kill analytics)**: `script-src` / `connect-src` must include `*.google-analytics.com`, `*.googletagmanager.com`, and **`analytics.google.com`** (note it is a `google.com` subdomain, not covered by `*.google-analytics.com`; GA4's collection endpoint may use `region1` / `analytics.google.com`, and missing it gets blocked to zero data); Baidu Tongji needs `*.hm.baidu.com` / `hm.baidu.com`. After changing CSP you must deploy and field-test, or analytics quietly stops working.
- **GA4 data from China will be incomplete**: access to Google services from China fluctuates (field test: click Accept -> collect returns 204, as fast as ~4s, sometimes 18s). **Read China numbers from Baidu Tongji + self-built backend analytics; GA4 is mainly for overseas**, do not take GA4's empty China data as "not connected".
- **GA4 collect is POST, event name is in the request body**: the event name (e.g. `en=lead_submit`) lives in the body, not the URL. Verifying tracking must read `request.postData`; checking only the URL misjudges it as "event not sent".
- **Third-party analytics test data cannot be deleted**: GA4 only allows date-range deletion via Backend -> Admin -> Data Settings -> Data Deletion Requests (the user must do this themselves), and Baidu Tongji does not even offer that. Keep tests lightweight; do conversion verification in self-built analytics, do not expect third parties to clean up test traces.
- **Do not register gtag.js and GTM at the same time**: registering both reports the same page_view twice (doubled numbers and very hard to spot). Pick one — direct `gtag.js` is recommended, no GTM container (also avoids loading one more script that is unstable in China). If you use GTM, put only one "GA4 Configuration" tag in the container, never a separate gtag outside GTM.

## Reuse checklist for a new site

1. Deploy the front-end tracking script to the new site's public pages (note: not on admin).
2. Deploy the event-receiving endpoint + aggregation interface (use a new site-specific bucket/directory, to avoid confusion with the old site).
3. Copy the panel metric definitions verbatim: conversion definition, unmatched notice, limitations statement.
