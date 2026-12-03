# 02 — Pricing & Scope Matrix

**Classification:** Founder-Only Commercial & Scope Governance  
**Primary Owners:** Tech Founder 1 & Tech Founder 2

---

## 1. Service Tier Comparison Matrix

| Dimension | Tier 1: Video Ad Creative Pack | Tier 2: Creative + Full Ad Ops Launch | Tier 3: Monthly Growth Retainer |
| :--- | :--- | :--- | :--- |
| **Engagement Model** | One-Time Project | One-Time Launch Setup | Monthly Recurring Subscription |
| **Baseline Rate Card (USD)** | **\$1,250** flat | **\$2,750** flat | **\$3,500 / month** *(3-month min recommended)* |
| **Target Client Profile** | Brands with in-house media buyers needing high-converting video assets ready to upload | Brands launching paid social from scratch or fixing broken tracking & ad account structure | Scaling brands needing continuous creative hook testing, weekly ad optimization, & SEO growth |
| **Video Ad Deliverables** | 1 Core Concept x **3 Hook Variations** (3 final ads) | 1 Core Concept x **3 Hook Variations** (3 final ads) | **4 New Hook/Concept Variations / month** + winning iteration cuts |
| **Aspect Ratio Exports** | `9:16` (Reels/Stories/TikTok), `1:1` (Feed), `16:9` (YouTube/In-Stream) — **9 total video files** | `9:16`, `1:1`, `16:9` — **9 total video files** | `9:16`, `1:1`, `16:9` for every monthly concept |
| **Ad Copy & Hook Angles** | 3 hook scripts + matching primary text & headline sheet | 3 hook scripts + full campaign/ad set/ad copy matrix | Ongoing weekly copy angles & hook script testing |
| **UTM & Naming Links** | Pre-built static UTM links matching agency taxonomy | Dynamic UTM strings + full Campaign/Ad Set/Ad taxonomy build | Ongoing taxonomy enforcement across all tests |
| **Tracking & Infra (Pixel/CAPI)** | Not included (DIY) | **Included:** Meta Pixel + CAPI `event_id` deduplication, Google Tag, Domain Verification | **Included:** Continuous EMQ monitoring, CAPI health checks, & conversion validation |
| **Campaign Trafficking & QA** | Not included — **1-Page DIY Upload & Launch Guide** provided | **Included:** Full campaign build (PAUSED) + Dual-Founder **10-Point QA** + **72h Pacing Check** | **Included:** Continuous trafficking, weekly **3-Layer Diagnostic Scorecard**, bid/budget pacing |
| **Technical & On-Page SEO** | Not included | Not included | **Included:** Monthly Technical SEO audit/fixes + search-intent landing page refinements |
| **Lifecycle Terminal Stage** | `4_QA_AND_HANDOFF` | `5_LIVE_AND_OPTIMIZE` *(closes after 72h check)* | `5_LIVE_AND_OPTIMIZE` *(continuous monthly loop)* |

---

## 2. Detailed Tier Breakdowns

