---
name: etsy-niche-demand-research
description: Find and validate Etsy niche opportunities with long-tail keyword expansion, competitor selection, review mining, evidence grading, and opportunity scoring. Use when the user asks how to find Etsy small niches, long-tail keywords, product demand, competitor picks, Etsy SEO opportunities, digital/POD/custom product ideas, or wants a repeatable Etsy niche research workflow.
---

# Etsy Niche Demand Research

## Purpose

Use this skill to turn broad Etsy categories into narrow, evidence-backed niche opportunities. The goal is not to find products nobody sells; it is to find buyer tasks with proven demand, specific search language, imperfect competitors, manageable delivery, and controllable IP/compliance risk.

Default language is Chinese unless the user asks otherwise. Keep conclusions business-first: what to do, why, what evidence supports it, and what to verify next.

## Core Principle

Work from user task to keyword to competitor to product angle:

```text
Niche opportunity = broad category demand x clear audience x specific use case x purchase intent x competitor gap
```

Do not treat high search volume as an opportunity by itself. A useful niche usually has:

- Real search behavior: Etsy autocomplete, Etsy Marketplace Insights, eRank/Koalanda/Marmalead, Google Trends, Pinterest, or marketplace evidence.
- Clear buyer task: gift, memorial, wedding, organization, personalization, learning, decor, identity, hobby, or event preparation.
- Purchase intent: words such as `gift`, `personalized`, `custom`, `template`, `printable`, `pattern`, `kit`, `for mom`, `for teacher`, `wedding`, `nursery`.
- Enterable competition: active sellers prove demand, but results are not fully dominated by mature brands or low-price clones.
- A defensible angle: better design, clearer instructions, faster delivery, deeper personalization, better bundle, stronger mockups, or narrower audience fit.

## Workflow

### 1. Define Scope

Clarify or infer:

- Target marketplace: Etsy by default; note if Amazon, TikTok, Pinterest, or independent site evidence is also needed.
- Product form: physical product, POD, digital download, Canva template, pattern/PDF, handmade/custom service, or mixed.
- Target market: US by default unless the user specifies otherwise.
- Risk tolerance: avoid obvious trademark, celebrity, sports event, movie/game/cartoon, and fan-art terms unless the user explicitly asks for risk screening.

If the user only asks for a method, provide the SOP without live research. If the user asks for current opportunities or specific data, verify live sources before quoting current numbers.

### 2. Build A Seed Map

Create seed terms from seven buckets:

- Product base: `wall art`, `necklace`, `planner`, `crochet pattern`, `wedding sign`, `sticker`.
- Audience: `mom`, `teacher`, `new nurse`, `bride`, `dog mom`, `ADHD adults`, `first apartment`.
- Occasion or relationship: `birthday`, `anniversary`, `memorial`, `graduation`, `bridesmaid`, `housewarming`.
- Use case: `nursery decor`, `daily routine`, `grief keepsake`, `meal planning`, `beginner tutorial`.
- Style: `boho`, `farmhouse`, `minimalist`, `gothic`, `coquette`, `cottagecore`, `retro`.
- Customization: `name`, `birthstone`, `photo`, `portrait`, `coordinates`, `date`, `song lyrics` with copyright caution.
- Delivery format: `printable`, `PDF`, `Canva template`, `SVG`, `PNG`, `digital download`, `kit`.

Read `references/keyword-workflow.md` when doing actual keyword expansion or producing a keyword table.

### 3. Expand Long-Tail Keywords

Use multiple sources and mark the source for each term:

- Etsy search autocomplete for buyer language.
- Etsy result pages and listing titles/tags for marketplace language.
- Etsy Marketplace Insights and Seller Handbook trend reports for official trend context.
- eRank, Koalanda, Marmalead, or similar tools for search volume, competition, CTR, and sales proxies.
- Buyer reviews for emotional language and unmet needs.
- Reddit, Pinterest, TikTok, Google Trends for external demand language, not standalone sales proof.

Normalize spelling, remove duplicates, and group by buyer task rather than only by product name.

### 4. Filter Keywords

Score each keyword 1-5 on:

- Demand signal: search/tool/trend evidence exists.
- Purchase intent: buyer appears close to buying, not just browsing.
- Specificity: audience, scene, occasion, or format is clear.
- Competition entry: enough sellers prove demand, but not all results are mature or identical.
- Differentiation: there is room for better product, design, bundle, personalization, or instructions.
- Risk control: low trademark/IP/compliance/fulfillment risk.

Advance keywords that have at least moderate demand, clear purchase intent, and one concrete angle to improve existing offers. Reject broad, vague, trend-only, or IP-risk terms.

### 5. Select Competitors

For each shortlisted keyword, select 10-20 listings split into:

- Demand proof competitors: bestsellers, recent reviews, strong favorites, visible traction, or repeated appearance across related searches.
- Benchmark competitors: strong title, main image, offer structure, pricing, personalization, reviews, or delivery promise.
- Gap competitors: some traction but weak design, unclear instructions, thin personalization, slow delivery, missing format, weak mockups, confusing bundle, or review complaints.

Do not only choose the first search result. Include results around positions 5-30 and small/mid sellers that still show activity, because they better represent an enterable market.

Read `references/competitor-workflow.md` when producing competitor tables, review-mining notes, or opportunity scores.

### 6. Mine Reviews And Listings

For each competitor cluster, extract:

- Why buyers purchased.
- Who the buyer bought for.
- What occasion or pressure triggered the purchase.
- What they praised.
- What disappointed them.
- What they wished was easier, clearer, faster, more personal, or better designed.

Turn review language into buyer-task phrases and long-tail keyword variations.

### 7. Decide The Opportunity

Summarize each opportunity as:

```text
Buyer task:
Target niche:
Evidence:
Competitor gap:
Product angle:
Listing angle:
Risk:
Next validation:
```

Prefer 1-2 low-risk tests over many speculative ideas. For Etsy, useful first tests are often digital/PDF/template/POD/customized variants before committing to heavy inventory.

## Evidence Rules

Classify evidence:

- `confirmed`: official Etsy source, directly observed listing/review/search page, tool export, or saved source link.
- `market proxy`: eRank, Koalanda, Marmalead, Google Trends, Pinterest Trends, SellerSprite, public marketplace pages.
- `social signal`: Reddit, TikTok, Pinterest comments, YouTube, blogs, forums.
- `hypothesis`: inferred from adjacent demand or buyer-task logic.

Do not say "verified" unless the source was opened, read, or directly inspected in the current run. If Etsy MCP or authenticated tools are unavailable, say so and use public evidence instead.

## Output

For quick answers, use:

```text
结论：
推荐长尾词：
为什么这些词有需求：
竞品怎么选：
可切入缺口：
风险：
下一步验证：
```

For formal research, output:

- Keyword table with source, demand signal, intent, competition, risk, and action.
- Competitor table with listing links, product form, price, review/traction signals, strengths, weaknesses, and gap.
- Final shortlist with score and recommended first test.

## Guardrails

- Avoid trademark/IP traps such as Disney, Pokemon, Taylor Swift, Olympics, World Cup, brand names, sports teams, and celebrity names unless doing risk screening.
- Do not recommend copying designs, photos, titles, tags, or protected artwork.
- Do not overclaim sales from favorites, badges, or review counts; call them demand proxies.
- Do not connect to Etsy APIs, update listings, or perform mutable marketplace actions unless the user explicitly approves.
- If modifying project artifacts, check git status first and remind the user to commit after a complete deliverable.
