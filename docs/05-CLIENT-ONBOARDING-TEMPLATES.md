# 05 — Client Onboarding Templates & Tier 1 DIY Guide

**Classification:** Client-Facing Deliverables  
**Usage:** Share Sections 1, 2, and 3 (for Tier 1) directly with clients via the Client Portal or onboarding email. Before sending, ensure Tech Founder 1 has populated the Agency Master Identifiers Block below. Contains zero internal pricing margins, contractor terms, or system secrets.

---

## 0. Agency Master Identifiers & Workspace Template

Populate these agency-owned identifiers once during Pre-Code Validation Step 3 (see [docs/07-TECH-STACK-AND-TOOLING-RESEARCH.md](07-TECH-STACK-AND-TOOLING-RESEARCH.md)) so every client receives ready-to-use partner IDs:

| Identifier / Asset | Master Value *(Fill Once Registered)* | Where Used |
| :--- | :--- | :--- |
| **Agency Meta Business Portfolio ID** | `[AGENCY_META_PARTNER_BM_ID]` | Section 2.1 (Meta Partner Access) |
| **Agency Google Ads MCC ID** | `[AGENCY_GOOGLE_MCC_ID]` *(e.g., `123-456-7890`)* | Section 2.2 (Google Ads Manager Link) |
| **Agency GTM / GA4 / GSC Ops Email** | `[AGENCY_OPS_GOOGLE_EMAIL]` | Section 2.3 (GTM, GA4, Search Console) |
| **Client Workspace Drive Template (`_CLIENT_TEMPLATE`)** | `[GDRIVE_CLIENT_TEMPLATE_URL]` | Duplicated per client as `engagements.external_workspace_url` |

### Standard `_CLIENT_TEMPLATE` Google Drive Structure
Each onboarded client receives a scoped clone of `_CLIENT_TEMPLATE` containing:
```text
[CLIENT_CODE]_[COMPANY_NAME]/
├── 01_Intake_and_Brand_Assets/      # Logos, fonts, brand guidelines, compliance notes
├── 02_Raw_Footage_and_Product/      # Client raw UGC, B-roll, product photography
├── 03_Hook_Scripts_and_Copy/        # 3 hook scripts + primary text/headline matrix + UTMs
├── 04_Final_Exports/
│   ├── 9x16_Reels_Stories_TikTok/   # Vertical exports (1080x1920)
│   ├── 1x1_Feed/                    # Square exports (1080x1080)
│   └── 16x9_Landscape_YouTube/      # Horizontal exports (1920x1080)
└── 05_SEO_and_Keyword_Briefs/       # Tier 3 technical audit summaries & on-page briefs
```

---

## 1. Guided Client Intake Form

Complete this intake form immediately after checkout so our team can begin setup within 24 business hours.

### Section A: Engagement & Brand Basics
1. **Company / Brand Name:** *(Legal or public brand name)*
2. **Primary Contact Name & Email:** *(Person approving creative & receiving weekly updates)*
3. **Service Tier Purchased:**
   - `[ ]` Tier 1 — Video Ad Creative Pack (DIY Asset Delivery)
   - `[ ]` Tier 2 — Creative + Full Ad Ops Launch (One-Time Setup)
   - `[ ]` Tier 3 — Monthly Growth Retainer (Ad Ops + SEO)
4. **Target Region(s) & Language(s):** *(e.g., United States / English, Canada / EN+FR)*

### Section B: Target Platforms & Budget
5. **Target Advertising Platforms:** *(Select all that apply)*
   - `[ ]` Meta Ads (Facebook & Instagram Reels / Stories / Feed)
   - `[ ]` Google Ads (Search / YouTube / Demand Gen)
   - `[ ]` TikTok Ads
6. **Planned Monthly Media Spend (Paid Directly on Your Ad Account Card):**
   - `[ ]` Under \$3,000/mo &nbsp; `[ ]` \$3,000–\$10,000/mo &nbsp; `[ ]` \$10,000–\$25,000/mo &nbsp; `[ ]` \$25,000+/mo

