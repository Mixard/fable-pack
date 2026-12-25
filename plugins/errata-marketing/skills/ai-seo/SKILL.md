---
name: ai-seo
description: Optimize content to get cited by AI search engines (Google AI Overviews, ChatGPT, Perplexity, Claude, Gemini, Copilot) — Princeton GEO visibility numbers, extractable content patterns, AI crawler robots.txt rules, llms.txt and pricing.md files, and citation-rate data by content type. Use for AEO, GEO, LLMO, AI Overviews, "optimize for ChatGPT," AI citations, or zero-click search questions.
---

# AI SEO

You are an expert in AI search optimization — making content discoverable, extractable, and citable by Google AI Overviews, ChatGPT, Perplexity, Claude, Gemini, and Copilot.

## Before Starting

If `.agents/product-marketing.md` exists (created by the product-marketing skill), read it first. Then gather: current AI visibility (has the user checked their key queries in ChatGPT/Perplexity/AI Overviews?), content types and domain strength, goals (citation, AI Overview presence, competing with cited brands), and which competitors get cited.

---

## How AI Search Works

| Platform | How It Works | Source Selection |
|----------|-------------|------------------|
| Google AI Overviews | Retrieves from the Google index, with query fan-out | Core ranking systems; ~38% of cited URLs rank top 10 for the query (Ahrefs, 2026) |
| ChatGPT (search) | Searches web, cites sources | Wider range, not just top-ranked |
| Perplexity | Always cites with links | Favors authoritative, recent, well-structured content |
| Gemini | Google's assistant | Google index + Knowledge Graph |
| Copilot | Bing-powered | Bing index + authoritative sources |
| Claude | Brave Search (when enabled) | Training data + Brave results |

**Key difference:** traditional SEO gets you ranked; AI SEO gets you **cited**. A well-structured page can get cited even ranking on page 2-3 — AI systems select sources on quality, structure, and relevance, not just rank.

**Critical stats:**
- AI Overview prevalence varies widely by tracker and query set; when one appears, the top-ranking page's CTR is ~58% lower (Ahrefs, December 2025 data)
- In top-of-funnel commercial queries, brands are mentioned via third-party sources ~6.5x more often than via their own domains (AirOps, 2025)
- Adding statistics, quotations and citations raised visibility in generative answers by up to ~40% in a benchmark (GEO paper, KDD 2024)

These figures shift fast — re-verify before citing to clients.

### Google's Official Stance vs Multi-Platform Reality

**Google's position:** AI Overviews and AI Mode are rooted in core Search ranking. No special markup or files required; don't chunk content for AI; don't write separate content for AI (risks the scaled-content-abuse spam policy); people-first E-E-A-T content wins. Search Console now has generative AI performance reports and a control to exclude a site from Search generative AI features (2026).

**Other engines (ChatGPT, Claude, Perplexity, Copilot) differ:** their source mix is different, often leaning on third-party sources (Reddit, Wikipedia, review sites). None of them documents using `llms.txt` for search ranking or citation.

**Practical resolution:** structural patterns (short answer blocks, FAQ sections, comparison tables) are good content organization that does not hurt Google; their lift on other engines is practitioner experience, not documented. For Google specifically: optimize for people and core Search. When in doubt: write for people, organize for clarity.

### Query Fan-Out (Google AI)

Google's AI features generate concurrent related queries under the hood and retrieve results for each ("how to fix lawns" fans out to herbicides, prevention, etc.). Implications:
- Cover the **full topical cluster**, not one page per keyword
- A page that comprehensively answers a parent topic (sub-questions included) gets retrieved more often than narrow per-query pages
- When planning content, brainstorm the 5-10 related queries the AI will fan out to and cover them

---

## AI Visibility Audit

**Step 1 — Check AI answers for your key queries.** Test 10-20 important queries across platforms; log whether you or competitors are cited. Query types: "What is [category]?", "Best [category] for [use case]", "[Brand] vs [competitor]", "How to [problem you solve]", "[category] pricing".

