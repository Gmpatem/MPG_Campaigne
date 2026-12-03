# 01 — Architecture & Data Flow

**Classification:** Founder-Only Internal Engineering & Systems Spec  
**Primary Owners:** Tech Founder 1 (Systems & Infra) & Tech Founder 2 (Production & Automation)

---

## 1. End-to-End Agency Data Flow

```text
+---------------------------------------------------------------------------------------------------+
| STAGE 1: INTAKE & CHECKOUT                                                                        |
|  [Client] ---> [Portal / Stripe Checkout] ---> [Webhook: checkout.session.completed]              |
|                     |                                  |                                          |
|                     v                                  v                                          |
|             [Guided Intake Form] ------------> [Supabase: clients + engagements]                  |
|             (Tier, URLs, Conversion Event)     State: 1_ONBOARDING                                |
+---------------------------------------------------------------------------------------------------+
                                                         |
                                                         v
+---------------------------------------------------------------------------------------------------+
| STAGE 2: ONBOARDING & PARTNER ACCESS (State: 1_ONBOARDING -> 2_INFRA_AND_AUDIT)                   |
|  [Client Grants Partner Access (No Passwords)]                                                    |
|     |-- Meta Business Portfolio (Partner ID) ---> Ad Account, Page, IG, Pixel/Dataset, Domain     |
|     |-- Google Ads MCC (10-digit CID) ----------> Google Ads, GTM, GA4, Search Console (GSC)      |
|     '-- CMS / Hosting / DNS Access -------------> Domain Verification + CAPI Server Endpoint      |
+---------------------------------------------------------------------------------------------------+
                                                         |
                         +-------------------------------+-------------------------------+
                         |                               |                               |
                         v                               v                               v
+---------------------------------+   +---------------------------------+   +-----------------------+
| TRACK A: CREATIVE & LP PROD     |   | TRACK B: TRACKING & AD OPS      |   | TRACK C: TECH/ON-PAGE |
| (State: 3_PRODUCTION)           |   | (State: 2_INFRA -> 3_PROD)      |   | SEO (Tier 3 / Add-on) |
|                                 |   |                                 |   |                       |
| [Marketing Lead]                |   | [Tech Founder 1]                |   | [Tech Founder 1]      |
|  - 3 Hook Angles & Scripts      |   |  - Domain Verification          |   |  - GSC/Crawl/CWV Audit|
|  - Ad Copy & Audience Matrix    |   |  - Pixel + CAPI event_id Dedup  |   |  - Schema & Linking   |
|         |                       |   |  - UTM & Naming Governance      |   |         |             |
|         v                       |   |         |                       |   |         v             |
| [Tech Founder 2]                |   |         v                       |   | [Marketing Lead + F2] |
|  - Video Edits (9:16, 1:1, 16:9)|   | [Marketing Lead]                |   |  - On-Page Keyword    |
|  - Landing Page Refinements     |   |  - Trafficks Campaigns (PAUSED) |   |    Briefs & LP Sync   |
+---------------------------------+   +---------------------------------+   +-----------------------+
                         |                               |                               |
                         +-------------------------------+-------------------------------+
                                                         |
                                                         v
+---------------------------------------------------------------------------------------------------+
| STAGE 4: QA & HANDOFF (State: 4_QA_AND_HANDOFF)                                                   |
|  - Tier 1: Founder 2 Asset QA + Pre-Built UTMs + 1-Page Upload Guide ---> Client ZIP / Portal     |
|  - Tier 2/3: 10-Point Pre-Launch QA Checklist ---> Dual-Founder Sign-Off (F1 + F2) ---> ENABLE    |
+---------------------------------------------------------------------------------------------------+
                                                         |
                                                         v
+---------------------------------------------------------------------------------------------------+
| STAGE 5: TELEMETRY & WEEKLY OPTIMIZATION LOOP (State: 5_LIVE_AND_OPTIMIZE)                        |
|  [Browser Pixel] ---(event_id)---+                                                                |
|                                  +--> [Meta / Google Events Manager] (48h Dedup Window)           |
|  [Server CAPI] -----(event_id)---+          |                                                     |
|                                             v                                                     |
|  72h Pacing Check ---> Weekly 3-Layer Diagnostic Scorecard (Delivery / Creative / Business)       |
|                                             |                                                     |
|        +------------------------------------+------------------------------------+                |
|        |                                    |                                    |                |
|        v                                    v                                    v                |
|  [Thumbstop <25% / CTR <1%]          [Winning Hook Angles]                [CPA / MER Off-Target]  |
|   -> New Hook Variations (T3)         -> Feed into SEO LP H1/Proof         -> Budget / Bid / LP   |
+---------------------------------------------------------------------------------------------------+
```

