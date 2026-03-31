# ONETOO.com.au - Technical SEO Checklist

## Priority 1: Critical (Implement Immediately)

### Structured Data (Schema.org)
- [ ] Add Organization schema to homepage (see `structured-data.json` → `homepage`)
- [ ] Add ProfessionalService/LocalBusiness schema to homepage or contact page (see `structured-data.json` → `local_business`)
- [ ] Add Service schema to /services page (see `structured-data.json` → `services_page`)
- [ ] Add FAQPage schema to /brand-strategy, /webflow-agency-australia, /shopify-partner-agency-melbourne (see `structured-data.json` → `faq_*`)
- [ ] Add BreadcrumbList schema to all service and work pages (see `structured-data.json` → `breadcrumb_*`)
- [ ] Validate all schemas at https://validator.schema.org/ and https://search.google.com/test/rich-results

### Meta Tags
- [ ] Audit every page for unique title tags (50-60 chars, keyword-first format)
- [ ] Audit every page for unique meta descriptions (150-160 chars, with CTA)
- [ ] Ensure canonical URLs are self-referencing on every page
- [ ] Add OG tags to every page (see `meta-tags.html` for templates)
- [ ] Ensure `lang="en-AU"` is set on the `<html>` element
- [ ] Add geo meta tags for local SEO (see `meta-tags.html` → Global section)

### Robots & Indexing
- [ ] Verify robots.txt at onetoo.com.au/robots.txt - ensure no critical pages are blocked
- [ ] Submit XML sitemap to Google Search Console
- [ ] Ensure sitemap includes all public pages with correct `<lastmod>` dates
- [ ] Check for `noindex` tags on pages that should be indexed
- [ ] Verify 301 redirects are in place for any old/changed URLs

## Priority 2: High (Implement This Month)

### Core Web Vitals
- [ ] Run PageSpeed Insights for mobile and desktop on all key pages
- [ ] **LCP < 2.5s**: Optimize hero images (use WebP/AVIF, proper sizing, `loading="eager"` for above-fold)
- [ ] **CLS < 0.1**: Add explicit `width` and `height` to all images/videos; reserve space for dynamic content
- [ ] **INP < 200ms**: Minimize JavaScript execution; defer non-critical scripts
- [ ] Enable Webflow's built-in image optimization (lazy loading, responsive images)
- [ ] Compress and serve images in next-gen formats (WebP)
- [ ] Minimize CSS/JS file sizes (Webflow handles this, but audit custom code)

### Internal Linking
- [ ] Link service pages to each other (e.g., Brand Strategy → Webflow Development)
- [ ] Link from case study/work pages back to relevant service pages
- [ ] Add contextual links within page copy (not just navigation)
- [ ] Ensure every page is reachable within 3 clicks from homepage
- [ ] Create a logical URL hierarchy:
  ```
  /services
  /services/brand-strategy  (or /brand-strategy)
  /services/webflow         (or /webflow-agency-australia)
  /work
  /work/the-ninch
  /work/drift
  ```

### Heading Structure
- [ ] Every page must have exactly ONE `<h1>` tag
- [ ] H1 should include the primary keyword for that page
- [ ] Use H2 for major sections, H3 for sub-sections (proper hierarchy, no skipping levels)
- [ ] Don't use heading tags for styling - use CSS classes instead

## Priority 3: Medium (Implement This Quarter)

### Content SEO
- [ ] Create dedicated landing pages for each target keyword cluster:
  - `/branding-agency-melbourne` (if not already targeting this from homepage)
  - `/web-design-agency-melbourne`
  - `/ecommerce-agency-melbourne`
- [ ] Add 300-500 words of unique, keyword-rich copy to each service page
- [ ] Ensure each work/case study page has:
  - Project description (100+ words)
  - Services used (links to service pages)
  - Results/outcomes (social proof)
  - Related projects (internal links)
- [ ] Start a blog/insights section targeting long-tail keywords:
  - "How much does branding cost in Melbourne"
  - "Webflow vs WordPress for Australian businesses"
  - "Best Shopify apps for Australian eCommerce"
  - "Brand strategy process explained"

### Image SEO
- [ ] Add descriptive `alt` text to ALL images (include keywords naturally)
- [ ] Use descriptive file names (e.g., `onetoo-brand-strategy-workshop.jpg` not `IMG_4523.jpg`)
- [ ] Compress all images to under 200KB where possible
- [ ] Use `srcset` for responsive images (Webflow handles this automatically)

### Local SEO
- [ ] Claim and optimize Google Business Profile
  - Add all services as categories
  - Upload 10+ high-quality photos
  - Add business hours, phone, website
  - Post weekly updates
- [ ] Ensure NAP (Name, Address, Phone) is consistent across all directories
- [ ] Get listed on Australian business directories:
  - Yellow Pages Australia
  - True Local
  - Hotfrog
  - Digital Agency Network (already listed)
- [ ] Encourage client reviews on Google Business Profile

### Sitemap Strategy
- [ ] Generate a comprehensive XML sitemap:
  ```xml
  <?xml version="1.0" encoding="UTF-8"?>
  <urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
    <url><loc>https://www.onetoo.com.au/</loc><priority>1.0</priority><changefreq>weekly</changefreq></url>
    <url><loc>https://www.onetoo.com.au/services</loc><priority>0.9</priority><changefreq>monthly</changefreq></url>
    <url><loc>https://www.onetoo.com.au/brand-strategy</loc><priority>0.8</priority><changefreq>monthly</changefreq></url>
    <url><loc>https://www.onetoo.com.au/webflow-agency-australia</loc><priority>0.8</priority><changefreq>monthly</changefreq></url>
    <url><loc>https://www.onetoo.com.au/shopify-partner-agency-melbourne</loc><priority>0.8</priority><changefreq>monthly</changefreq></url>
    <url><loc>https://www.onetoo.com.au/property-branding</loc><priority>0.7</priority><changefreq>monthly</changefreq></url>
    <url><loc>https://www.onetoo.com.au/studio</loc><priority>0.6</priority><changefreq>monthly</changefreq></url>
    <url><loc>https://www.onetoo.com.au/approach</loc><priority>0.6</priority><changefreq>monthly</changefreq></url>
    <url><loc>https://www.onetoo.com.au/work/the-ninch</loc><priority>0.6</priority><changefreq>yearly</changefreq></url>
    <url><loc>https://www.onetoo.com.au/work/drift</loc><priority>0.6</priority><changefreq>yearly</changefreq></url>
    <!-- Add all work/case study pages -->
  </urlset>
  ```
- [ ] Submit sitemap via Google Search Console
- [ ] Webflow auto-generates a sitemap - verify it includes all public pages

## Priority 4: Ongoing

### Monitoring
- [ ] Set up Google Search Console and monitor weekly
- [ ] Set up Google Analytics 4 (GA4) with conversion tracking
- [ ] Monitor Core Web Vitals in Search Console monthly
- [ ] Track keyword rankings for target terms (use Semrush, Ahrefs, or SE Ranking)
- [ ] Monitor backlink profile and disavow toxic links if needed

### Link Building
- [ ] Submit case studies to design award sites (Awwwards, CSS Design Awards, etc.)
- [ ] Get featured on Webflow showcases and partner directories
- [ ] Contribute guest posts to Australian marketing/design publications
- [ ] Leverage Shopify Partner directory listing
- [ ] Build relationships with complementary businesses for cross-linking
