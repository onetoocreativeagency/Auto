# ONETOO.com.au SEO & CRO Optimization Program

> Inspired by [karpathy/autoresearch](https://github.com/karpathy/autoresearch) methodology:
> constrained scope, single-metric optimization, autonomous iteration, simplicity preference, and disciplined rollback.

## About ONETOO

ONETOO is a Melbourne-based branding, design, and digital agency on the Mornington Peninsula. They are expert partners of Webflow, Shopify, Mailchimp, Klaviyo, and Google Ads. They help businesses turn compelling brands into unforgettable experiences.

- **Website:** https://www.onetoo.com.au
- **Platform:** Webflow
- **Location:** 18 Progress Street, Mornington, VIC, Australia
- **Services:** Brand Strategy, Branding & Identity, Web Design & Development (Webflow + Shopify), UX/UI Design, Digital Marketing (SEO, SEM, Google Ads)
- **Industries:** Professional Services, eCommerce, Consumer Goods, Real Estate, Hotels, Coffee, Property, Corporate, Mining, Healthcare, Arts + Music Festivals

## The Experiment Loop

Following autoresearch principles, every optimization follows this loop:

```
1. IDENTIFY   → Pick ONE metric to improve
2. HYPOTHESIZE → Form a clear hypothesis for the change
3. IMPLEMENT  → Make ONE change at a time
4. MEASURE    → Run for a fixed time window (1-2 weeks minimum)
5. LOG        → Record results in results.tsv
6. DECIDE     → Keep (improved) or Revert (no improvement)
7. REPEAT     → Never stop optimizing
```

## Primary Metrics

### SEO Metrics (optimize in this order)
1. **Organic traffic** (Google Search Console - clicks/impressions)
2. **Keyword rankings** for target terms (see below)
3. **Core Web Vitals** (LCP < 2.5s, INP < 200ms, CLS < 0.1)
4. **Indexed pages** (Search Console coverage)

### CRO Metrics (optimize in this order)
1. **Contact form submission rate** (primary conversion)
2. **CTA click-through rate** (engagement)
3. **Bounce rate** (engagement quality)
4. **Pages per session** (content depth)

## Target Keywords

### Primary (High Intent)
- branding agency melbourne
- design agency melbourne
- webflow agency australia
- shopify partner agency melbourne
- brand strategy agency melbourne

### Secondary (Service-Specific)
- property branding melbourne
- branding agency mornington peninsula
- webflow developer australia
- shopify website design melbourne
- UX UI design agency melbourne

### Long-Tail (Conversion-Focused)
- branding and web design agency melbourne
- webflow partner agency mornington peninsula
- shopify plus partner melbourne
- brand identity design melbourne
- ecommerce website design melbourne

## Simplicity Bias (Core Principle)

> An improvement from REMOVING complexity beats an equal improvement from ADDING complexity.

- If removing a section improves conversion, prefer that over adding a new one
- If simplifying copy improves engagement, prefer that over adding more content
- If reducing page weight improves Core Web Vitals, prefer that over adding optimization scripts
- Three clear CTAs beat ten competing ones

## Constraints

- All changes must be Webflow-compatible
- Never break existing functionality
- Every experiment is logged in `results.tsv`
- One change at a time per experiment
- Minimum 1-week measurement window per experiment