---

## 2. PostgreSQL / Supabase Core Schema

All core agency state resides in PostgreSQL (Supabase). Migrations are strictly versioned; never modify applied migration files without explicit founder confirmation.

```sql
-- Enable pgcrypto/uuid generation if not already active
CREATE EXTENSION IF NOT EXISTS "pgcrypto";

-- Enumerated types for strict state and tier governance
CREATE TYPE service_tier AS ENUM (
  'TIER_1_CREATIVE_PACK',
  'TIER_2_CREATIVE_AND_LAUNCH',
  'TIER_3_GROWTH_RETAINER'
);

CREATE TYPE engagement_stage AS ENUM (
  '1_ONBOARDING',
  '2_INFRA_AND_AUDIT',
  '3_PRODUCTION',
  '4_QA_AND_HANDOFF',
  '5_LIVE_AND_OPTIMIZE'
);

CREATE TYPE ad_platform AS ENUM (
  'META',
  'GOOGLE',
  'TIKTOK'
);

CREATE TYPE campaign_status AS ENUM (
  'DRAFT',
  'PAUSED_QA_PENDING',
  'QA_APPROVED',
  'ACTIVE',
  'PAUSED_OPTIMIZATION',
  'COMPLETED'
);

CREATE TYPE seo_task_category AS ENUM (
  'TECHNICAL_INDEXING',
  'TECHNICAL_CWV',
  'TECHNICAL_SCHEMA',
  'TECHNICAL_INTERNAL_LINKS',
  'ON_PAGE_INTENT_REFINEMENT'
);

CREATE TYPE seo_task_status AS ENUM (
  'BACKLOG',
  'IN_PROGRESS',
  'IN_REVIEW',
  'DEPLOYED',
  'VERIFIED'
);

-- 1. Clients: Legal entity, billing contact, and external platform identifiers
CREATE TABLE clients (
  id                     UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  client_code            VARCHAR(12) NOT NULL UNIQUE, -- Short uppercase code used in naming taxonomy e.g. 'ACME'
  company_name           TEXT NOT NULL,
  primary_contact_name   TEXT NOT NULL,
  primary_contact_email  TEXT NOT NULL UNIQUE,
  website_url            TEXT NOT NULL,
  primary_region         VARCHAR(8) NOT NULL DEFAULT 'US',
  stripe_customer_id     TEXT UNIQUE,
  meta_business_id       TEXT,
  meta_ad_account_id     TEXT,
  meta_pixel_id          TEXT,
  google_ads_cid         TEXT,
  gsc_property_url       TEXT,
  partner_access_verified BOOLEAN NOT NULL DEFAULT FALSE,
  created_at             TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at             TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  CONSTRAINT chk_client_code_upper CHECK (client_code ~ '^[A-Z0-9]{2,12}$')
);

-- 2. Engagements: Tracks purchased tier, 5-stage lifecycle state, and SLAs
CREATE TABLE engagements (
  id                     UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  client_id              UUID NOT NULL REFERENCES clients(id) ON DELETE CASCADE,
  tier                   service_tier NOT NULL,
  stage                  engagement_stage NOT NULL DEFAULT '1_ONBOARDING',
  billing_status         TEXT NOT NULL CHECK (billing_status IN ('PAID', 'ACTIVE_SUBSCRIPTION', 'PAST_DUE', 'CANCELED')),
  stripe_subscription_id TEXT,
  primary_conversion_event TEXT NOT NULL, -- e.g., 'Purchase', 'Lead', 'CompleteRegistration'
  target_landing_page    TEXT NOT NULL,
  revisions_used         INTEGER NOT NULL DEFAULT 0 CHECK (revisions_used >= 0 AND revisions_used <= 2),
  revisions_max          INTEGER NOT NULL DEFAULT 2,
  kickoff_at             TIMESTAMPTZ,
  launch_target_at       TIMESTAMPTZ,
  handoff_completed_at   TIMESTAMPTZ,
  created_at             TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at             TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- 3. Ad Campaigns: Enforces naming taxonomy, UTM parameters, and dual-founder QA gates
CREATE TABLE ad_campaigns (
  id                       UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  engagement_id            UUID NOT NULL REFERENCES engagements(id) ON DELETE CASCADE,
  client_id                UUID NOT NULL REFERENCES clients(id) ON DELETE CASCADE,
  platform                 ad_platform NOT NULL,
  external_campaign_id     TEXT,
  -- Enforces [CLIENT]_[REGION]_[OBJECTIVE]_[AUDIENCE]_[YYYYMM]
  campaign_name            TEXT NOT NULL,
  objective_code           VARCHAR(16) NOT NULL, -- e.g. 'CONV', 'LEAD', 'TRAF'
  audience_code            VARCHAR(32) NOT NULL, -- e.g. 'LAL2PURCH', 'BROAD', 'RETARG30D'
  launch_yyyymm            CHAR(6) NOT NULL CHECK (launch_yyyymm ~ '^[0-9]{6}$'),
  utm_template             TEXT NOT NULL,
  daily_budget_cents       INTEGER NOT NULL CHECK (daily_budget_cents >= 0),
  currency_code            CHAR(3) NOT NULL DEFAULT 'USD',
  status                   campaign_status NOT NULL DEFAULT 'DRAFT',
  capi_dedup_verified      BOOLEAN NOT NULL DEFAULT FALSE,
  founder1_qa_approved_at  TIMESTAMPTZ,
  founder2_qa_approved_at  TIMESTAMPTZ,
  activated_at             TIMESTAMPTZ,
  pacing_72h_checked_at    TIMESTAMPTZ,
  created_at               TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at               TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  CONSTRAINT chk_campaign_naming_taxonomy CHECK (
    campaign_name ~ '^[A-Z0-9]+_[A-Z0-9]+_[A-Z0-9]+_[A-Z0-9-]+_[0-9]{6}$'
  ),
  CONSTRAINT chk_dual_founder_before_active CHECK (
    status <> 'ACTIVE' OR (
      founder1_qa_approved_at IS NOT NULL
      AND founder2_qa_approved_at IS NOT NULL
      AND capi_dedup_verified = TRUE
    )
  )
);

-- 4. SEO Tasks: Tracks technical audits and paid-hook-to-landing-page refinements
CREATE TABLE seo_tasks (
  id                     UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  engagement_id          UUID NOT NULL REFERENCES engagements(id) ON DELETE CASCADE,
  client_id              UUID NOT NULL REFERENCES clients(id) ON DELETE CASCADE,
  category               seo_task_category NOT NULL,
  title                  TEXT NOT NULL,
  target_url             TEXT NOT NULL,
  primary_keyword        TEXT,
  linked_winning_hook_id TEXT, -- Maps high-CTR paid ad hook ID (e.g. 'UGC01_H02') to LP copy
  assigned_role          TEXT NOT NULL CHECK (assigned_role IN ('TECH_FOUNDER_1', 'TECH_FOUNDER_2', 'MARKETING_LEAD')),
  priority               INTEGER NOT NULL DEFAULT 2 CHECK (priority BETWEEN 1 AND 3), -- 1=High, 2=Med, 3=Low
  status                 seo_task_status NOT NULL DEFAULT 'BACKLOG',
  verification_notes     TEXT,
  due_at                 TIMESTAMPTZ,
  completed_at           TIMESTAMPTZ,
  created_at             TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at             TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Supporting indexes for portal & diagnostic queries
CREATE INDEX idx_engagements_client_stage ON engagements(client_id, stage);
CREATE INDEX idx_ad_campaigns_engagement_status ON ad_campaigns(engagement_id, status);
CREATE INDEX idx_seo_tasks_engagement_status ON seo_tasks(engagement_id, status);
```

