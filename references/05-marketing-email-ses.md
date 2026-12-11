# Marketing Email + SES (dual templates / subdomain isolation / template constraints)

## Module role

Email is the "confirmation + routing" link of the growth loop, not "an automated survey". After a lead/order submission, two emails are sent automatically:
- **Template A (external)**: to the customer, politely confirming "request received, a consultant will contact you within one business day".
- **Template B (internal)**: to the acquisition team, a real-time lead notification saying "please follow up promptly".

Deep technical discussion (production scale, sensor list, delivery cadence) **does not go in email**; it goes to human communication — this both suits non-specialist customers and prevents the "asking again for information already provided" failure (see `04-blog-content.md`).

## Sending service selection (by site attributes, not a single provider)

What is actually implemented is a **multi-provider abstraction** (`MAIL_PROVIDER` switch; changing sites means changing only environment variables, not code):

| Scenario | Provider | Reason |
|---|---|---|
| Domestic B2B lead-gen site | Tencent Cloud SES / Aliyun DirectMail | Servers in China, QQ/163 do not go to spam; similar prices, choose by account resources / template review habits |
| Domestic marketing email at scale | Aliyun DirectMail / Tencent Cloud SES | Depends on quota tiers; the core of selection remains deliverability and IP reputation |
| Overseas DTC international site | Amazon SES / Resend | Domestic providers have poor overseas deliverability; SES has good domain reputation and can use a dedicated IP (new accounts must request production access) |
| Temporary validation / lightweight | Resend | Quick to start, but **overseas shared IP + strict domestic DMARC -> mail to QQ/163 most likely goes to spam**, temporary validation only, excluded for real business |

> **Core insight (the most valuable one)**: **whether mail lands in spam comes down to "sending domain has SPF/DKIM/DMARC fully configured + IP reputation", not "which server"**. Select by "where the customer is", not by "who is cheaper".

> **Price calibration (to avoid reintroducing stale numbers)**: an early note said "Aliyun unit price about 1/15 of Tencent Cloud", **voided** — later alignment confirmed the two are similarly priced with no significant gap. Record only deliverability / scenario / account resources.

> **Provider prerequisite**: domestic providers require the sending domain to be **ICP-filed**, otherwise mail cannot be sent; templates need review (~1 business day) before a TemplateID is issued. Confirm before integrating, do not finish building templates only to discover you cannot send.

## Sending domain and From address

- **Keep the sending domain off the site's main-domain CNAME**: `SPF` must be one TXT record at the sending domain's apex; if the sending domain is a CNAME subdomain of the site, the recipient's SPF resolution follows the CNAME and cannot find SPF -> judged spam or even rejected. Fix: use a **clean subdomain with no web CNAME** (e.g. `m.example.com`) or a **separate sending domain** (same domain as the support mailbox, so customer replies go straight to the corporate mailbox).
- **Do not use `noreply` as the From display prefix**: too machine-like and distant to visitors. Use `hello@` / `service@` / `support@`. The user explicitly vetoed noreply.
- **No MX on the sending subdomain**: send-only. All customer replies fall back to the support mailbox via `Reply-To`; if a customer manually sends directly to `hello@m.example.com` it bounces due to no MX — this is by design, do not leave customers the impression of an address that will bounce.

## Authentication trio + verification method

- Configure the sending subdomain with **SPF (TXT) + DKIM (CNAME to provider selector) + DMARC (TXT)**. Missing any one may cause spam placement or rejection.
- **Enable both 1024 and 2048 DKIM key lengths** (the provider gives two CNAMEs); do not configure only one.
- **Start DMARC at `p=none`** (observe only, no enforcement), first make sure you can send at all, then consider tightening.
- **Do not verify by "send one and see if it lands in the inbox"** — that is the last mile with too many variables. When the provider has an identity-query API, query structured status directly: SPF / DKIM (both key lengths) / DMARC / MX each with `Status: true` + `VerifiedForSendingStatus: true`, all at once, more reliable than a test send.
- **DNS takes 10–30 minutes to propagate, up to 24 hours**; after DNS changes, both the tracking domain and the sending domain may need re-verification.

## Dual templates: judge by explicit "letter type", not recipient allowlist

**Early plan (had a pitfall, changed)**: `isInternal = internalAllowlist.includes(recipient)`.
**The pitfall**: if a customer happens to enter the internal notification address as their email (repeat customer, someone testing with the support address), the customer receives the **internal notification template**, whose body says "please contact the lead promptly" — deeply embarrassing.

