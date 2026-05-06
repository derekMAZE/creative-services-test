# Maze Site — Content Reference
# Edit this file to track what content lives where.
# All editable text is clearly labeled in the HTML files.

## index.html

### HERO
- Headline: "We Design Performance."
- Subhead: "We design, build, and optimize the digital experiences that scale e-commerce brands. From scroll-stopping social ads to high-converting Shopify storefronts."
- CTA button: "Get a Custom Proposal"
- Meta left: "Index — 01 / Creative & Perf."
- Meta right: "Status: Open For New Projects"

### CREATIVE SOLUTIONS (5 rows)
01 · Social Media Ad Design — Tags: Static Image Ads, Short-form Video Ads, Motion Graphics
02 · Landing Page Design — Tags: Conversion-focused Layouts, A/B Testing Ready, Mobile-First Design
03 · Website Redesigns — Tags: New Layouts & Components, Fresh Typography & Colors, Comprehensive Asset Implementation
04 · Creative Asset Sourcing — Tags: Lifestyle Photography, Studio Product Shots, Influencer/UGC Content, AI-Generated Assets
05 · Emails — Tags: Welcome Series, Abandoned Cart Flows, Campaign Designs

### CLIENT WORK (8 projects)
1. Crown Affair — Beauty & Hair Care
2. Ozlo Sleepbuds — Consumer Tech
3. Solawave — Skincare
4. Emergency Assistance+ — Insurance
5. Solaray — Supplements
6. Function Health — Health Tech
7. Trupanion — Pet Insurance
8. Naked Sundays — Suncare

### CONTACT FORM TAGS
Email Marketing, Paid Media Ads, Landing Page Designs, CRO Services,
Website Redesign, Social Ad Creative, Creative Assets, Email Flows

---

## case-study.html (Trupanion template — duplicate for each case study)

### DELIVERY (3 services)
01 · CRO Landing Pages
02 · AI Chatbot — Scout
03 · Paid Media Strategy

### DELIVERABLES (3 sections)
01 · CRO Deliverables
02 · Scout Deliverables
03 · Paid Media Deliverables

---

## IMAGES TO SWAP IN
All gray placeholder boxes in the HTML have comments or SCREAMING_SNAKE_CASE labels
indicating what image should go there. Replace the `src` attribute on <img> tags,
or remove the placeholder div and add an <img> tag instead.

Key image slots:
- Nav logo: already loaded from Figma
- Hero cluster: 3 images loaded from Figma (expire in 7 days — re-export from Figma)
- Creative solutions hover images (desktop): 5 slots, one per service row
- Client work cards: 8 project visuals
- Case study hero: full-width hero image
- Deliverable visuals: per deliverable section

## ADDING A NEW CASE STUDY
1. Duplicate case-study.html
2. Rename (e.g., crown-affair.html)
3. Update all text content in the file
4. Swap image placeholders for real assets
5. Update the work card link in index.html to point to the new file
