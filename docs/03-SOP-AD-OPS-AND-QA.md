# 03 — SOP: Ad Ops, Naming Taxonomy, Pre-Launch QA & Weekly Diagnostics

**Classification:** Founder-Only & Assigned Ad Ops Execution SOP  
**Primary Owners:** Tech Founder 1 (Governance & Telemetry), Tech Founder 2 (Co-QA), Digital Marketing Lead (Trafficking & Diagnostics)

---

## 1. Mandatory Naming Taxonomy

All platforms (Meta Ads, Google Ads, TikTok Ads) must adhere strictly to uppercase alphanumeric tokens separated by single underscores (`_`). Spaces, emojis, and special characters other than hyphens (`-`) inside sub-tokens are prohibited.

### 1.1 Campaign Level Formula
```text
[CLIENT]_[REGION]_[OBJECTIVE]_[AUDIENCE]_[YYYYMM]
```

| Token | Allowed Values / Format | Examples |
| :--- | :--- | :--- |
| `[CLIENT]` | 2–12 char uppercase `client_code` from Supabase `clients` table | `ACME`, `VELO`, `LUMINA` |
| `[REGION]` | ISO-3166-1 alpha-2 country code or `GLOBAL` / `NA` / `EU` | `US`, `UK`, `CA`, `AU`, `NA` |
| `[OBJECTIVE]` | `CONV` (Sales/Purchase), `LEAD` (Lead Gen), `TRAF` (Traffic), `RETARG` (Retargeting), `AWAR` (Reach/Video Views) | `CONV`, `LEAD` |
| `[AUDIENCE]` | `BROAD`, `LAL1PURCH`, `LAL2PURCH`, `INT-<THEME>`, `RETARG30D`, `CBO-TEST`, `ABO-TEST` | `BROAD`, `LAL2PURCH`, `RETARG30D` |
| `[YYYYMM]` | 4-digit year + 2-digit launch month | `202612` |

- **Valid Campaign Examples:**
  - `ACME_US_CONV_BROAD_202612`
  - `ACME_CA_LEAD_LAL2PURCH_202612`
  - `VELO_UK_RETARG_RETARG30D_202612`

### 1.2 Ad Set Level Formula
```text
[PLATFORM]_[FUNNEL]_[TARGETING]_[PLACEMENT]_[OPTIMIZATION]_[YYYYMM]
```

| Token | Allowed Values / Format | Examples |
| :--- | :--- | :--- |
| `[PLATFORM]` | `META`, `GOOG`, `TIK` | `META` |
| `[FUNNEL]` | `TOF` (Cold), `MOF` (Engagers), `BOF` (Cart/Site Visitors), `ALL` (Advantage+ / Full Funnel) | `TOF`, `BOF` |
| `[TARGETING]` | `OPEN-MF-25-54`, `LAL2-PURCH180D`, `INT-FITNESS`, `SITE30D-EXCPURCH` | `OPEN-MF-25-54` |
| `[PLACEMENT]` | `AUTO` (Advantage+), `FEED`, `REELS-STORIES`, `SEARCH`, `YTSHORTS` | `AUTO`, `REELS-STORIES` |
| `[OPTIMIZATION]` | `PURCH-7DC1DV`, `LEAD-7DC`, `MAXCONV`, `THRUPLAY` | `PURCH-7DC1DV` |
| `[YYYYMM]` | 6-digit year/month | `202612` |

- **Valid Ad Set Example:**
  - `META_TOF_OPEN-MF-25-54_AUTO_PURCH-7DC1DV_202612`

### 1.3 Ad Level Formula
```text
[CONCEPT]_[HOOK-ID]_[FORMAT]_[RATIO]_[LENGTH]_[ITERATION]
```

| Token | Allowed Values / Format | Examples |
| :--- | :--- | :--- |
| `[CONCEPT]` | Creative theme + sequence (`UGC01`, `FOUNDER02`, `DEMO01`, `STAT03`) | `UGC01`, `DEMO02` |
| `[HOOK-ID]` | Hook variation identifier (`H01`, `H02`, `H03`, `H04`) | `H01`, `H02`, `H03` |
| `[FORMAT]` | `VID` (Video), `IMG` (Static), `CAR` (Carousel) | `VID` |
| `[RATIO]` | `9x16`, `1x1`, `16x9`, `4x5` | `9x16`, `1x1`, `16x9` |
| `[LENGTH]` | Duration in seconds (`15s`, `30s`, `45s`, `NA` for static) | `30s` |
| `[ITERATION]` | Version / edit pass (`V1`, `V2`, `R1`) | `V1` |

- **Valid Ad Example:**
  - `UGC01_H02_VID_9x16_30s_V1`

---

## 2. Standard UTM Parameter String

Every paid ad destination URL MUST include the full 5-parameter UTM string. Never ship bare URLs or partial UTMs.

