# AshevilleCabinHomes.com — Full Development Spec

> Domain authority site for cabin home real estate in Western North Carolina.
> Lead generation platform for a licensed NC realtor operating across Buncombe, Henderson, Haywood, and Transylvania counties.

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Tech Stack](#2-tech-stack)
3. [Site Architecture](#3-site-architecture)
4. [IDX Integration](#4-idx-integration)
5. [CMS Architecture](#5-cms-architecture)
6. [Content Strategy](#6-content-strategy)
7. [SEO Architecture](#7-seo-architecture)
8. [Lead Generation](#8-lead-generation)
9. [Design Direction](#9-design-direction)
10. [Development Phases](#10-development-phases)
11. [Environment Variables](#11-environment-variables)

---

## 1. Project Overview

**AshevilleCabinHomes.com** is built to become the definitive online resource for cabin home real estate in Western North Carolina — competing directly with national aggregators (Zillow, Realtor.com) and broad cabin-focused sites (CabinHomes.com) by going deeper, more locally specific, and more editorially authoritative than any of them.

**Two-track strategy:**

| Track | Purpose | How it wins |
|---|---|---|
| IDX Listings | Active cabin homes for sale in WNC | Custom cabin-specific filters; richer listing pages than Zillow |
| Editorial Content | Blog, area guides, market reports, style guides | Topical depth that national sites can't replicate |

Both tracks funnel to the same outcome: qualified cabin buyer/seller leads for the realtor.

**Target counties:** Buncombe · Henderson · Haywood · Transylvania

**Buyer personas:**
- Florida/Southeast retirees advancing their timeline (primary buyer)
- Remote workers seeking primary mountain residence
- Short-term rental investors (Airbnb/VRBO cabin play)
- Multi-generational families looking for a family cabin

---

## 2. Tech Stack

| Layer | Choice | Reason |
|---|---|---|
| Framework | Next.js 15 (App Router) | SSG for blog/area pages, SSR for live listings, edge-ready |
| Hosting | Vercel | Edge network, zero-config deploys, analytics built in |
| Styling | Tailwind CSS + shadcn/ui | Fast, consistent, accessible component base |
| CMS | Sanity.io | Structured content for blog, area guides, builders directory; real-time preview |
| IDX / MLS | Trestle (RESO Web API) | Official Canopy MLS data partner; full RESO-compliant API access |
| Database | Vercel Postgres (Neon) | Saved searches, lead capture, property alerts |
| Email | Resend + React Email | Transactional (new listing alerts) + newsletter (monthly market report) |
| Maps | Mapbox GL JS | Listing map, area guide maps, neighborhood overlays |
| Forms | React Hook Form + Zod | Type-safe lead forms throughout |
| Analytics | Vercel Analytics + GA4 + Google Search Console | Performance + SEO monitoring |
| Image CDN | Vercel Image Optimization + Cloudinary | MLS listing photos + editorial photography |
| Search | Algolia (phase 2) | Fast blog/content search once content volume grows |

---

## 3. Site Architecture

### Route Map

```
/                                     # Homepage
│
├── /cabins-for-sale                  # IDX listings hub (SSR, paginated)
│   ├── /cabins-for-sale/search       # Full search UI w/ filters
│   ├── /cabins-for-sale/buncombe-county
│   ├── /cabins-for-sale/henderson-county
│   ├── /cabins-for-sale/haywood-county
│   ├── /cabins-for-sale/transylvania-county
│   └── /cabins-for-sale/[mls-number]-[slug]   # Individual listing page
│
├── /areas                            # Area guide hub
│   ├── /areas/asheville
│   ├── /areas/brevard
│   ├── /areas/waynesville
│   ├── /areas/hendersonville
│   ├── /areas/black-mountain
│   ├── /areas/weaverville
│   ├── /areas/hot-springs
│   ├── /areas/lake-lure
│   ├── /areas/canton
│   └── /areas/maggie-valley
│
├── /cabin-styles                     # Style guide hub
│   ├── /cabin-styles/log-cabins
│   ├── /cabin-styles/a-frame
│   ├── /cabin-styles/barndominium
│   ├── /cabin-styles/modern-mountain
│   └── /cabin-styles/rustic-chalet
│
├── /investment                       # STR/rental investment content hub
│   ├── /investment/wnc-rental-market
│   ├── /investment/short-term-rental-regulations
│   └── /investment/rental-income-estimator     # Interactive tool
│
├── /builders                         # WNC cabin builder directory
│   └── /builders/[builder-slug]
│
├── /market-reports                   # Monthly + quarterly data
│   └── /market-reports/[year]-[month]
│
├── /journal                          # Blog (Sanity-powered)
│   ├── /journal/buying-guides
│   ├── /journal/investment
│   ├── /journal/lifestyle
│   ├── /journal/community
│   ├── /journal/market
│   └── /journal/[post-slug]
│
├── /resources
│   ├── /resources/cabin-buying-guide           # Pillar page
│   ├── /resources/financing-a-mountain-cabin
│   ├── /resources/cabin-ownership-costs
│   └── /resources/nc-mountain-property-law
│
├── /about
├── /contact
└── /property-alerts                  # Lead capture: saved searches + email alerts
```

### Page Templates

| Template | Type | Rendering |
|---|---|---|
| Homepage | Custom | SSG + ISR |
| Listing Hub (county) | Dynamic | SSR (live MLS data) |
| Individual Listing | Dynamic | SSR + schema |
| Area Guide | CMS | SSG + ISR (24h) |
| Cabin Style Guide | CMS | SSG |
| Blog Post | CMS | SSG + ISR (on publish) |
| Market Report | CMS | SSG + ISR |
| Builder Profile | CMS | SSG + ISR |
| Pillar Resource Page | CMS | SSG |

---

## 4. IDX Integration

### MLS Access
- **MLS:** Canopy MLS (serves WNC / Charlotte region)
- **API Provider:** [Trestle](https://trestle.io) — official RESO Web API platform for Canopy MLS
- Realtor must apply for Trestle API credentials through their Canopy MLS membership portal
- Trestle provides full OData/RESO Web API access with real-time listing data

### Data Architecture

```
Trestle API (Canopy MLS)
    │
    ├── Nightly full sync → Vercel Postgres
    │       └── Cabin-filtered subset only (residential + land w/ structure)
    │
    ├── Webhooks → on-demand ISR revalidation for individual listing pages
    │
    └── Real-time search queries → SSR listing hub pages
```

### Cabin-Specific Filters (beyond standard MLS)

The key UX differentiator over Zillow — filters tuned to cabin buyers:

- Construction type (log, timber frame, frame, steel)
- Style (A-frame, chalet, barndominium, modern mountain, rustic)
- Acreage range
- Water feature (creek/stream, river, lake frontage, none)
- STR-eligible (Buncombe County zoning layer)
- Existing rental history / income
- Off-grid capable (well + septic)
- Fireplace type
- Year built ranges (pre-1950 historic / 1950–2000 / 2000+ modern)
- Detached structures (guest cabin, barn, workshop)

### Individual Listing Page Requirements

Each listing page must include:
- Full-screen photo gallery (Cloudinary-optimized)
- Key cabin stats (acreage, construction type, water, elevation)
- Interactive Mapbox map with surrounding area context
- "Schedule a Showing" CTA (connects to lead DB)
- "Similar Cabins" module (3 listings, same county/price range)
- Link to the area guide for that location
- Full RealEstateListing schema markup
- Canonical URL (to avoid IDX duplicate content issues)
- Dynamic OG image for social sharing

### IDX Compliance Requirements (NC / Canopy MLS)
- MLS attribution logo on all listing pages
- "Information deemed reliable but not guaranteed" disclaimer
- Listing agent/office attribution
- Last updated timestamp on all listings
- Required fields per Canopy MLS IDX policy must be displayed

---

## 5. CMS Architecture

**Platform:** Sanity.io (Studio v3)

### Content Types (Schemas)

#### `post` — Journal/Blog
```
title, slug, publishedAt, category, author, excerpt,
mainImage, body (portable text + custom blocks),
seo { metaTitle, metaDescription, ogImage },
relatedPosts[], relatedAreas[], relatedListings[]
```

#### `areaGuide`
```
name, slug, county, description, highlights[],
mainImage, galleryImages[],
neighborhoods[], nearbyAreas[],
activeListingsFilter { county, priceMin, priceMax },
seo { ... }
```

#### `cabinStyle`
```
name, slug, description, characteristics[],
mainImage, galleryImages[],
exampleListings[], relatedPosts[],
seo { ... }
```

#### `builder`
```
name, slug, location, counties[],
specialties[], yearsInBusiness,
description, galleryImages[],
contactInfo, website,
featuredProjects[]
```

#### `marketReport`
```
title, slug, period, publishedAt,
summary, highlights[],
dataPoints[] { label, value, change, note },
body (portable text),
seo { ... }
```

#### `pillarPage`
```
title, slug, category, lastUpdated,
intro, sections[] { heading, body, image },
tableOfContents[], ctaBlock,
seo { ... }
```

#### `siteSettings` (singleton)
```
realtorName, realtorLicense, realtorPhone, realtorEmail,
brokerageName, brokerageAddress,
socialLinks {}, defaultSeo {}
```

---

## 6. Content Strategy

### Domain Authority Model

The path from DA 0 to local authority:

```
Longtail keyword wins (months 1–4)
    → Topical cluster completeness (months 3–8)
        → Authority on head terms (months 6–12)
            → Backlink acquisition from local press + builders (ongoing)
```

### Pillar Pages (launch with these)

| Page | Target Keyword | Word Count |
|---|---|---|
| Complete Guide to Buying a Cabin in WNC | "buying cabin western north carolina" | 4,000+ |
| WNC Cabin Investment & Rental Income Guide | "cabin investment asheville nc" | 3,500+ |
| Cabin Styles in WNC: A Visual Guide | "log cabin a-frame mountain home nc" | 3,000+ |
| Best Areas for Cabin Homes Near Asheville | "best areas buy cabin near asheville" | 3,500+ |
| WNC Cabin Market Report [Current Year] | "asheville cabin market [year]" | 2,500+ |

### Content Clusters

**Cluster 1: Buying & Ownership**
- Mountain property inspections: what's different about cabins
- Well and septic in WNC — what buyers need to know
- Financing a cabin in NC (conventional vs. portfolio loans vs. DSCR)
- Cabin insurance in the mountains: what it costs and why
- HOA vs. no-HOA cabin communities in WNC
- Property tax on second homes and investment cabins in NC
- What to know about mountain road access and easements

**Cluster 2: Investment & STR**
- Asheville short-term rental regulations (evergreen, updated regularly)
- Best WNC counties for Airbnb cabin rentals in [year]
- Cabin rental income projections by area
- STR property management companies in WNC
- Furnishing a WNC cabin for Airbnb: costs and ROI
- DSCR loans for WNC cabin investors: how they work

**Cluster 3: Area Guides** (one per community, ~1,500 words each)
- Cabins in Brevard, NC — the Land of Waterfalls
- Cabins near Black Mountain, NC
- Cabins in Waynesville and the Maggie Valley corridor
- Cabins in Hendersonville area
- Cabin homes near Hot Springs, NC
- Lake Lure cabin homes
- Cabins near DuPont State Forest
- Cabins in the Weaverville area

**Cluster 4: Lifestyle & Culture**
- The Appalachian cabin in American culture (seeded from the example post)
- Four seasons of cabin ownership in WNC
- Why people move to WNC from Florida — the snowbird migration
- Fly fishing and cabin life on WNC trout streams
- WNC weather and what it means for cabin owners and buyers
- The French Broad River corridor: cabins along the water
- Asheville as a base: what cabin living near a city actually looks like

**Cluster 5: Style & Architecture**
- Log cabin construction in WNC: what it costs in [year]
- A-frame homes in the Blue Ridge: a buyer's guide
- Modern mountain architecture — what's driving demand in WNC
- Reclaimed wood, stone, and local materials in WNC cabin design
- Barndominiums in Western NC: land + structure explained

### Linkable Assets (attract backlinks)

| Asset | Format | Why it earns links |
|---|---|---|
| Annual WNC Cabin Market Report | Long-form + PDF download | Local press cites it; agents reference it |
| Interactive STR Income Estimator | Web tool | Investors bookmark + share |
| WNC Cabin Style Visual Guide | Photography-heavy editorial | Pinterest, design blogs, builder sites |
| Cabin Ownership Cost Calculator | Interactive tool | Finance/real estate blogs link to it |
| County-by-County STR Regulation Map | Interactive | Investor communities, local news |

### Publishing Cadence

| Phase | Cadence | Output |
|---|---|---|
| Pre-launch (dev) | Batch | 5 pillar pages + 8 area guides + 10 posts |
| Post-launch months 1–3 | 1–2 posts/week | Cluster completion |
| Months 4–12 | 2 posts/week + monthly market report | Authority expansion |

---

## 7. SEO Architecture

### Schema Markup — Per Page Type

| Page | Schema Types |
|---|---|
| All pages | `Organization`, `LocalBusiness`, `BreadcrumbList` |
| Homepage | + `RealEstateAgent`, `WebSite` (with `SearchAction`) |
| Individual listing | + `RealEstateListing`, `Product` (for structured snippets) |
| Blog post | + `Article`, `Person` (author), `FAQPage` (where applicable) |
| Area guide | + `Place`, `FAQPage` |
| Pillar resource | + `HowTo` or `FAQPage` |
| Market report | + `Article`, `Dataset` |
| Builder profile | + `LocalBusiness` |

### URL Strategy
- All URLs lowercase, hyphenated, no trailing slash
- Listing URLs: `/cabins-for-sale/[mls-number]-[city]-[style]-cabin` (e.g., `/cabins-for-sale/4112890-brevard-log-cabin`)
- Blog URLs: `/journal/[slug]` — no dates in URL (evergreen-friendly)
- Area URLs: `/areas/[city-name]` — not `/areas/[county]/[city]`

### Technical SEO Requirements
- Core Web Vitals targets: LCP < 2.5s, CLS < 0.1, INP < 200ms
- All images: Next.js `<Image>` component, WebP format, explicit width/height
- Fonts: self-hosted, subsetted, `font-display: swap`
- XML sitemap: auto-generated, split by type (listings / blog / areas)
- Robots.txt: block `/property-alerts`, `/search?*` (faceted search params)
- Canonical tags: required on all IDX listing pages to point to our URL
- OG + Twitter card meta on every page, dynamic generation for listings
- `hreflang`: N/A (English only)
- No-index: search result pages with active filter params that create thin variations

### Internal Linking Rules
- Every area guide → active listings filtered to that area (dynamic module)
- Every style guide → active listings filtered by that style
- Every blog post → 2–3 contextual links to area guides or pillar pages
- Every listing page → area guide for that location + 3 similar cabin links
- Market reports → relevant listings + area guides

### Keyword Targets by Phase

**Phase 1 — Longtail wins (low competition, high intent):**
- "cabin homes for sale brevard nc"
- "log cabin for sale haywood county nc"
- "a-frame cabin near asheville nc"
- "cabin with acreage henderson county nc"
- "airbnb cabin investment buncombe county"
- "well and septic cabin nc what to know"

**Phase 2 — Mid-competition:**
- "cabins for sale western north carolina"
- "mountain homes for sale near asheville"
- "best areas buy cabin asheville"
- "short term rental regulations buncombe county"

**Phase 3 — Head terms (6–12 months):**
- "cabins for sale asheville nc"
- "asheville cabin real estate"
- "wnc mountain homes for sale"

---

## 8. Lead Generation

### Primary CTAs

| Location | CTA | Destination |
|---|---|---|
| Listing pages | "Schedule a Showing" | Lead form → CRM |
| Listing pages | "Ask About This Property" | Lead form → CRM |
| Blog posts / area guides | "Get New Cabin Listings in [Area]" | Email alert signup |
| Homepage + pillar pages | "Find Your WNC Cabin" | Guided search form |
| Market report pages | "Download the Full Report" | Email capture → PDF |
| All pages (sticky footer mobile) | "Talk to a Cabin Specialist" | Phone / contact |

### Property Alert System
- User enters email + search criteria (county, price range, acreage, style)
- Stored in Vercel Postgres
- Nightly job: compare new/changed Trestle listings against saved searches
- Trigger Resend email for matches
- One-click unsubscribe in every email (CAN-SPAM compliance)

### Lead Data Model
```sql
leads (
  id, email, name, phone,
  source (listing_page | blog | alert_signup | contact_form),
  source_detail (listing MLS # | post slug | area),
  notes, created_at, status
)

property_alerts (
  id, email, county[], price_min, price_max,
  acreage_min, styles[], active, created_at, last_sent_at
)
```

### CRM
- Initial: leads stored in Vercel Postgres, viewable via simple admin route (`/admin/leads`)
- Phase 2: integrate with Follow Up Boss (standard in RE industry) or KVCore

---

## 9. Design Direction

### Visual Identity
- **Tone:** Editorial authority meets mountain warmth. Think Kinfolk meets Architectural Digest regional edition — not a real estate website, more like a magazine that happens to have listings.
- **Photography:** Full-bleed, high-quality cabin photography throughout. No stock photos on editorial content — use client's library.
- **Typography:** Serif heading font (approx. Chronicle Display or similar editorial serif) + clean sans-serif body. Conveys permanence and craft.
- **Color palette:** Drawn from the landscape — deep forest greens, warm wood tones, stone grey, off-white. No bright MLS-blue.
- **Layout:** Generous whitespace. Editorial grid for blog. Listings use a clean card grid.

### Key UX Principles
- Mobile-first — significant portion of cabin searches happen on phone
- Fast above-the-fold: hero image should not block listing discovery
- "Magazine feel" on editorial, "efficient tool" on search/listings — they coexist but are distinct
- No popup overlays except exit-intent on listing pages (industry standard)

---

## 10. Development Phases

### Phase 1 — Foundation (Weeks 1–6)
**Goal:** Core infrastructure live, IDX connected, first content in CMS.

- [ ] Domain acquisition (AshevilleCabinHomes.com)
- [ ] Next.js 15 project scaffold with Tailwind + shadcn/ui
- [ ] Sanity Studio setup + all content schemas defined
- [ ] Trestle API credentials obtained + data connection tested
- [ ] Basic listing sync: pull WNC cabin listings into Postgres
- [ ] Homepage (static, no live listings yet)
- [ ] Listing hub page (county-level, live IDX data)
- [ ] Individual listing page template
- [ ] Blog/journal architecture in Sanity + first post template
- [ ] Contact + lead capture form → Postgres
- [ ] Vercel deploy pipeline established
- [ ] Google Search Console + GA4 connected

**Deliverable:** Staging site with live MLS data + CMS operational.

---

### Phase 2 — Content & Search (Weeks 7–12)
**Goal:** Full search experience, area guides live, initial content published.

- [ ] Full listing search UI with cabin-specific filters
- [ ] Mapbox integration on listing hub + individual pages
- [ ] Property alert signup + nightly email job (Resend)
- [ ] 10 area guide pages (Sanity → Next.js)
- [ ] 5 cabin style guide pages
- [ ] 5 pillar resource pages
- [ ] 10 initial blog posts (pre-launch content)
- [ ] Builder directory (5–10 initial entries)
- [ ] Market report template + first report
- [ ] All schema markup implemented
- [ ] XML sitemap auto-generation
- [ ] OG image dynamic generation
- [ ] Admin lead view (`/admin/leads`)

**Deliverable:** Full site ready for launch review.

---

### Phase 3 — Launch (Week 13)
**Goal:** Public launch with SEO foundation fully in place.

- [ ] Final QA: mobile, Core Web Vitals, accessibility
- [ ] IDX compliance review (Canopy MLS IDX policy checklist)
- [ ] Submit sitemap to Google Search Console
- [ ] NAP citations submitted to top 20 local directories
- [ ] Google Business Profile created/updated
- [ ] Social profiles created (Instagram, Facebook minimum)
- [ ] Press outreach to Asheville Citizen-Times, Mountain Xpress, Blue Ridge Now

---

### Phase 4 — Growth (Months 4–12)
**Goal:** Content velocity + backlink acquisition drives DA growth.

- [ ] 2 blog posts/week (AI-assisted, realtor-reviewed)
- [ ] Monthly WNC cabin market report
- [ ] Q4: Annual WNC Cabin Market Report (major linkable asset)
- [ ] Interactive STR income estimator tool
- [ ] Builder partnership outreach (backlinks from builder sites)
- [ ] Follow Up Boss CRM integration
- [ ] Algolia search integration (when content volume warrants)
- [ ] Consider Algolia InstantSearch for listings if Trestle search is too slow
- [ ] Review and expand to adjacent counties if lead volume supports it

---

## 11. Environment Variables

```bash
# MLS / IDX
TRESTLE_CLIENT_ID=
TRESTLE_CLIENT_SECRET=
TRESTLE_BASE_URL=https://api.trestle.io/reso/odata

# CMS
NEXT_PUBLIC_SANITY_PROJECT_ID=
NEXT_PUBLIC_SANITY_DATASET=production
SANITY_API_TOKEN=

# Database
DATABASE_URL=          # Vercel Postgres / Neon

# Email
RESEND_API_KEY=

# Maps
NEXT_PUBLIC_MAPBOX_TOKEN=

# Analytics
NEXT_PUBLIC_GA_MEASUREMENT_ID=

# Auth (admin routes)
ADMIN_SECRET=

# Cloudinary (listing photo optimization)
CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=
```

---

## Notes for Dev

- Trestle API setup requires the realtor's Canopy MLS member credentials. They must log into Canopy MLS portal and apply for API/IDX access — typical approval is 3–5 business days. Start this on day one.
- Canopy MLS IDX policy document should be reviewed before listing pages go live. Required attribution and disclaimer text is specified there.
- STR regulation data (Cluster 2 content + the interactive county map tool) changes frequently — this content needs a review/update process baked in, not just set-and-forget.
- The `/market-reports` section will be the primary backlink magnet over time. Invest in the data visualization on these pages.
- Mobile performance is critical — a meaningful percentage of cabin searches happen in-market (buyers driving around WNC, pulling up properties on phone). Optimize accordingly.