### Section C: Tracking Readiness & Conversion Goals
7. **Primary Landing Page URL:** *(Exact URL where paid traffic should land, e.g., `https://yourbrand.com/offer`)*
8. **Primary Conversion Event:** *(What single action defines success?)*
   - `[ ]` Purchase / Checkout Completed *(Provide average order value: `$_____`)*
   - `[ ]` Lead Form Submitted / Booked Call
   - `[ ]` Free Trial / Account Registration
9. **Current Tracking & CMS Stack:**
   - Website / Store Platform: `[ ]` Shopify &nbsp; `[ ]` Next.js / Custom &nbsp; `[ ]` Webflow &nbsp; `[ ]` WordPress / WooCommerce
   - Existing Meta Pixel / Dataset ID *(if any)*: `____________________`
   - Existing Google Tag Manager (GTM) or GA4 installed? `[ ]` Yes `[ ]` No `[ ]` Unsure
   - Server-side Conversions API (CAPI) currently active? `[ ]` Yes `[ ]` No `[ ]` Unsure

### Section D: Creative & Brand Assets
10. **Shared Asset Folder Link (Google Drive / Dropbox):** *(Include logos, brand fonts/colors, product photos, and raw UGC/product video clips)*
11. **Core Offer & Top 3 Customer Pain Points:** *(What problem do you solve, and why do customers choose you over competitors?)*
12. **Compliance / Claims Restrictions:** *(List any phrases, medical/financial claims, or competitor mentions we must avoid)*

---

## 2. Step-by-Step Partner Access Guide (No Password Sharing)

**Security Policy:** Never send us your personal Facebook, Google, or website passwords. Always grant scoped **Partner Access** through official platform permissions so you retain 100% ownership of your ad accounts, pixels, historical data, and billing card.

