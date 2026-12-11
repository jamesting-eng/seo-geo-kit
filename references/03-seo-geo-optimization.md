# SEO / GEO Optimization (on-page + for AI search)

## One-line positioning

GEO (Generative Engine Optimization — optimization for AI search such as AI Overview / ChatGPT / Perplexity) **from Google's official standpoint is still SEO fundamentals**, not a separate discipline. Do traditional SEO solidly and make content citable by AI, and you have covered GEO. Do not believe the "special techniques" circulating in communities — most are explicitly judged ineffective by Google.

> Primary source (must cite): Google's "AI optimization guide" — "Optimizing for generative AI search is still SEO". Evidence that llms.txt is not a citation lever comes from public statements by Mueller / Illyes, SE Ranking's 300k-domain study, and OtterlyAI log audits.

## Quantitative basis (why it is worth doing; public industry data as directional reference)

| Signal | Data | Source |
|---|---|---|
| AI Overviews coverage | 1.5 billion users/month, 200+ countries | Google |
| AI-referred session growth | 527% (Jan–May 2025) | SparkToro |
| ChatGPT weekly active / Perplexity monthly queries | 900 million / 500 million+ | OpenAI / Perplexity |
| Brand mentions vs. backlinks | Correlation with AI visibility about **3x** that of backlinks (YouTube mentions ~0.737 strongest, Reddit/Wikipedia high, Domain Rating only ~0.266) | Ahrefs Dec 2025 (75k brands) |
| Platform overlap | Domains cited by both ChatGPT and Google AIO for the same query: only **11%** | Industry research |

-> Conclusion: platform differences are significant, **per-platform optimization is necessary**; a brand needs "entity presence" on multiple platforms, but do not farm mentions (Google explicitly rejects mention-farming).

## on-page SEO fundamentals

- **Title / description**: unique per page, containing genuine intent terms, no stuffing.
- **Structured data (JSON-LD)**: mark up organization, product, article, FAQ, breadcrumbs with `application/ld+json`. This is a standard signal consumed by both AI and regular crawlers.
- **Clear semantics**: short paragraphs, layered subheadings, use lists. Make "one paragraph independently answer one question".
- **Crawlable**: `robots.txt` allows, `sitemap.xml` correct, no login wall blocking rendering.

## GEO practical framework (actionable audit checklist, absorbed from general GEO methodology)

> Position unchanged: GEO is still SEO fundamentals, and the "myth-busting table" below holds. The following turns "making content citable by AI" into executable actions and incorporates all quantitative criteria of the general GEO audit framework.

### 0. Myth-busting table ("optimizations" explicitly rejected by Google primary sources)

| Community claim | Google's official stance | Recommended practice |
|---|---|---|
| You must stuff llms.txt | Not required, ineffective signal | Put a lightweight one, do not invest heavily |
| Rewrite content to please AI | Explicitly rejected | Write for humans, factually accurate |
| Farm brand mentions | Explicitly rejected | Do not touch |
| "Chunk" content for AI | Explicitly rejected | Segment naturally by semantics |
| Over-invest in structured data for AI | Explicitly rejected | Mark up normally by page type |
| AEO/GEO is a separate discipline | Still SEO | Do it as SEO fundamentals |

### 1. AI crawler accessibility (robots.txt)

AI crawlers **do not execute JavaScript** — titles, body text, and structured data must be server-rendered (SSR), not client-only, or AI gets an empty shell.

| Crawler | Owner | Purpose | Recommendation |
|---|---|---|---|
| `GPTBot` | OpenAI | ChatGPT web search | Allow |
| `OAI-SearchBot` | OpenAI | OpenAI search features | Allow |
| `ChatGPT-User` | OpenAI | ChatGPT browsing | Allow |
| `ClaudeBot` | Anthropic | Claude web | Allow |
| `PerplexityBot` | Perplexity | Perplexity search | Allow |
| `Bytespider` | ByteDance | Doubao / Douyin AI | **Allow recommended for domestic sites** (otherwise Doubao/Douyin cannot crawl) |
| `CCBot` | Common Crawl | Training data (often blocked) | Block as needed |
| `anthropic-ai` | Anthropic | Claude training | Block as needed |
| `cohere-ai` | Cohere | Cohere models | Block as needed |

**Recommendation**: allow `GPTBot / OAI-SearchBot / ChatGPT-User / ClaudeBot / PerplexityBot / Bytespider`; block training-type `CCBot / anthropic-ai / cohere-ai` as needed. CDN/WAF must also allow these UAs; do not put up a "human challenge page" that blocks crawlers (see `06-deployment-cdn.md`).

### 2. Passage-level citability checklist (with quantitative criteria)

