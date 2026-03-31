# ONETOO.com.au SEO & CRO Optimization

Systematic SEO and CRO improvements for [ONETOO.com.au](https://www.onetoo.com.au), following the [autoresearch](https://github.com/karpathy/autoresearch) methodology of constrained scope, single-metric optimization, and disciplined experimentation.

## Repository Structure

```
.
├── program.md                      # Strategy document (autoresearch-style brief)
├── results.tsv                     # Experiment tracking log
├── seo/
│   ├── structured-data.json        # Schema.org JSON-LD for all key pages
│   ├── meta-tags.html              # Optimized meta tags for every page
│   └── technical-seo.md            # Technical SEO checklist
├── cro/
│   ├── conversion-optimization.md  # CRO strategy + 7 experiment plans
│   └── cta-components.html         # Webflow-ready CTA & conversion components
└── README.md
```

## Quick Start

1. Read `program.md` for the overall strategy and target keywords
2. Implement SEO changes from `seo/` directory (structured data first, then meta tags)
3. Implement CRO changes from `cro/` directory (quick wins first)
4. Log every change in `results.tsv` with baseline + result metrics
5. Keep improvements, revert failures

## The Experiment Loop

```
IDENTIFY → HYPOTHESIZE → IMPLEMENT → MEASURE → LOG → DECIDE → REPEAT
```

One change at a time. One metric per experiment. Keep or revert. Never stop.