### 2.1 Dynamic Meta Ads URL Parameter String (Tier 2 & Tier 3)
Paste into Meta Ads Manager **Tracking > URL Parameters** box:
```text
utm_source={{site_source_name}}&utm_medium=paid_social&utm_campaign={{campaign.name}}&utm_content={{ad.name}}&utm_term={{adset.name}}
```

### 2.2 Dynamic Google Ads Tracking Template (Tier 2 & Tier 3)
```text
{lpurl}?utm_source=google&utm_medium=cpc&utm_campaign={campaignid}&utm_content={creative}&utm_term={keyword}
```
*(When Google Ads campaign naming is synced to GA4 via auto-tagging `gclid`, keep `utm_campaign` aligned with the `[CLIENT]_[REGION]_[OBJECTIVE]_[AUDIENCE]_[YYYYMM]` string where manual override is used for YouTube/Demand Gen).*

### 2.3 Static Pre-Built UTM String (Tier 1 DIY Delivery)
For Tier 1 clients who upload assets themselves, generate one explicit URL per ad variation:
```text
https://clientdomain.com/landing-page?utm_source=meta&utm_medium=paid_social&utm_campaign=ACME_US_CONV_BROAD_202612&utm_content=UGC01_H02_VID_9x16_30s_V1&utm_term=META_TOF_OPEN_AUTO_PURCH
```

---

## 3. 10-Point Pre-Launch QA Checklist (Dual-Founder Sign-Off Gate)

**Hard Rule:** All newly trafficked campaigns MUST remain `PAUSED` until all 10 checks pass and **both Tech Founder 1 and Tech Founder 2** record sign-off (`founder1_qa_approved_at` and `founder2_qa_approved_at` in `ad_campaigns`).

| # | Check Item | Verification Criteria | Verification Method / Tool | Primary Verifier | Gate |
| :-: | :--- | :--- | :--- | :--- | :--- |
| **1** | **Partner Access & Billing Card** | Client's own payment method is active and valid on the Ad Account; zero agency cards attached. | Meta Ad Account Settings > Payment Settings / Google Billing | Tech Founder 1 | `[ ] PASS` |
| **2** | **Domain Verification & Aggregated Events** | Client primary domain is verified in Meta Business Portfolio and mapped to the target Dataset/Pixel. | Meta Business Settings > Brand Safety > Domains | Tech Founder 1 | `[ ] PASS` |
| **3** | **Pixel + CAPI `event_id` Deduplication** | Test conversion fires both Browser and Server events with identical `event_id`, marked `Deduplicated` in Events Manager, with `EMQ >= 7.0`. | Meta Events Manager > Test Events | Tech Founder 1 | `[ ] PASS` |
| **4** | **Conversion Event & Attribution Window** | Ad Set optimization event matches `engagements.primary_conversion_event` (e.g., `Purchase` or `Lead`) with `7-day click / 1-day view`. | Ads Manager > Ad Set Level > Conversion | Tech Founder 1 | `[ ] PASS` |
| **5** | **Naming Taxonomy Compliance** | Campaign, Ad Set, and Ad names match exact Section 1 regex/formulas with zero spaces or typos. | Ads Manager Export / Supabase `chk_campaign_naming_taxonomy` | Tech Founder 1 | `[ ] PASS` |
| **6** | **UTM Parameter Validation** | Full 5-parameter UTM string (`utm_source`, `utm_medium`, `utm_campaign`, `utm_content`, `utm_term`) appended; test click resolves `200 OK` without stripping query params on redirects. | Live Preview Link + Browser Network Tab | Tech Founder 1 | `[ ] PASS` |
| **7** | **Aspect Ratio & Placement Mapping** | `9:16` mapped strictly to Reels/Stories/Shorts; `1:1` mapped to Feeds; `16:9` mapped to In-Stream/Landscape; no unintended auto-cropping or safe-zone text clipping. | Meta Ad Preview across all placements | Tech Founder 2 | `[ ] PASS` |
| **8** | **Video Audio, Captions & Creative QA** | Crisp 1080p export, burned-in captions typo-free, audio normalized (-14 LUFS), first 3-second hook renders cleanly, Advantage+ Creative auto-music/enhancements disabled if off-brand. | Side-by-side Asset & Ad Preview playback | Tech Founder 2 | `[ ] PASS` |
| **9** | **Ad Copy, CTA & Landing Page Match** | Primary text, headline, CTA button (`Shop Now` / `Learn More`), and landing page H1/offer match 100% with zero broken links or outdated promos. | Ad Preview + Destination LP visual check | Tech Founder 2 | `[ ] PASS` |
| **10** | **Budget, Schedule & Geo/Age Guardrails** | Daily/lifetime budget matches approved media plan; correct currency, time zone, geo exclusions, and age/gender caps; no accidental `+$00` typo on budget. | Ads Manager Bulk Review Column | Tech Founder 1 & Tech Founder 2 | `[ ] PASS` |