- **Optimal passage length 134–167 words**, easy for AI to quote as a whole; **give the direct answer in the first 40–60 words**.
- Self-contained passages: each paragraph independently answers a question (AI quotes passages, not whole pages).
- Use "X is... / X refers to..." definition patterns; facts/data carry specific sources.
- Question-style subheadings (H2/H3 are literally questions users search).
- FAQ structures, comparison tables, ordered/unordered lists help citation.
- Author byline + publish/update dates (especially important for YMYL topics).
- Avoid: large unstructured text blocks, baseless opinions, conclusions buried inside paragraphs.

### 3. Per-platform differences (same site, different AI sources differ)

| Platform | Main citation sources | Optimization focus |
|---|---|---|
| **Google AI Overviews** | top-10 ranking pages (~92%, but 47% from below rank 5) | Traditional SEO + passage optimization |
| **ChatGPT** | Wikipedia (47.9%), Reddit (11.3%) | Entity presence, authoritative sources |
| **Perplexity** | Reddit (46.7%), Wikipedia | Community validation, discussions |
| **Bing Copilot** | Bing index, authoritative sites | Bing SEO + IndexNow |

-> A brand needs entity presence on multiple platforms (encyclopedia/social/forum mentions), but **do not farm mentions** (Google explicitly rejects mention-farming).

### 4. llms.txt (provide lightweight, not a switch)

- Still optional: Mueller / Illyes state Google has no plan to consume llms.txt; SE Ranking's 300k-domain study and OtterlyAI log audit (only 0.1% of AI traffic hits `/llms.txt`) corroborate it is not a citation lever.
- **But**: if the site has developer documentation, llms.txt helps AI coding agents (Cursor / Continue / Claude Code) load docs, so it is worth placing; and it costs nothing, so treat it as an option.
- Format (at root `/llms.txt`, Markdown):

```
# Site title
> One-line intro

## Main sections
- [Page title](https://example.com/path): description
- [Another page](https://example.com/other): description

## Optional: key facts
- Fact 1
- Fact 2
```

### 5. Quantitative audit criteria (third-party heuristics, not Google hard metrics)

> The following weights come from third-party GEO audit frameworks (claude-seo / AEO research), for **self-checking strengths and weaknesses**, **not equal to Google's ranking formula**. Google's official position remains "GEO is SEO fundamentals".

| Dimension | Weight | Strong signals |
|---|---|---|
| Citability | 25% | 134–167 word self-contained passages, answer in first 40–60 words, facts with sources, definition patterns, unique data points |
| Structural readability | 20% | Clear H1->H2->H3, question-style subheadings, 2–4 sentence short paragraphs, comparison tables, FAQ |
| Multimodality | 15% | Pages with images/video/infographics are selected **156%** more often |
| Authority & brand | 20% | Byline + credentials, publish/update dates, cite primary sources, Wikipedia/Wikidata entity, Reddit/YouTube/LinkedIn mentions |
| Technical accessibility | 20% | SSR (AI does not run JS), robots allowance, llms.txt, RSL 1.0 |

### 6. Quality test (Who / How / Why) + AI content policy

- **Who**: who wrote it — byline where readers expect it, YMYL (medical/finance/safety, expanded in Sep 2025 to politics/society) must have an author background page.
- **How**: how it was written — AI-assisted content must be disclosed honestly (when readers would reasonably ask).
- **Why**: why it exists — "help people" rather than "harvest search clicks".
- **Self-check red lines**: writing to pad word count, forcing into a field without expertise, faking update dates, mass-producing content for "freshness".
- **AI content policy (operational trigger, not a compliance verdict)**: generative AI content is allowed in itself, but used for **large-scale low-quality pages = spam** (QRG §4.6.5/§4.6.6); e-commerce AI-generated product images must carry IPTC `DigitalSourceType: TrainedAlgorithmicMedia`, AI-generated titles/descriptions must be labeled separately in the feed.

### 7. Self-check output (GEO-ANALYSIS key points, 10 items)

Check one by one, list specific fixes for anything failing:

1. GEO-readiness score XX/100
2. Per-platform breakdown (Google AIO / ChatGPT / Perplexity scores)
3. AI crawler allowance status (which allowed/blocked + robots directives)
4. llms.txt status (present, format, recommendation)
5. Brand mention analysis (Wikipedia/Reddit/YouTube/LinkedIn presence)
6. Passage-level citability (mark 134–167 word blocks)
7. SSR check (JS dependency analysis)
8. Top 5 highest-leverage changes
9. Structured data recommendations (Article / Organization / Person etc.)
10. Content rewriting recommendations (specific passages)

### 8. Landing content forms (field-proven, easy for AI to cite and for humans to convert)