---

## 3. Five-Stage Engagement Lifecycle State Machine

Every client engagement progresses linearly through five strict stages. Transitions require passing explicit **Exit Gates**.

```text
[1_ONBOARDING] ---> [2_INFRA_AND_AUDIT] ---> [3_PRODUCTION] ---> [4_QA_AND_HANDOFF] ---> [5_LIVE_AND_OPTIMIZE]
```

| Stage | Entry Trigger | Primary Owner(s) | Core Execution Activities | Mandatory Exit Gate (Pass/Fail) |
| :--- | :--- | :--- | :--- | :--- |
| **`1_ONBOARDING`** | Stripe checkout succeeds (`PAID` or `ACTIVE_SUBSCRIPTION`). | Tech Founder 1 | • Guided intake form submitted<br>• Client invited to Meta BM & Google MCC Partner Access guide<br>• Client record & `client_code` created in Supabase | 1. Intake form 100% complete.<br>2. Tier 1: Brand assets + raw footage received.<br>3. Tier 2/3: `partner_access_verified = TRUE` in Meta BM & Google MCC. |
| **`2_INFRA_AND_AUDIT`** | Exit gate of `1_ONBOARDING` passed. | Tech Founder 1 & Marketing Lead | • **Tier 1:** Pre-build UTM strings & naming taxonomy map.<br>• **Tier 2/3:** Verify domain, install Pixel + CAPI with `event_id`, test deduplication, audit historical ad account & GSC/CWV baseline (Tier 3). | 1. Naming taxonomy & UTM templates generated.<br>2. Tier 2/3: Domain verified + `capi_dedup_verified = TRUE` in Events Manager.<br>3. Tier 3: Baseline Technical SEO audit logged in `seo_tasks`. |
| **`3_PRODUCTION`** | Exit gate of `2_INFRA_AND_AUDIT` passed. | Digital Marketing Lead & Tech Founder 2 | • Marketing Lead writes 3 hook angles, ad copy, audience sheet, & keyword brief.<br>• Founder 2 edits video ratios (`9:16`, `1:1`, `16:9`) & refines landing page.<br>• Up to 2 client revision rounds applied.<br>• Marketing Lead trafficks Tier 2/3 campaigns as `PAUSED_QA_PENDING`. | 1. All 3 hook variations exported in `9:16`, `1:1`, `16:9`.<br>2. Client revisions signed off (`revisions_used <= 2`).<br>3. Tier 2/3: Campaigns drafted in ad account with exact naming & UTMs (`PAUSED`). |
| **`4_QA_AND_HANDOFF`** | Exit gate of `3_PRODUCTION` passed. | Tech Founder 1 & Tech Founder 2 | • **Tier 1:** Package ZIP/portal links + pre-built UTMs + 1-page DIY Upload Guide.<br>• **Tier 2/3:** Execute **10-Point Pre-Launch QA Checklist** (conversion events, billing card, UTMs, ratios, copy, placements). | 1. **Tier 1:** Deliverable bundle delivered & confirmed.<br>2. **Tier 2/3:** Both `founder1_qa_approved_at` and `founder2_qa_approved_at` recorded; campaigns switched to `ACTIVE`. |
| **`5_LIVE_AND_OPTIMIZE`** | **Tier 2/3:** Campaign `ACTIVE`.<br>*(Tier 1 ends at `4_QA_AND_HANDOFF`)* | Tech Founder 1, Founder 2, & Marketing Lead | • **T+72h:** Mandatory 72-hour pacing, spend, & CAPI Event Match Quality check.<br>• **Tier 3 Weekly:** Run 3-Layer Diagnostic Scorecard, rotate fatigued hooks (`Thumbstop < 25%`), and push winning hooks into SEO landing page refinements. | • **Tier 2:** 72h pacing check signed off -> engagement closed.<br>• **Tier 3:** Recurring weekly diagnostic & monthly SEO sprint cycle until canceled. |

