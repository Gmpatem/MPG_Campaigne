# 07 — Tech Stack & Tooling Research (Pre-Code Blueprint)

**Classification:** Founder-Only Internal Architecture & Operations Research  
**Primary Owners:** Tech Founder 1 (Systems, Payments & Tracking) & Tech Founder 2 (Production & Portal Tooling)

---

## 1. Payment & Checkout Comparison (Local PHP + International USD)

Because **MPG_Campaigne** serves both Philippine domestic brands (PHP via e-wallets/QR Ph/local cards) and international clients (USD/EUR cards & recurring retainers), checkout infrastructure is evaluated across three providers:

| Dimension | PayMongo *(Local PHP)* | HitPay *(Local PHP + Multi-Method)* | Stripe *(International USD / Subscriptions)* |
| :--- | :--- | :--- | :--- |
| **Monthly Platform Fee** | **₱0 / month** (Pay-as-you-go) | **₱0 / month** (Pay-as-you-go) | **\$0 / month** (Standard) / Stripe Billing % for subscriptions |
| **QR Ph** | ~1.34% | 1% or ₱20 minimum | Not supported |
| **GCash** | ~2.23% | 2.3% | Not supported |
| **Maya** | ~1.79% | Supported via e-wallet rails | Not supported |
| **Local Cards (PH)** | 3.125% + ₱13.39 | 3% + ₱15 | Cross-border FX applies |
| **International Cards** | 4.02% + ₱13.39 | 4% + ₱15 | 2.9% + \$0.30 (US/USD standard) + FX if applicable |
| **Link / Invoice / Recurring Add-On** | Included in Payment Links / Pages | **+0.2%** on Payment Links, Invoicing, & Recurring Billing | +0.5%–0.7% on Stripe Billing subscriptions |
| **Tax on Gateway Fees** | Excludes **12% VAT** on fees | Excludes **12% VAT** on fees | Region-dependent |
| **Settlement Speed** | Standard **2–7 business days** | Non-card payouts **T+1** | T+2 to T+7 (entity/country dependent) |
| **Best Fit for MPG_Campaigne** | Domestic PHP Tier 1 & Tier 2 one-time Payment Links + clean webhooks | Fast T+1 non-card PHP payouts, QR Ph, & Payment Links | Automated USD/EUR recurring Tier 3 retainers & global cards |

### Architectural Decision: Provider-Decoupled Payment Model
We **decouple** `payment_provider` (`PAYMONGO` | `HITPAY` | `STRIPE`), `payment_method` (e.g., `QR_PH`, `GCASH`, `MAYA`, `CARD_LOCAL`, `CARD_INTL`), and `currency` (`PHP` | `USD`) inside the `engagements` and `webhook_events` tables (see [docs/01-ARCHITECTURE-AND-DATA-FLOW.md](01-ARCHITECTURE-AND-DATA-FLOW.md)).
- **Phase 1 Launch:** Start immediately with **PayMongo or HitPay hosted Payment Links + Webhooks** (`payment.paid`) for zero-overhead local PHP/card onboarding without building custom checkout UI.
- **Phase 2 Expansion:** Plug in **Stripe Checkout / Stripe Billing** for automated USD Tier 3 subscriptions without altering database schemas or state machine transitions.

---

## 2. Tracking, Attribution & Ad Ops Stack

| Layer | Selected Tooling | Implementation & Governance Standard |
| :--- | :--- | :--- |
| **Tag & Server-Side Container** | **Google Tag Manager (Web + Server Container)** hosted via **Stape.io** or **Google Cloud Run** | Custom first-party subdomain `data.clientdomain.com` (CNAME DNS record) to extend cookie lifetime (`_fbp`, `_fbc`, GA4) and bypass browser ITP/ad-blocker drops. |
| **Meta Server-Side CAPI** | **Direct Node.js / Next.js Meta Conversions API endpoint** (`/api/telemetry/capi`) | Sends SHA-256 normalized PII (`em`, `ph`, `fn`, `ln`), `client_ip_address`, `client_user_agent`, `fbp`, `fbc`, and identical `event_id` matching browser `fbq('track', ..., { eventID })`. Minimum QA pass gate `EMQ >= 7.0/10`; **production target `EMQ > 8.5/10`**. |
| **Platform Access Governance** | **Meta Business Portfolio** + **Google Ads MCC** | Scoped **Partner Access** only—zero password sharing. Digital Marketing Lead is assigned **Advertiser / Manage Campaigns** least-privilege access only (never Finance/Admin). |
| **Reporting & Diagnostic Control** | **Looker Studio** + **Google Sheets (`_AD_OPS_CONTROL_SHEET`)** | `_AD_OPS_CONTROL_SHEET` houses the Naming & UTM Builder, 10-Point Pre-Launch QA Checklist, and weekly 3-Layer Diagnostic Scorecard tracking **Thumbstop Rate**, **Link CTR**, **CPA**, **ROAS**, and **MER**. |

---

## 3. Technical & On-Page SEO Tooling Stack