**The fix**: carry an explicit `internal` boolean in the send task (customer letter `false` / internal letter `true`); the send function uses it first; **only when absent fall back to the allowlist check** (backward compatibility for other callers).

- The judgment basis must be **what type this letter is**, not **who the recipient is**. The recipient is variable user input; the letter type is our own intent.
- This kind of "using a proxy attribute instead of real intent" bug does not throw; it only appears under specific inputs, so it must be covered by unit tests of the combinations (customer letter -> support address, internal letter -> support address, customer letter -> normal address...).

## Template variable criteria: use named short fields, do not cling to a single variable

**Early plan**: keep only one `{{content}}` in the whole template, reasoning that multiple variables easily trigger errors.
**Field correction**: **named short fields are better**, 2–3 for external letters (e.g. `{{name}}`, `{{needType}}`), 6–8 for internal letters (name/company/contact/need/message/source/time etc.). Reasons:

1. A high fixed-text ratio with short variable fields matches reviewers' requirement on "variable: text ratio" (cramming a long paragraph into one variable looks more like a template shell and is more likely rejected).
2. Rendered layout is controllable: each field knows which cell it belongs to; one long-text variable will not warp the whole table.
3. `TemplateData` field names must match template variables **exactly**; one extra or missing field gives `WrongContentJson` or a missing variable — so field names should be short, listed, and checkable alignment-wise.