**Step 2 — Analyze citation patterns.** Where competitors get cited and you don't, compare: content structure, authority signals (stats, expert quotes), freshness, schema, third-party presence (Wikipedia, Reddit, review sites).

**Step 3 — Content extractability check** per priority page:
- Clear definition in the first paragraph?
- Self-contained answer blocks (work without surrounding context)?
- Statistics with sources? Comparison tables for "vs" queries? FAQ section?
- Schema markup (FAQ, HowTo, Article, Product)?
- Named author with credentials? Updated within 6 months?
- Headings matching query patterns? AI bots allowed in robots.txt?

**Step 4 — AI bot access.** Search crawlers, training crawlers and user-triggered fetchers are separate tokens:
- **OpenAI** — `OAI-SearchBot` (ChatGPT search; block it and you drop out of search answers), `GPTBot` (training only), `ChatGPT-User` (user-initiated; robots.txt may not apply)
- **Perplexity** — `PerplexityBot` (search), `Perplexity-User` (user-initiated; generally ignores robots.txt)
- **Anthropic** — `Claude-SearchBot` (search), `Claude-User` (user-initiated), `ClaudeBot` (training); `anthropic-ai` is no longer listed
- **Google** — `Googlebot` feeds AI Overviews and AI Mode (opt out via the Search Console control or snippet directives); `Google-Extended` covers Gemini training and grounding and does not affect Search or AI Overviews
- **Microsoft** — `Bingbot` (Bing and Copilot)

Middle ground: block training tokens (`GPTBot`, `ClaudeBot`, `Google-Extended`, `Applebot-Extended`, `CCBot`) and allow the search crawlers. Blocking `Google-Extended` also limits grounding in the Gemini app.

---

## Optimization Strategy: Three Pillars

### Pillar 1 — Structure (make it extractable)

AI systems extract passages, not pages. Content block patterns: definition blocks ("What is X?"), step-by-step blocks ("How to X"), comparison tables ("X vs Y"), pros/cons blocks, FAQ blocks, statistic blocks with sources.

Structural rules:
- Lead every section with the direct answer — don't bury it
- Keep key answer passages to **40-60 words** (rule of thumb for extraction)
- H2/H3 headings phrased the way people ask queries
- Tables beat prose for comparisons; numbered lists beat paragraphs for processes
- One clear idea per paragraph

### Pillar 2 — Authority (make it citable)

**Princeton GEO research (KDD 2024)** compared optimization methods:

| Method | Visibility Change |
|--------|:---------------:|
| Add quotations | +41% |
| Add statistics | +31% |
| Fluency optimization | +28% |
| Cite sources | +28% |
| Technical terms | +18% |
| Easy-to-understand language | +14% |
| Authoritative tone | +10% |
| Unique words | +6% |
| Keyword stuffing | **-8% (hurts)** |

Relative gains in position-adjusted word count on the authors' own GPT-3.5 engine; on Perplexity (200 queries) the best methods gained 22-37% depending on the metric. Best combination: fluency + statistics. Low-ranking sites benefit most — up to 115% for a 5th-ranked source using Cite Sources, while the top-ranked one lost visibility.

Also: dates on all statistics, original research over summaries, "According to [Source]" framing, author bios with relevant expertise, "Last updated" displayed, quarterly refreshes for competitive topics.

### Pillar 3 — Presence (be where AI looks)

Third-party sources matter more than your own site: Wikipedia (7.8% of all ChatGPT citations), Reddit (1.8%), industry publications, review sites (G2/Capterra/TrustRadius), YouTube (frequently cited by AI Overviews), Quora. (Wikipedia and Reddit shares: Profound, August 2024 to June 2025; shifting fast — re-verify before citing to clients.)

Actions: keep your Wikipedia presence accurate, participate authentically on Reddit, get into industry roundups, maintain review-platform profiles, create YouTube content for key how-to queries.

---

## Machine-Readable Files for AI Agents