| Capability | Selected Tooling | Operational Role |
| :--- | :--- | :--- |
| **Indexing, Queries & CWV Field Data** | **Google Search Console (GSC)** | Primary source of truth for index coverage, XML sitemap status, canonical issues, manual actions, organic CTR, and CrUX field Core Web Vitals. |
| **Site Crawling & Technical Audits** | **Screaming Frog SEO Spider** *(Free tier up to 500 URLs)* | Crawl checks for `404`/`5xx`, redirect chains, missing/duplicate `<title>` & `<meta>`, canonical mismatches, orphan pages, and click depth `<= 3`. |
| **Performance & CWV Lab Diagnostics** | **PageSpeed Insights** + **Lighthouse CLI** | Pre- and post-deployment validation of `LCP <= 2.5s`, `INP <= 200ms`, and `CLS <= 0.1` on mobile and desktop templates. |
| **Keyword Research & Backlink Hygiene** | **Ahrefs Webmaster Tools** + **Google Keyword Planner** | Free site-verified crawl/backlink health monitoring + commercial keyword volume/CPC validation for On-Page Keyword & Hook Alignment Briefs. |

---

## 4. Video Ad Production & Creative Workflow Stack

| Workflow Step | Selected Tooling | Standard Operating Spec |
| :--- | :--- | :--- |
| **Editing & Multi-Ratio Mastering** | **CapCut Desktop** / **DaVinci Resolve** / **Adobe Premiere Pro** | Standard project templates with built-in **`9:16` (Reels/Stories/TikTok)**, **`1:1` (Feed)**, and **`16:9` (YouTube/In-Stream)** UI safe-zone overlays so burned-in captions and CTAs never clip under platform buttons. |
| **Hook Ideation & Scripting** | **Structured LLM Hook-Ideation Templates** | Prompted templates enforcing 3 distinct 3-second hook archetypes per concept: `H01` **Pain/Problem**, `H02` **Contrarian/Curiosity**, and `H03` **Direct Outcome/Social Proof**. |
| **Asset Storage & Delivery** | **Google Drive (`_CLIENT_TEMPLATE`)** | Standardized client folder tree (`01_Intake_Brand_Assets/`, `02_Raw_Footage/`, `03_Hook_Scripts_Copy/`, `04_Final_Exports/{9x16,1x1,16x9}/`, `05_SEO_Keyword_Briefs/`). |
| **Timestamped Client Review** | **Frame.io** *(or Drive timestamped review sheet)* | Enforces the **2-revision-round max** rule by requiring consolidated, frame-accurate timestamped feedback per round. |

---

## 5. Planned Portal Stack *(Deferred Until Pre-Code Checklist Passes)*

Do **not** scaffold application code or database migrations until all 5 Pre-Code Validation steps in Section 6 are completed and verified manually.

| Layer | Planned Technology | Purpose Once Validated |
| :--- | :--- | :--- |
| **Frontend & API Routes** | **Next.js (App Router) + TypeScript + Tailwind CSS** on **Vercel** | Client onboarding portal, status tracker (`1_ONBOARDING` -> `5_LIVE_AND_OPTIMIZE`), webhook receivers, and CAPI telemetry endpoint. |
| **Database & Auth** | **Supabase (PostgreSQL + RLS)** | Enforces `clients`, `engagements`, `ad_campaigns`, `seo_tasks`, and `webhook_events` with strict Row-Level Security separating founder-only and client-facing rows. |
| **Internal 3-Person Execution Board** | **Notion** or **Trello** | Lightweight daily execution board tracking 48-hour Digital Marketing Lead SLAs, Founder 2 edit queues, and Founder 1 QA gates before portal automation. |

---

## 6. Five-Step Pre-Code Validation Checklist

Complete all five gates **in order** before running `npx create-next-app` or creating `supabase/migrations/*.sql`:

| Step | Validation Gate | Concrete Acceptance Criteria | Owner(s) | Status |
| :---: | :--- | :--- | :--- | :---: |
| **1** | **Local Merchant Account Verified** | Apply for and receive full production approval on **PayMongo** and/or **HitPay** (KYC verified, webhook secret generated, test payment link settled). | Tech Founder 1 | `[ ]` |
| **2** | **PHP & USD Pricing + Margin Math Locked** | Finalize exact PHP and USD tier pricing in [docs/02-PRICING-AND-SCOPE-MATRIX.md](02-PRICING-AND-SCOPE-MATRIX.md) using the Unit Economics formula (including 12% VAT on gateway fees and contractor payouts). | Tech Founder 1 & Tech Founder 2 | `[ ]` |
| **3** | **Master Agency Accounts Registered** | Create master **Meta Business Portfolio**, **Google Ads MCC**, **GTM**, **GA4**, and **GSC** agency accounts and record real IDs in [docs/05-CLIENT-ONBOARDING-TEMPLATES.md](05-CLIENT-ONBOARDING-TEMPLATES.md). | Tech Founder 1 | `[ ]` |
| **4** | **Manual Google Sheet Validated on Sandbox Campaign** | Run `_AD_OPS_CONTROL_SHEET` (`Naming & UTM Builder` + `10-Point QA Checklist`) end-to-end on a live sandbox campaign to verify every column before mirroring into PostgreSQL. | Tech Founder 1, Founder 2 & Marketing Lead | `[ ]` |
| **5** | **All 7 Docs Locked on `origin/main`** | Review `docs/01` through `docs/07` for zero contradictions, commit, and push to `origin/main` prior to initializing `supabase/` or `src/`. | Tech Founder 1 & Tech Founder 2 | `[ ]` |
