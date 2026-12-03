# 04 — SOP: Technical SEO Audit & Search-Intent Landing Page Refinement

**Classification:** Founder-Only & Assigned Execution SOP  
**Primary Owners:** Tech Founder 1 (Technical SEO), Digital Marketing Lead (Keyword & Search-Intent Briefs), Tech Founder 2 (Landing Page Builds & Refinements)

---

## 1. Monthly Technical SEO Audit Checklist

Executed by **Tech Founder 1** during `2_INFRA_AND_AUDIT` (baseline) and within the first 10 business days of each monthly Tier 3 cycle. Every issue discovered is logged as a row in `seo_tasks`.

### 1.1 Google Search Console (GSC) Indexing & Coverage
- [ ] **Index Coverage Audit:** Review `Pages > Why pages aren't indexed` in GSC; confirm zero commercial money pages or paid landing pages are accidentally marked `noindex` or blocked.
- [ ] **XML Sitemap Hygiene:** Verify `/sitemap.xml` returns `200 OK`, contains only canonical `200`-status indexable URLs (no `301`, `404`, or parameterized UTM URLs), and is submitted in GSC.
- [ ] **Canonicalization & Duplicate Control:** Confirm `<link rel="canonical" href="..." />` is self-referencing on all primary landing pages and strips query parameters (`?utm_*`, `?fbclid=`, `?gclid=`) so ad traffic never causes index bloat.
- [ ] **Error & Redirect Cleanup:** Resolve all `5xx` server errors immediately; fix internal `404` broken links; collapse `301 -> 301` redirect chains to a single direct hop.

### 1.2 Crawlability & Site Architecture
- [ ] **`robots.txt` Validation:** Verify `robots.txt` allows Googlebot/bingbot access to JS/CSS assets and commercial pages while blocking `/checkout/`, `/cart/`, `/admin/`, and internal search query paths (`?s=`).
- [ ] **URL & SSL/HTTPS Hygiene:** Enforce lowercase, hyphen-separated semantic slugs (`/services/video-ad-production`), valid TLS certificate, and HSTS with single-hop `http -> https` and `www <-> apex` canonical redirect.
- [ ] **Click Depth & Orphan Pages:** Confirm every revenue-generating landing page and core service/product page is reachable within `<= 3` clicks from the homepage and has at least 2 internal links pointing to it.

### 1.3 Core Web Vitals (CWV) & Page Speed
Target Google's "Good" thresholds at the 75th percentile (CrUX + Lighthouse/PageSpeed Insights mobile):
- [ ] **LCP (Largest Contentful Paint) `<= 2.5s`:** Preload hero image/poster (`fetchpriority="high"`), serve next-gen WebP/AVIF, eliminate render-blocking CSS/JS, and verify CDN edge caching.
- [ ] **INP (Interaction to Next Paint) `<= 200ms`:** Defer non-critical third-party scripts (chat widgets, heatmaps), keep main-thread JS bundles lean, and load tracking pixels asynchronously without blocking CTA clicks.
- [ ] **CLS (Cumulative Layout Shift) `<= 0.1`:** Set explicit `width` and `height` attributes on all images/video embeds, reserve space for dynamic banners/reviews, and use `font-display: swap` with fallback metrics.

### 1.4 Structured Data (JSON-LD Schema Markup)
- [ ] **`Organization` / `LocalBusiness`:** Present on homepage with official logo, `sameAs` social profiles, and verified contact info.
- [ ] **`Product` / `Service` + `Offer`:** Present on commercial landing pages with accurate price, currency, availability, and aggregate review ratings (only if genuinely displayed on-page).
- [ ] **`FAQPage` & `BreadcrumbList`:** Implemented on high-intent landing pages and blog hubs to capture SERP real estate and clarify hierarchy.
- [ ] **Validation:** Zero critical errors in Google Rich Results Test and Schema Markup Validator after every deployment.

### 1.5 Internal Linking Topology
- [ ] **Hub-and-Spoke Linking:** Connect informational blog/resource articles (top-of-funnel organic traffic) via contextual, keyword-rich anchor text directly to commercial landing pages.
- [ ] **Anchor Text Diversity:** Avoid repetitive exact-match spam; mix descriptive natural phrases, partial-match keywords, and clear action anchors.
- [ ] **Paid-to-Organic Cross-Link Check:** Ensure dedicated paid landing pages that also target organic keywords are linked from navigation/footer or resource hubs (unless intentionally isolated for A/B ad testing with `noindex`).

---

## 2. Search-Intent Landing Page Refinement Workflow