### 2.1 Granting Meta Business Portfolio (Business Manager) Partner Access
1. Open [business.facebook.com/settings](https://business.facebook.com/settings) and select your brand's **Business Portfolio**.
2. In the left sidebar, click **Users > Partners**.
3. Click **Add** -> **Give a partner access to your assets**.
4. Enter the **MPG_Campaigne Partner Business ID**: `[AGENCY_META_PARTNER_BM_ID]` and click **Next**.
5. Assign access to **all five** required asset types below:
   - **Pages:** Select your Facebook Page -> toggle **Content**, **Community activity**, **Ads**, and **Insights** (or Full Control if managing domain/lead forms).
   - **Ad Accounts:** Select your primary Ad Account -> toggle **Manage campaigns** and **View performance** (we do not need Finance/Billing admin; keep your own card attached).
   - **Datasets / Pixels:** Select your active Pixel/Dataset -> toggle **Manage dataset** (required for Tier 2/3 CAPI verification).
   - **Instagram Accounts:** Select your connected IG account -> toggle **Content** and **Ads**.
   - **Domains (Brand Safety & Suitability > Domains):** Confirm your domain is verified and share partner access if prompted.
6. Click **Save Changes**.

### 2.2 Granting Google Ads MCC (Manager Account) Access
1. Sign in to [ads.google.com](https://ads.google.com) and locate your **10-digit Customer ID** in the top-right corner (format: `123-456-7890`).
2. Send your 10-digit Customer ID to your onboarding contact (do **not** send login credentials).
3. MPG_Campaigne will initiate a Manager Link Request from our Google Ads MCC (`[AGENCY_GOOGLE_MCC_ID]`).
4. In your Google Ads account, go to **Admin > Access and security > Managers** tab.
5. Locate the pending request from **MPG_Campaigne MCC** and click **Accept**.

### 2.3 Granting Google Analytics 4, Tag Manager & Search Console Access *(Tier 2 & Tier 3)*
Add `[AGENCY_OPS_GOOGLE_EMAIL]` as a user on each tool below (no passwords needed):
- **Google Tag Manager (GTM):** `Admin > User Management > +` -> **Publish** permission on your Web/Server container.
- **Google Analytics 4 (GA4):** `Admin > Property Access Management > +` -> **Editor** role.
- **Google Search Console (Tier 3 SEO):** `Settings > Users and permissions > Add user` -> **Full** permission on your Domain property.

---

## 3. Tier 1 DIY Video Ad Upload & Launch Guide (1-Page Quickstart)

Thank you for partnering with **MPG_Campaigne**! Your Creative Pack includes **3 Hook Variations**, exported in **3 Native Aspect Ratios** (`9:16`, `1:1`, `16:9`), plus your **Pre-Built UTM Tracking Links** and **Ad Copy Sheet**. Follow these 5 steps to launch cleanly without cropping errors or broken attribution.

### Step 1: Unpack Your Creative Folder
Your delivery folder is organized by ratio and hook ID:
- `9x16_Reels_Stories_TikTok/` -> Use **exclusively** for Instagram/Facebook Reels, Stories, and TikTok.
- `1x1_Feed/` -> Use for Facebook & Instagram Feeds, Carousel/Explore grids.
- `16x9_Landscape_YouTube/` -> Use for YouTube In-Stream, Facebook In-Stream Video, and Audience Network.

### Step 2: Set Up Campaign & Ad Set Naming
In Meta Ads Manager, click **+ Create > Sales (or Leads)** and name your campaign and ad set using your provided taxonomy sheet:
- **Campaign Name:** `[CLIENT]_[REGION]_[OBJECTIVE]_[AUDIENCE]_[YYYYMM]`
- **Ad Set Settings:**
  - Conversion Location: **Website** (select your active Pixel and primary event, e.g., `Purchase` or `Lead`).
  - Audience: Broad / Advantage+ Audience (recommended) or your proven lookalike/interest audience.
  - Placements: Select **Advantage+ Placements** (recommended) so Meta auto-routes each ratio below.

### Step 3: Upload Multi-Ratio Creative Correctly (Do Not Skip!)
Inside each Ad (`UGC01_H01...`, `H02`, `H03`):
1. Under **Ad Creative > Media**, upload the **`1:1` file** as your primary Feed asset.
2. In the **Placement Customization** panel immediately after upload:
   - Click **Stories and Reels** (`9:16` vertical) -> click **Replace** -> upload the matching **`9:16` file**.
   - Click **Apps and Sites / In-Stream** (`16:9` horizontal) -> click **Replace** -> upload the matching **`16:9` file**.
3. **Turn OFF unwanted AI auto-edits:** Unless tested intentionally, disable *Add Music* and *Visual Touch-Ups* under Advantage+ Creative enhancements so your burned-in captions and hook pacing stay intact.

### Step 4: Paste Copy & Pre-Built UTM Links
1. Copy the **Primary Text**, **Headline**, and **Description** for each Hook ID (`H01`, `H02`, `H03`) from your included Copy Sheet.
2. Under **Destination > Website URL**, paste your clean landing page URL.
3. Under **Tracking > URL Parameters**, paste the **exact pre-built UTM string** from your delivery sheet (do not alter `utm_campaign` or `utm_content`—this is how GA4 and your CRM tell you which hook drove each sale).
4. Click **Preview URL** to confirm the page loads `200 OK` with all UTM parameters still visible in the browser address bar.

### Step 5: Publish & Follow the 72-Hour Rule
- **Do NOT touch budgets, targeting, or hooks during the first 72 hours** while Meta exits initial delivery calibration.
- **After 72 hours (7-day check recommended):** Evaluate each hook variation using our core benchmarks:
  - **Thumbstop Rate** (`3-sec plays / impressions`): Target `>= 25%` (`>= 30%` is strong).
  - **Outbound Link CTR**: Target `>= 1.0%` (`>= 1.25%` is strong).
  - Pause only clear underperformers after at least `1.5x–2x` your target CPA in spend, and scale budget on your winning hook!