### Tier 1 — Video Ad Creative Pack (DIY Asset Delivery)
- **Purpose:** Deliver plug-and-play, direct-response video creative engineered for paid social without agency media-buying management.
- **Exact Deliverables:**
  1. Direct-response script & creative brief covering **1 core angle with 3 distinct 3-second hook variations** (`H01` Problem/Pain, `H02` Social Proof/Outcome, `H03` Curiosity/Pattern Interrupt).
  2. Professionally edited video files exported in **three native aspect ratios** (`9:16`, `1:1`, `16:9`) = **9 MP4 files** (H.264, 1080p, loudness normalized to -14 LUFS, burned-in captions).
  3. **Pre-built UTM links** formatted to agency taxonomy for each ad variation.
  4. **1-Page DIY Video Ad Upload & Launch Guide** (see [docs/05-CLIENT-ONBOARDING-TEMPLATES.md](05-CLIENT-ONBOARDING-TEMPLATES.md#3-tier-1-diy-video-ad-upload--launch-guide)).
- **Exclusions:** No ad account access, no Pixel/CAPI installation, no campaign trafficking, no post-launch optimization.

### Tier 2 — Creative + Full Ad Ops Launch (One-Time Setup)
- **Purpose:** Eliminate technical attribution leaks and launch errors by pairing Tier 1 creative with bulletproof tracking and a QA-verified campaign launch.
- **Exact Deliverables:**
  1. **Everything in Tier 1** (3 hook variations x 3 ratios, copy matrix, UTMs).
  2. **Tracking & Attribution Infrastructure:** Client-side Pixel + server-side Conversions API (CAPI) setup with `event_id` deduplication verified (`EMQ >= 7.0`), plus domain verification in Meta Business Portfolio.
  3. **Campaign Architecture & Trafficking:** Audience research, Campaign/Ad Set/Ad creation following exact naming formulas, drafted in `PAUSED` state.
  4. **10-Point Pre-Launch QA Sign-Off:** Joint review by Tech Founder 1 and Tech Founder 2 before activating spend.
  5. **72-Hour Post-Launch Pacing Check:** Audit of spend pacing, CPM, CAPI deduplication firing on live traffic, and early diagnostic flags at T+72 hours, followed by clean handoff to the client's team.

### Tier 3 — Monthly Growth Retainer (Ad Ops + SEO)
- **Purpose:** Compound paid acquisition and organic conversion efficiency every month through iterative creative testing, telemetry-driven optimization, and landing page/SEO engineering.
- **Exact Deliverables:**
  1. **Ongoing Creative Testing:** 4 new video hook/concept deliverables per month (exported in `9:16`, `1:1`, `16:9`) targeting weak creative metrics (`Thumbstop < 25%` or `Link CTR < 1%`).
  2. **Weekly Diagnostic Optimization:** Weekly **3-Layer Diagnostic Scorecard** (Delivery Health -> Creative Resonance -> Business Outcomes) delivered every Monday/Tuesday with concrete budget, audience, and creative actions.
  3. **Monthly Technical SEO Maintenance:** Continuous Google Search Console monitoring, crawl/index hygiene, Core Web Vitals checks, JSON-LD schema updates, and internal linking enhancements.
  4. **Search-Intent Landing Page Refinement:** Translating winning high-CTR paid social hooks into on-page H1s, subheads, proof blocks, and conversion-rate elements (see [docs/04-SOP-SEO-REFINEMENT.md](04-SOP-SEO-REFINEMENT.md)).

---

## 3. Scope Guardrails & Commercial Rules

### 3.1 Revision Policy (Strict 2-Round Cap)
- Every video deliverable includes **a maximum of 2 revision rounds**.
- **Included in a revision round:** Caption corrections, pacing adjustments, music/SFX volume tweaks, CTA end-card swaps, or substituting existing B-roll within the approved script.
- **Not included (billed as a new concept / change order):** Changing the core product offer, re-writing the approved script after editing begins, or requesting a 4th hook variation outside the 3-hook scope.
- Revision feedback must be consolidated into a single timestamped list per round.

### 3.2 Ad Spend & Billing Boundary
- **100% of media ad spend is paid directly on the client's own credit/debit card** attached to the client's Meta Ad Account / Google Ads CID.
- MPG_Campaigne **never** fronts media spend, holds client ad spend in escrow, or marks up platform ad spend.
- Agency fees cover creative production, technical infrastructure, Ad Ops management, and SEO services only.
- If a client's payment method fails in Meta/Google Ads, paused delivery does not extend monthly retainer billing cycles.

### 3.3 Turnaround SLAs

| Milestone / Action | SLA Window | Responsible Owner(s) | Clock Starts When |
| :--- | :--- | :--- | :--- |
| **Onboarding Kickoff & Partner Access Request** | **< 24 hours** (1 business day) | Tech Founder 1 | Stripe checkout + intake form completed |
| **Tracking Audit / Pixel + CAPI Setup (T2/T3)** | **3 business days** | Tech Founder 1 | Partner Access + CMS/DNS access verified |
| **Hook Angles, Scripts & Copy Matrix** | **2 business days (48 hours)** | Digital Marketing Lead | Intake + raw brand/product assets received |
| **First Video Cut (`9:16`, `1:1`, `16:9`)** | **4 business days** | Tech Founder 2 | Script approved + raw footage received |
| **Video Revision Turnaround (Rounds 1 & 2)** | **2 business days (48 hours)** | Tech Founder 2 | Consolidated timestamped client feedback received |
| **Campaign Trafficking + 10-Point QA (T2/T3)** | **2 business days (48 hours)** | Marketing Lead -> F1 + F2 | Final creative approved & CAPI verified |
| **Post-Launch Pacing & Telemetry Check** | **T + 72 hours** | Tech Founder 1 + Marketing Lead | Campaign switched to `ACTIVE` |
| **Weekly Diagnostic Scorecard (Tier 3)** | **Every Monday by 16:00 local** | Marketing Lead + Tech Founder 1 | Rolling 7-day live data window |
| **Monthly Technical SEO & LP Refinement (Tier 3)** | **First 10 business days / month** | Tech Founder 1 + Founder 2 + Marketing Lead | Monthly retainer billing cycle clears |

### 3.4 Out-of-Scope Change Orders
Any request falling outside the purchased tier (e.g., full website rebuild from scratch, custom backend ERP integrations, raw studio product photography shoots, or >2 video revision rounds) requires a written Scope Add-On quote approved before work begins.
