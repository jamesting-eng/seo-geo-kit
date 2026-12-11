# Blog Content Pages (programmatic SEO + lead-capture loop)

## Role of blog pages

The blog is not there to "look professional"; it is the **entry point for content acquisition**: use articles answering real questions to bring search traffic to the site, then channel that traffic into lead capture (form / consultation). It has a different job from hard-sell pages (homepage / product pages) and should be operated separately.

## Lead-capture loop (the fundamental reason for doing a blog)

```
Blog article (answers a real question, brings search traffic)
   -> In-page CTA / anchor jump to the lead form
   -> Form submission triggers an automated confirmation email (see 05 Email)
   -> Internal notification routed to the acquisition team
   -> Human follow-up by chat / phone
```

First-party tracking (see `01-analytics-tracking.md`) is responsible for computing the conversion rate of this whole chain: "which article brought in the inquiry". This is something Baidu/GA alone cannot do.

## Content writing (pitfall: do not use engineering jargon)

- The target reader **may not be a professional**. Many customers describe needs at the level of "I want to make an XX product", not engineering language like "core parameter list" or "production scale".
- Write articles in language a real person understands, explaining how the product helps the user bring an idea to life — do not pile on jargon to seem sophisticated.
- Business-logic self-check: if a customer already has the sensor list and suppliers lined up, they are probably assembling their own R&D team; **the value of outsourcing is precisely to fill the gap for those "not yet at that stage"**. So neither blog nor email should assume the customer is an expert.

## Programmatic SEO (scaled output)

- Build a content matrix around "users' real questions": one article per question, with the title being the question.
- Templated article structure (subheadings + lists + one passage answering one question), which helps GEO citation (see `03-seo-geo-optimization.md`).
- A new site can first publish 10–20 high-frequency questions, then supplement on a rolling basis.
- The list page reads `posts.json` for data-driven rendering plus an on-site search box; each article links back to the corresponding product page, leaving clues for both AI and humans.
- Attach structured data by page type (list: Article summaries; article: FAQPage / Article; knowledge card: AboutPage); validate `JSON.parse` legality before deploy.

## Separation from hard-sell areas

- Blog = educate/attract; product page / homepage = convert. Keep the copy tone and CTA strength separate for the two types.
- CTAs inside blog posts should be natural ("Want to turn this idea into a product? Let's talk"), not forced sales pitches.

## Reuse checklist for a new site

1. Add a `/blog` route + article template on the new site (structured data using Article/FAQ JSON-LD).
2. Embed an anchor CTA in articles jumping to the lead form (`#leadForm`), carrying UTM attribution parameters.
3. Connect first-party tracking; the panel shows "article -> lead" conversion in a separate tab.
4. Update the sitemap and resubmit (see `02-search-console-submission.md`).