**Three discipline rules for variable values**:
- HTML-escape before passing (a customer's message may contain `<`).
- Variable values must be "definite and closed": e.g. use a fixed Chinese channel phrase + on-site path for the source field, **do not stuff a full URL / domain / `://`** (reviewers are sensitive to "indefinite variable values").
- Keep one legacy field name in code for compatibility (e.g. also pass `content`), so switching templates does not immediately blow up.

## Template HTML constraints (email client compatibility)

- **Table layout + all inline styles**. Outlook does not support flex/grid/partial border-radius; Gmail strips `<head>` CSS and **inline SVG**.
- **No external/remote resources**. Gmail does not load remote images by default; QQ/enterprise mail even hide images and show a yellow bar at the top for **unknown senders** (see below).
- **<=400KB**, UTF-8.
- **Use `white-space:nowrap` only for key phrases**: for elements that must never wrap, like "logo text / brand phrase"; body text always allowed to wrap naturally. nowrap everywhere causes horizontal overflow and clipped content on narrow screens.
- **Narrow screens rely on "semantic line breaks", not "hard wraps"**: split a tagline into two phrases each with nowrap, so it breaks into two lines at the phrase boundary — much better looking than breaking in the middle of a word.
- **Check tag open/close counts before submission** (table/tr/td/div/span/a, each opened = closed), faster and more accurate than eyeballing.

## LOGO: from base64 PNG to pure CSS (a complete pitfall chain)

Evolution order, do not skip steps:

1. **inline SVG** -> stripped by Gmail, an empty box. X
2. **Embedded data-URI PNG (base64)** -> works in most clients and can be pixel-aligned to the site brand. OK. But two problems remain:
   - **QQ Mail does not load images from unknown senders**: the logo shows a blank placeholder;
   - A yellow bar at the top: "This email may involve financial or account security; **some images have been hidden for you**".
3. **Pure CSS drawing (nested tables drawing geometric shapes)** -> **zero images in the whole email**, so the yellow bar's trigger condition ("images hidden") does not apply. OK. Cost: templates must be resubmitted for review.

**Two mandatory pitfalls of drawing a LOGO in pure CSS**:

- **Geometric proportions must be measured in pixels, not eyeballed**: enlarge the original logo image to 144px and measure pixel by pixel (background side length, white-frame outer diameter/border thickness/radius, shape arm length/thickness, gap between shape and white frame, four-side margins), then divide by 4 to convert to the 36px display size. **"Whether there is a gap" decides whether the shape looks right, more critical than line width** — a cross filling the inner frame becomes a grid-like character, completely different from the original logo.
- **Nested tables must write `align="center"` themselves**: `td { text-align:center }` only affects inline content, not block-level tables; the inner box will stick to the top-left.

**Verification method (reusable)**: make a white-pixel mask of both the original image and the rendered result and compute IoU — the first version that looked "close enough" by eye had IoU only **0.09**, after correction **0.932**; even harder is measuring each dimension and comparing value by value against the original. Reporting only "looks good" equals not verifying at all.

## Hard platform environment-variable limits (known only after hitting them)

- **Some edge platforms reject environment-variable values containing spaces/newlines/tabs**, erroring out directly. So combinations like `MAIL_FROM` ("address + display name") can only hold the **bare address**; the display name is added by code at runtime (`mailCfg()` detects "address only" and automatically adds `Brand Name <address>`), so the recipient still sees the brand name.
- **Check only "Production" in the effective scope**, not the preview environment — preview does not send mail, so there is one fewer place that can read the key.
- **Batch import is supported**: paste multiple lines of `KEY=VALUE` at once, auto-split into entries, much faster than one popup at a time.

## Key and credential discipline

- **Never use the main account key**: the main account key = control of all cloud resources, a leak cannot be quickly contained. Use a **sub-account + a single-product preset policy** (e.g. `QcloudSESFullAccess`).
- The sub-account gets **only "programmatic access"** checked (a leak still cannot log into the console).
- **Do not check "automatically manage API keys"**: checking it allows that sub-account to create new keys itself, so deleting the leaked pair still does not fully contain a leak.
- **Do not configure IP access restrictions**: edge-function egress IPs are not fixed; configuring this causes **intermittent** send failures (the worst failure shape).
- **Keys travel only two paths**: password manager -> paste directly into the platform console's environment variables. **Never paste into chat, never write to a project file, never commit `.env`**. Appearing in a conversation counts as leaked (it lands in local session logs).
- **The platform CLI may write environment variables as a plaintext `.env` in the build directory**: the deploy script must list it among "build artifacts allowed to be cleared" and `unlink` it after deploy, logging an explicit line "deleted `.env` containing key".

## Sending reliability (the real cause of occasional 500s)

**Symptom**: leads with an email address occasionally hit `500 Internal Server Error`, retry succeeds.

**Root cause**: `await send two emails` makes the response wait for both; the two are **serial**, so durations add up; neither `fetch` has a **timeout**, so a slow provider API hits the cloud function execution cap and is killed (edge functions commonly have a 30s cap). Retry succeeds because the second time was not slow.

**Fix**:
1. Add **`AbortSignal.timeout(8000)`** to each `fetch`;
2. Change the two emails to **`Promise.allSettled` in parallel** (total duration = the max of one email);
3. Log **`err.stack`** in the outer catch — logging only the message makes occasional errors impossible to locate.

**Architecture constraint**: edge/serverless cloud functions **mostly do not support `context.waitUntil`** (continue background work after responding), so you can only "wait synchronously + parallelize + per-email timeout" to minimize risk; do not expect background async.

## Hard sending-volume rules (must read before scaling)

- A new sending domain starts at the **lowest reputation tier** (e.g. tier 1 = 500/day), dynamically raised/lowered by delivery quality; **upgrades immediate, downgrades next day**.
- **Normal sending (per-email API) over quota = that send fails outright**; only batch jobs queue and defer. The lead chain uses the per-email API, so hitting the cap is a direct business failure — add retry/degradation on the sending side before scaling.
- Tier up/down and blocking judgments almost all have a prerequisite of "daily sends > 300": **below 300 emails/day this whole rule set does not trigger**, so the MVP does not need engineering for it.
- **Transactional and marketing must be two separate streams** (different subdomain / provider / IP): marketing complaints pollute sending-domain reputation and drag critical mail like order confirmations and password resets into spam. This is the same **separation principle** as "keep analytics separate per site", extended from analytics to sending infrastructure.
- **Marketing (EDM / new products / cart recovery) requires explicit opt-in + unsubscribe link**. Note: **cart recovery, though behavior-triggered, counts as marketing under both legal and platform interpretations**. If the form only has privacy policy / cookie consent and no "willing to receive email" checkbox, **add it before any bulk outreach**.
- **Do not confuse tracking statistics with callback URLs**: only want to see open/click rates -> use the provider's built-in tracking stats (insert pixels / rewrite links, no endpoint needed); need email events collected into your own backend and tied to leads -> only then do you need a callback URL (self-built endpoint + auth + dedup). Open rates are naturally low (recipients that do not auto-load images are not counted).

## Second channel: enterprise messaging group-bot (recommended in parallel)

- **Value**: bypasses anti-spam and image blocking, real-time, and colleagues are already in the group. Email is for customers, group notification is for ourselves; the two legs do not depend on each other.
- **Pitfall**: from some version, enterprise messaging renamed "group robots" to "message push"; not finding "group robot" in group settings is normal. Path: internal group -> top-right "..." -> Message Push -> Add -> get Webhook. **Internal groups only**.
- **Do not use "smart bot (API mode)" for one-way notifications**: it needs a long connection and custom signature verification/decryption — not worth it for pushing one message. A Webhook POST is enough.
- Code side: store the full Webhook address (including key) in an environment variable, validate prefix + key length, skip silently if not configured; completely independent from email in parallel, failure on one side does not affect the other.
- Phone numbers are **not segmented** in the group (easy to tap to dial), only segmented in the email body (avoiding anti-spam detection of 11 consecutive digits).

## Delivery self-check and wording discipline

- **Console test send != chain acceptance**. The console only verifies: domain verification, sending identity, template rendering, whether SPF/DKIM/DMARC are in effect (inbox vs spam). It **cannot verify**: API signature, environment variables, cloud-function routing, whether the two emails are mapped backwards. Real acceptance = status endpoint `ready:true` + simulate a real lead and check receipt.
- **Three risks that cannot be eliminated must be stated honestly**: a new sending subdomain has zero history (Gmail/Outlook have an observation period), shared-IP-pool reputation is not under our control, and the recipient has no interaction history with the sender. These are matters of time, fixable only by low-volume real sending — **do not suddenly bulk-send**.
- **Fallback order: **store the lead first, send email second**. A send failure only logs, does not affect the main flow; even if the customer throws all emails into spam, the backend still sees them.
- **Never tell the customer "check your spam folder"**. The success panel already clearly says "request received"; proactively mentioning "may be in spam" exposes internal operations problems to the customer and implies the product is unreliable. **Email delivery is a bonus, not a promise to the customer; work hard technically, and explain not one extra word in the customer-facing wording.
- **Two routes for the enterprise mailbox domain allowlist**: the admin-side "email allowlist" is usually a paid premium feature (annual fee), not bought in the MVP; instead add the sending domain in **member-side personal settings**. State the limitations: personal allowlist only applies to that mailbox, personal blocklist has higher priority, and admin-side keyword filtering may bypass the allowlist.

## Calibration record (plan vs reality)

| Original plan | Field correction |
|---|---|
| Logo as inline SVG (vector, no image dependency) | Gmail strips SVG -> changed to embedded data-URI PNG |
| Embedded base64 PNG is foolproof | QQ Mail hides images from unknown senders + yellow bar -> changed to **pure CSS drawing, zero images in the whole email** |
| Keep only one `{{content}}` variable as safest | Changed to **named short fields** (2–3 external / 6–8 internal), field names matching TemplateData exactly |
| Pick template by recipient allowlist | Changed to **explicit `internal` boolean**, allowlist only as fallback when absent |
| Attach MX to sending subdomain to receive mail | Sending subdomain has no MX; all replies go through `Reply-To` |
| List fields in email for customer to fill | No "auto-complete" in MVP; if done later, "only ask fields genuinely empty" |
| Deploy script conveniently refreshes sitemap/lastmod to today | Mechanical dates judged untrustworthy by search engines -> update only on real content changes (see `02`) |
| Enable tracking stats before scaling | Before scaling there is a full hard constraint set of "reputation tier + daily cap"; below 300/day it does not trigger, MVP need not touch it |

## Reuse checklist for a new site

1. Pick a provider (by where the customer is) -> create a **separate sending subdomain** (no MX, off the main domain's CNAME).
2. Configure SPF / DKIM (both key lengths) / DMARC (`p=none`), verify four `Status: true` via the identity-query API.
3. Build A/B templates (external / internal), use **named short fields** for variables, prefer a pure-CSS logo, fall back to embedded PNG.
4. Sending code: `templateId` + `templateIdInternal` + **explicit `internal` boolean**; two `fetch` calls in parallel + 8s timeout + log `err.stack`.
5. Store the lead before sending; skip silently when the key is not configured.
6. Add enterprise messaging "Message Push" Webhook as the second channel.
7. Keys go through console environment variables; deploy script cleans CLI-generated `.env`.
8. Acceptance goes through the status endpoint + a real lead; do not take a console test send as the conclusion.