- **Q&A / comparison short pieces**: titles are literally questions users search ("How to choose X?", "A or B? One article makes it clear"), body gives directly citable conclusions plus a comparison table. AI loves to extract these.
- **Structured data types**: Organization (@graph with Service / Product), FAQPage, HowTo, AboutPage, Product. Choose by page type, JSON-LD must be `JSON.parse`-legal (validate before deploy, do not just look at rendering).
- **Brand knowledge card page**: centralize AboutPage / Organization / multiple Services as the authoritative source for AI to cite the brand; homepage gives the entry.
- **Data-driven blog list + on-site search**: the list reads `posts.json` and renders automatically, plus an on-site search box; each article links back to product pages (giving AI clues and humans a lead path). See `04-blog-content.md`.

### 9. Strategic calibration (the domestic main battlefield has changed)

- **No longer Baidu dominating alone**: field testing shows Baidu declining; the domestic main battlefield is now WeChat / Xiaohongshu / Douyin + AI search (Doubao / Yuanbao / Kimi / Wenxin). Still do SEO fundamentals (indexing / structured data), but put content distribution emphasis on AI-search citability + social image-text (prepare image-text templates and a brand keyword list, operations publish on the platforms).
- **GEO is not "write another article", it is "rewrite existing content to be citable"**: rewriting around real questions and adding FAQ / HowTo structured data is more cost-effective than piling on new articles.

### 10. Forward-looking (not mandatory, watch the evolution)

- **RSL 1.0** (Really Simple Licensing, backed by Reddit/Yahoo/Medium/Cloudflare/CC etc.): machine-readable AI licensing terms, optional to watch.
- **WebMCP / UCP** and other "site <-> AI agent direct connection" standards are early; not mandatory yet, watch their progress.

### 11. Optional external loop: real visibility verification + rewriting execution (absorbed from general `seo-geo`, included under "install-and-use")

> Sections 1–9 above are **on-site static audit** (whether the content itself is easily citable by AI). The two below are **off-site executable loops**: (1) actually look at what AI engines currently return (field test, not just audit); (2) turn "should rewrite" into "rewritten by stages". Neither is a duplicate; they are the two legs of on-site audit.
>
> **Key stance**: the external capabilities they depend on (DataForSEO MCP connector / FLOW skill and command) **can be installed locally by the user** and are simply not loaded by default — that is **not a reason to exclude them**. The skill only judges inclusion criteria: (1) duplicate of an existing item -> exclude; (2) disproven by practice -> exclude. Neither applies here, so they are included as "optional enhancement paths" with their enablement prerequisites noted.

#### 11.1 Real GEO visibility field test (optional, requires DataForSEO MCP connector)

If the **DataForSEO MCP connector** is installed and loaded locally, add a layer of "external field testing" on top of on-site audit, answering "how does AI actually present your site content right now":

- `ai_optimization_chat_gpt_scraper`: input a target query and see what ChatGPT's web search **actually returns** (whether this site is hit, which passage cited) — a harder real-visibility check than "passage citability scoring".
- `ai_opt_llm_ment_search` + `ai_opt_llm_ment_top_domains`: cross-AI-platform **brand mention tracking** (which domains are being cited, what share is ours), echoing section 3's "brand needs entity presence on multiple platforms".

> When the connector is not installed: on-site audit is still output in full; just mark "external field test pending integration" in self-check items 5/8, **not blocking delivery**. Once installed, it automatically strengthens the result.

#### 11.2 Rewriting execution workflow (optional, requires FLOW skill/command)

If the **FLOW framework** skill is installed locally (providing `/seo flow optimize <url>`), upgrade section 7 item 10's "content rewriting recommendations" into an executable **21-stage evidence-driven rewrite**: FLOW's 21 optimize-stage prompts add "passage-by-passage rewriting execution" after the GEO audit (passage citability + structural analysis); the two complement each other — the audit identifies "what to change", FLOW delivers "how to change it properly".

> When FLOW is not installed: section 7 item 10's manual rewriting recommendations are still given, not blocking. Once installed, the 21-stage flow can be run in one command.

## Multi-site notes

- Each site **reports its own** (see `02-search-console-submission.md`): do not create one GSC property for two sites, do not share a sitemap.
- Brand narrative is unified but content is per-site: different sites of the same brand talk about different product lines; avoid mutual content copying causing self-competition.

## Reuse checklist for a new site

1. Add JSON-LD to each page (organization/product/article by page type).
2. De-duplicate titles/descriptions, remove stuffing.
3. Rewrite key pages by "one passage answers one question" (answer in first 40–60 words, passages 134–167 words).
4. Place one `llms.txt` (lightweight, pointing to key pages), do not fetishize it.
5. robots.txt allows GPTBot/ClaudeBot/PerplexityBot/Bytespider etc.
6. Confirm GSC/Baidu properties are isolated per site.
7. On the deployment side pass `06-deployment-cdn.md` prerequisites first (HTTPS / SSR / crawler allowance / robots·sitemap reachable at root).