Paid Social exposes which value propositions and emotional triggers make real buyers stop scrolling and click (`Thumbstop >= 32%`, `Link CTR >= 1.5%`). Instead of leaving those insights trapped inside Meta Ads Manager, MPG_Campaigne systematically translates winning ad hooks into high-converting landing page copy and structure.

### 2.1 End-to-End Refinement Loop

```text
[1. Winning Paid Ad Hook] ---> [2. Search-Intent & Keyword Mapping] ---> [3. Above-the-Fold & Page Rewrite]
         (Layer 2)                      (Marketing Lead)                      (Tech Founder 2)
                                                                                     |
[5. CVR & Organic Rank Audit] <--- [4. CWV, Schema & CAPI Verification] <------------+
     (30-Day Post-Deploy)                    (Tech Founder 1)
```

### 2.2 Step-by-Step Execution Procedure

#### Step 1: Extract Winning Hook Signals *(Weekly Diagnostic -> SEO Backlog)*
- **Trigger:** Any active video ad hits **`Thumbstop Rate >= 30%`** and **`Outbound Link CTR >= 1.25%`** (with >= 5,000 impressions) OR shows high CTR but sub-target Landing Page CVR (`< 2.0%` ecom / `< 8.0%` lead).
- **Action:** Log a new `ON_PAGE_INTENT_REFINEMENT` row in `seo_tasks` with `linked_winning_hook_id` populated (e.g., `UGC01_H02`).

#### Step 2: Search-Intent & Keyword Mapping *(Digital Marketing Lead — 48h SLA)*
- Map the winning ad hook's core promise/pain point to 1 primary commercial-intent keyword + 3–5 secondary semantic terms from GSC / keyword research.
- Classify target query intent (**Commercial Investigation** vs. **Transactional**) and audit top 3 SERP competitors for expected page structure (comparison tables, calculators, video demos, pricing transparency).
- Produce a **1-Page On-Page Keyword & Hook Alignment Brief** specifying:
  - Target `<title>` tag (<= 60 chars) and `<meta description>` (<= 155 chars)
  - Exact **H1 Headline** mirroring the winning paid hook promise
  - **Subheadline** answering the user's primary objection/mechanism
  - Required H2 section hierarchy and FAQ questions pulled from ad comments & People Also Ask.

#### Step 3: Landing Page Conversion Alignment *(Tech Founder 2)*
Update the target landing page across five conversion-critical zones:

| Page Zone | Paid Hook Alignment Rule | Concrete Implementation |
| :--- | :--- | :--- |
| **1. Hero H1 & Subhead (Above the Fold)** | **Message Match:** The visitor must see the exact promise from the first 3 seconds of the video ad within 1 second of page load. | Replace generic brand slogans with the winning hook's outcome-driven H1 + 1-sentence mechanism subhead. |
| **2. Hero Visual / Video Proof** | **Visual Continuity:** Reinforce the ad's visual context without hurting LCP. | Embed lightweight poster-first product demo or winning UGC clip (`preload="none"`, explicit dimensions, `<= 2.5s` LCP). |
| **3. Primary CTA & Frictionless Action** | **Single Dominant Action:** Eliminate competing nav distractions above the fold. | High-contrast primary CTA button matching ad CTA (`Get Your Quote`, `Shop Starter Kit`) + micro-trust line (guarantee, shipping, no-lock-in). |
| **4. Social Proof & Objection Handling** | **Proof Directly Under Claims:** Back up the hook's core claim immediately. | Insert verified customer reviews, before/after metrics, or recognizable partner logos directly beneath the hero and pricing blocks. |
| **5. Search-Intent FAQ & Schema Block** | **Capture Organic Long-Tail + Close Doubts:** Answer top 4–6 buyer objections. | Add collapsible accordion FAQ using exact buyer language from ad comment threads, backed by `FAQPage` JSON-LD schema. |

#### Step 4: Technical & Telemetry Verification *(Tech Founder 1)*
- Verify mobile Core Web Vitals (`LCP <= 2.5s`, `INP <= 200ms`, `CLS <= 0.1`) after page edits.
- Confirm canonical tag, JSON-LD schema (`Valid` in Rich Results Test), and submit updated URL for re-indexing in GSC.
- Test primary CTA conversion event to confirm Pixel + CAPI `event_id` deduplication still fires cleanly on the refined page.

#### Step 5: 30-Day Impact Review
Compare 14-day/30-day pre- vs. post-deployment metrics in GA4, GSC, and Ads Manager:
- **Paid Impact:** Landing Page Conversion Rate (CVR) and CPA improvement on traffic routed from the matching hook.
- **Organic Impact:** GSC impressions, average position, and organic CTR for the mapped primary keyword cluster.
