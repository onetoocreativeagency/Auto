# ONETOO.com.au - Conversion Rate Optimization (CRO) Strategy

## Current State Assessment

Based on analysis, ONETOO.com.au has strong brand positioning but likely has opportunities to improve:
- **Primary conversion:** Contact form submissions / project inquiries
- **Secondary conversions:** Newsletter signups, resource downloads, case study views

## CRO Experiment Queue

Following the autoresearch methodology: **one change per experiment, one metric, keep or revert.**

---

### Experiment 1: Homepage Hero CTA Clarity
**Hypothesis:** A specific, benefit-driven CTA will increase click-through rates vs. a generic "Get in Touch"
**Metric:** CTA click-through rate
**Duration:** 2 weeks minimum

**Current (assumed):** Generic hero with "Get in Touch" or "Learn More"
**Test variations:**
- A: "Start Your Brand Project" (action-oriented)
- B: "See Our Work" + "Start a Project" (dual CTA - browse vs. buy)
- C: "Book a Free Brand Consultation" (low commitment, high value)

**Implementation in Webflow:**
- Use Webflow's native A/B testing or Optimizely/VWO
- Track clicks via GA4 events

---

### Experiment 2: Social Proof Positioning
**Hypothesis:** Adding client logos and testimonials above the fold increases trust and reduces bounce rate
**Metric:** Bounce rate + time on page
**Duration:** 2 weeks

**Test:**
- Add a "Trusted by" logo bar immediately below the hero section
- Include 5-8 recognizable client logos
- Add 1-2 short testimonials with client photos

**Webflow Implementation:**
```html
<section class="social-proof-bar">
  <p class="trusted-by-text">Trusted by leading brands</p>
  <div class="logo-strip">
    <!-- Client logos with grayscale filter, hover to color -->
  </div>
</section>
```

---

### Experiment 3: Service Page CTA Frequency
**Hypothesis:** Adding a mid-page CTA (not just bottom-of-page) increases form submissions
**Metric:** Form submission rate per service page
**Duration:** 2 weeks

**Test:**
- Add an inline CTA block after the second content section on each service page
- Keep the existing bottom-of-page CTA
- Use a softer CTA for mid-page: "Interested? Let's chat about your project."

---

### Experiment 4: Case Study Social Proof
**Hypothesis:** Adding quantified results to case studies increases project inquiry rate
**Metric:** Contact form submissions from visitors who viewed case studies
**Duration:** 3 weeks

**Test:**
- Add a "Results" section to each case study with metrics where available:
  - "50% increase in online enquiries"
  - "Brand recognition improved by X%"
  - "Website traffic grew X% in 6 months"
- If exact metrics aren't available, use qualitative results with client quotes

---

### Experiment 5: Contact Form Optimization
**Hypothesis:** Reducing form fields increases submission rate
**Metric:** Form completion rate
**Duration:** 2 weeks

**Current (assumed):** Name, Email, Phone, Company, Message, Budget range
**Test A (minimal):** Name, Email, Brief message (3 fields)
**Test B (progressive):** Step 1: Name + Email → Step 2: Project type + Budget (multi-step)

**Key principles:**
- Ask for the minimum information needed to start a conversation
- Use placeholder text to guide responses
- Add a privacy note: "We'll respond within 24 hours"
- Show a human face next to the form (the person who will respond)

---

### Experiment 6: Pricing Transparency
**Hypothesis:** Showing pricing ranges reduces unqualified leads and increases qualified lead rate
**Metric:** Lead quality (qualified leads / total leads)
**Duration:** 4 weeks

**Test:**
- Add "Starting from $15,000" to brand strategy page (already mentioned on property branding)
- Add "Projects typically range from $X - $Y" to each service page
- Include a "Not sure about budget? Let's talk." qualifier

---