---

## 4. Client-Side Pixel + Server-Side CAPI `event_id` Deduplication Specification

To prevent double-counting conversions while recovering signal lost to iOS ATT, ad blockers, and browser ITP, all Tier 2 and Tier 3 implementations MUST pair browser Pixel events with server-side Conversions API (CAPI) events sharing an identical `event_id`.

### 4.1 `event_id` Generation & Lifecycle

1. **Single Source of Truth:** Generate one unique `event_id` per user conversion attempt (never generate separate random IDs on client and server).
   - **Deterministic Pattern (Recommended for Purchases/Leads with DB IDs):**
     `evt_<conversion_name>_<order_or_lead_uuid>` (e.g., `evt_Purchase_9f8c2a10-4b12-4c99-a011-23f8e1a9d001`)
   - **Client-Generated UUID Pattern (For Micro-Events like `InitiateCheckout`):**
     Generate a UUID v4 in the browser (`crypto.randomUUID()`), send it in `fbq(..., { eventID })`, and forward the exact same `event_id` to the server CAPI endpoint (`/api/telemetry/capi`).
2. **Deduplication Window:** Meta deduplicates events only when **all four** conditions match within a **48-hour window**:
   - Same Pixel / Dataset ID
   - Same `event_name` (exact case-sensitive match, e.g., `Purchase` on both browser and server)
   - Same `event_id`
   - Valid `event_time` (Unix timestamp in seconds, within 7 days of receipt; target `< 60s` latency)