### Dual-Founder Sign-Off Block (Log in Supabase `ad_campaigns`)
- **Tech Founder 1 (Infra/Tracking/Budget QA):** `________________________` | Timestamp (UTC): `________________`
- **Tech Founder 2 (Creative/Placement/LP QA):** `________________________` | Timestamp (UTC): `________________`

---

## 4. Three-Layer Weekly Diagnostic Scorecard (Tier 3)

Every Monday by 16:00, the Digital Marketing Lead and Tech Founder 1 evaluate rolling 7-day data top-down across three diagnostic layers. Never change bids or audiences before isolating whether the bottleneck is **Delivery**, **Creative**, or **Business/Funnel**.

### Layer 1: Delivery Health *(Are we reaching the right auction efficiently?)*

| Metric | Healthy Benchmark | Warning Threshold | Concrete Diagnostic Action |
| :--- | :--- | :--- | :--- |
| **CPM (Cost per 1,000 Impressions)** | Within ±20% of account 30-day baseline | `> +35%` vs. baseline or sudden spike | Check audience size (too narrow?), review frequency/overlap, inspect landing page load/policy flags, broaden to `OPEN` targeting or test fresh creative angle. |
| **Frequency (7-Day Rolling)** | `1.1 – 2.2` (TOF), `2.0 – 4.5` (BOF) | `> 2.8` (TOF) or `> 5.5` (BOF) with rising CPA | Audience saturation detected. Rotate in 2 new hook variations, expand geo/broad targeting, or cap BOF retargeting budget to <= 15% of total spend. |
| **Spend Pacing & Learning Status** | 90–105% of daily target; exits Learning (<50 events/7d resolved) | `< 75%` spend or stuck in `Learning Limited` | Consolidate fragmented ad sets into fewer CBO/Advantage+ ad sets; verify bid cap is not choking delivery. |

### Layer 2: Creative Resonance *(Is the video stopping the scroll and earning the click?)*

| Metric & Formula | Healthy Benchmark | Failure / Fatigue Threshold | Concrete Diagnostic Action |
| :--- | :--- | :--- | :--- |
| **Thumbstop Rate (Hook Rate)**<br>`3-Second Video Plays / Impressions` | `>= 30%` *(Top tier: `>= 38%`)* | **`< 25%`** | **Hook failure.** Keep body/offer intact; brief Tech Founder 2 on **3 new 3-second visual/text hooks** (`H04`–`H06`) for immediate swap. |
| **Hold Rate**<br>`ThruPlays / 3-Second Video Plays` | `>= 20%` | `< 15%` | **Mid-video drop-off.** Tighten pacing at seconds 3–12, add pattern-interrupt B-roll every 2–3 seconds, or clarify value prop earlier. |
| **Outbound Link CTR**<br>`Outbound Clicks / Impressions` | `>= 1.25%` | **`< 1.0%`** | **CTA / Copy / Angle mismatch.** Rewrite primary text opening 2 lines, test direct-benefit headline, strengthen end-card CTA, and verify ad-to-offer fit. |
| **Winning Hook Graduation** | `Thumbstop >= 32%` AND `Link CTR >= 1.5%` | N/A *(Winner Signal)* | Tag `HOOK-ID` as winner and feed headline/angle directly into **SEO Landing Page Refinement** ([docs/04-SOP-SEO-REFINEMENT.md](04-SOP-SEO-REFINEMENT.md)). |

### Layer 3: Business Outcomes *(Is traffic converting profitably into revenue?)*

| Metric & Formula | Healthy Benchmark | Warning / Action Threshold | Concrete Diagnostic Action |
| :--- | :--- | :--- | :--- |
| **CPA (Cost Per Acquisition)** | `<= Client Target CPA` | `> +25%` above Target CPA over 7 days (with healthy CTR) | Traffic is clicking but not converting: audit **Landing Page CVR** (`< 2.0%` ecom / `< 8.0%` lead), check checkout friction, verify CAPI `EMQ >= 7.0`, and align LP hero with winning ad hook. |
| **Platform ROAS vs. CAPI Verified ROAS** | `>= Client Break-Even ROAS x 1.3` | `< Break-Even ROAS` over 7–14 days | Pause bottom-20% spend-wasting ad sets/ads; reallocate budget to top-quartile ROAS ad concepts; audit AOV/bundle offer on landing page. |
| **MER (Marketing Efficiency Ratio)**<br>`Total Store Revenue / Total Paid Ad Spend` | `>= 3.0` *(or client-specific target)* | Declining `> 15%` MoM while platform ROAS looks flat | Platform over-attribution suspected. Audit `event_id` deduplication, check branded search cannibalization, shift budget toward TOF net-new acquisition + organic SEO capture. |