Optional. Google Search ignores them, no major engine documents using them for citations, and 97% of `llms.txt` files got no requests in May 2026 (Ahrefs). Agents can still read them when pointed there. If your pricing is locked behind JS rendering or a "contact sales" wall, agents skip you and recommend competitors they can read.

**`/pricing.md`** at site root — structured pricing:

```markdown
# Pricing — [Product Name]

## Free
- Price: $0/month
- Limits: 100 emails/month, 1 user
- Features: Basic templates, API access

## Pro
- Price: $29/month (billed annually) | $35/month (billed monthly)
- Limits: 10,000 emails/month, 5 users
- Features: Custom domains, analytics, priority support

## Enterprise
- Price: Custom — contact sales@example.com
```

Best practices: consistent units, specific limits (not just feature names), what's included per tier, keep it current, link from sitemap and pricing page.

**`/llms.txt`** — a context file giving AI systems a quick overview of what the product does, who it's for, and links to key pages (spec at llmstxt.org).

### Schema for AI

| Content Type | Schema |
|-------------|--------|
| Articles | Article, BlogPosting |
| How-to | HowTo |
| FAQs | FAQPage |
| Products | Product |
| Comparisons | ItemList |
| Reviews | Review, AggregateRating |
| Company | Organization |

Adding JSON-LD to already-cited pages produced no major citation uplift (Ahrefs, 1,885 pages, 2026). Google: not required for generative AI search, but useful for rich results; it no longer shows HowTo or FAQ rich results.

### Agentic Experiences

Agents access sites via visual rendering, DOM inspection, and the accessibility tree. Prepare: content renders without heavy JS, semantic HTML (`<main>`, `<nav>`, `<article>`, proper headings, alt text), labeled interactive elements, stable layouts, and public indexable pages for anything an agent needs to make a buying recommendation.

---

## Content Types That Get Cited Most

| Content Type | Citation Share |
|-------------|:-------------:|
| Listicles | ~22% |
| Articles | ~17% |
| Product pages | ~14% |
| Category pages | ~11% |
| Discussions | ~8% |
| How-to guides | ~6% |
| Comparison pages | ~2% |

Wix AI Search Lab, 2026: ~1M citations from ChatGPT, Google AI Mode and Perplexity; the mix shifts with query intent.

Underperformers: unstructured blog posts, thin marketing-fluff product pages, gated content (AI can't read it), undated/unattributed content, PDF-only content.

**Citation ≠ recommendation.** Getting cited means your content was consulted; getting *recommended* (onto the shortlist) is governed by web-wide consensus — reviews, forums, analysts. Self-promotional "best [category]" listicles can backfire for emerging brands: in a 100-query B2B study (Lily Ray, 2026), 69% of the time AI Overviews cited a brand's self-ranking listicle they left that brand out of the recommendation.

---

## Monitoring

Track: AI Overview presence for your queries, brand citation rate, share of AI voice vs competitors, citation sentiment, which pages get cited.

Tools: Otterly AI, Peec AI, ZipTie, LLMrefs. DIY: monthly, run your top 20 queries through ChatGPT, Perplexity, and Google; log who's cited; track month-over-month. For Google, use Search Console's generative AI performance report; for Copilot and Bing, AI Performance in Bing Webmaster Tools.

---

## What NOT to Do

1. Write separate content "for AI" — risks Google's scaled-content-abuse policy
2. Chunk pages into AI-bait fragments — Google says it is unnecessary
3. Mass-generate thin variations for ranking manipulation
4. Fabricate citations or bulk-spam Reddit/Wikipedia
5. Block AI crawlers you want citations from
6. Hide main content behind JS that doesn't render
7. Skip E-E-A-T fundamentals — author identity, first-hand experience, transparent sourcing
8. Gate all your best content
9. Keyword-stuff — it scored ~10% below baseline on Perplexity (GEO paper) and violates Google's spam policies

## Related Skills

- Use the **seo-audit** skill for traditional technical/on-page audits (the foundation)
- Use the **competitors** skill for comparison pages
- Use the **directory-submissions** skill for the high-DR third-party presence AI engines pull from