### 4.2 Browser Pixel Payload Example

```javascript
// Client-side execution upon conversion confirmation
const eventId = `evt_Purchase_${order.id}`;

window.fbq(
  'track',
  'Purchase',
  {
    value: order.totalAmount,
    currency: order.currency, // e.g., 'USD'
    content_ids: order.skuList,
    content_type: 'product'
  },
  {
    eventID: eventId // MUST match server CAPI payload event_id
  }
);
```

### 4.3 Server-Side CAPI Payload Specification

All PII fields in `user_data` MUST be normalized (trimmed, lowercased, digits-only for phone) and **SHA-256 hashed** before transmission. Never hash `client_ip_address`, `client_user_agent`, `fbp`, or `fbc`.

```json
{
  "data": [
    {
      "event_name": "Purchase",
      "event_time": 1796263754,
      "event_id": "evt_Purchase_9f8c2a10-4b12-4c99-a011-23f8e1a9d001",
      "action_source": "website",
      "event_source_url": "https://clientdomain.com/checkout/thank-you",
      "user_data": {
        "em": ["<sha256_lowercase_trimmed_email>"],
        "ph": ["<sha256_e164_digits_only_phone>"],
        "fn": ["<sha256_lowercase_first_name>"],
        "ln": ["<sha256_lowercase_last_name>"],
        "client_ip_address": "203.0.113.42",
        "client_user_agent": "Mozilla/5.0 ...",
        "fbp": "fb.1.1796263000123.1098115397",
        "fbc": "fb.1.1796263000123.IwAR0abc123..."
      },
      "custom_data": {
        "currency": "USD",
        "value": 149.00,
        "content_ids": ["SKU-101"],
        "content_type": "product"
      }
    }
  ]
}
```

### 4.4 Mandatory Verification Gates

Before setting `ad_campaigns.capi_dedup_verified = TRUE`, Tech Founder 1 must confirm in **Meta Events Manager > Test Events**:
1. Both `Browser` and `Server` rows appear for the test conversion event.
2. Meta displays **`Deduplicated`** next to the secondary event (typically Server) with matching `Event ID`.
3. **Event Match Quality (EMQ)** score for primary conversion (`Purchase` or `Lead`) is **`>= 7.0 / 10`**.
4. `_fbp` and `_fbc` cookies (captured from `fbclid` on landing) are preserved across checkout redirects.