### Experiment 7: Exit Intent / Scroll-Triggered CTA
**Hypothesis:** A non-intrusive scroll-triggered CTA captures visitors who are engaged but haven't converted
**Metric:** Additional form submissions from the popup
**Duration:** 2 weeks

**Test:**
- Trigger a slide-in CTA (bottom-right corner) after 60% page scroll
- Content: "Like what you see? Let's talk about your project." + email field
- Only show once per session
- Never use a full-screen overlay (breaks trust for a premium agency)

---

## Page-by-Page CRO Recommendations

### Homepage
1. **Hero section:** Clear value proposition + primary CTA + secondary CTA
   - H1: "We create brands that define industries" (or similar)
   - Primary CTA: "Start a Project"
   - Secondary CTA: "See Our Work"
2. **Below hero:** Client logo strip (social proof)
3. **Services overview:** 3-4 service cards linking to detail pages
4. **Featured work:** 2-3 best case studies with visual previews
5. **Testimonial:** One strong client quote with photo and company
6. **Final CTA:** Full-width section with compelling copy + contact form embed

### Service Pages (Brand Strategy, Webflow, Shopify, etc.)
1. **Clear H1** with the service name and location
2. **Problem → Solution narrative:** What the client struggles with → how ONETOO solves it
3. **Process breakdown:** Numbered steps showing the journey (builds confidence)
4. **Mid-page CTA:** "Ready to get started? Let's chat."
5. **Related case studies:** Show 1-2 projects using this service
6. **FAQ section:** Answer common objections (cost, timeline, process)
7. **Bottom CTA:** Contact form embed or strong link to contact page

### Work/Case Study Pages
1. **Project hero:** Full-width image + project name + client industry
2. **Challenge → Approach → Result:** Clear narrative structure
3. **Results metrics:** Quantified outcomes where possible
4. **Client testimonial:** Quote from the client about the experience
5. **Related projects:** "You might also like..." section
6. **CTA:** "Want results like these? Start your project."

### Contact Page
1. **Minimize friction:** Keep the form short (Name, Email, Message minimum)
2. **Show the team:** Photos of who will respond builds trust
3. **Response time expectation:** "We typically respond within 24 hours"
4. **Multiple contact options:** Form + email + phone + studio visit
5. **Map embed:** Show the Mornington studio location
6. **FAQ:** "What happens after I submit?" process explanation

---

## Conversion Tracking Setup (GA4)

### Events to Track
```javascript
// Primary conversions
gtag('event', 'form_submission', {
  'event_category': 'conversion',
  'event_label': 'contact_form',
  'page_location': window.location.href
});

// Secondary conversions
gtag('event', 'cta_click', {
  'event_category': 'engagement',
  'event_label': 'hero_cta',        // or 'mid_page_cta', 'footer_cta'
  'page_location': window.location.href
});

// Micro-conversions
gtag('event', 'case_study_view', {
  'event_category': 'engagement',
  'event_label': 'project_name',
  'page_location': window.location.href
});

gtag('event', 'service_page_view', {
  'event_category': 'engagement',
  'event_label': 'service_name',
  'page_location': window.location.href
});

gtag('event', 'scroll_depth', {
  'event_category': 'engagement',
  'event_label': '75_percent',       // Track 25%, 50%, 75%, 100%
  'page_location': window.location.href
});
```

### GA4 Goals to Configure
1. **Contact form submission** (primary goal)
2. **CTA click** (secondary goal)
3. **Case study completion** (scroll to bottom of case study page)
4. **Service page engagement** (time on page > 30 seconds)

---

## Quick Wins (Implement in Week 1)

1. **Add client logos below hero** — instant social proof, 1-hour implementation
2. **Optimize contact form** — reduce to 3 fields, add response time promise
3. **Add testimonials to service pages** — pull from existing client relationships
4. **Ensure every page has a CTA** — audit and add where missing
5. **Add "Start a Project" to navigation** — persistent conversion path
6. **Set up GA4 conversion tracking** — can't optimize what you don't measure
