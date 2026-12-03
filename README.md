# MPG_Campaigne

**Tech-Enabled Paid Social Ad Ops, Video Ad Production & Technical/On-Page SEO Agency**

> **Current Phase: Documentation & Pre-Code Validation (Do Not Scaffold App/DB Yet)**  
> All system architecture, payment/webhook contracts, pricing margin guardrails, and operational SOPs (`docs/01` through `docs/07`) are being finalized and validated on live sandbox workflows before initializing `supabase/migrations/` or Next.js application code. See the **5-Step Pre-Code Validation Checklist** in [docs/07-TECH-STACK-AND-TOOLING-RESEARCH.md](docs/07-TECH-STACK-AND-TOOLING-RESEARCH.md).

---

## Executive Summary

**MPG_Campaigne** is a productized growth execution agency combining three tightly coupled revenue engines under one technical roof:

1. **Video Ad Production:** Direct-response video ads engineered around testable hook angles and delivered in native multi-platform aspect ratios (`9:16` Reels/Stories/TikTok, `1:1` Feed, `16:9` In-Stream/YouTube) with strict revision and turnaround SLAs.
2. **Paid Social Ad Ops:** End-to-end tracking infrastructure (client-side Pixel + server-side Conversions API with `event_id` deduplication), standardized naming and UTM taxonomy, disciplined campaign trafficking, dual-founder 10-point pre-launch QA, and a 3-layer weekly diagnostic optimization loop.
3. **Technical & On-Page SEO:** Full-stack technical SEO hygiene (Google Search Console indexing, crawlability, Core Web Vitals, JSON-LD schema, internal linking) paired with search-intent landing page refinement that converts winning paid social ad hooks into high-converting organic and paid landing experiences.

By unifying creative hooks, server-side attribution telemetry, and landing page search/conversion architecture, MPG_Campaigne eliminates the disconnect between media buying, video production, and site conversion engineering.

---

## Documentation Index (`docs/`)

| Document | Audience | Purpose |
| :--- | :--- | :--- |
| [docs/01-ARCHITECTURE-AND-DATA-FLOW.md](docs/01-ARCHITECTURE-AND-DATA-FLOW.md) | Founders / Engineering | End-to-end ASCII data flow, Supabase/PostgreSQL schema (`clients`, `engagements`, `ad_campaigns`, `seo_tasks`), 5-stage Engagement Lifecycle State Machine, and Pixel + CAPI `event_id` deduplication spec. |
| [docs/02-PRICING-AND-SCOPE-MATRIX.md](docs/02-PRICING-AND-SCOPE-MATRIX.md) | Founders / Sales | Tier 1 (Creative Pack), Tier 2 (Creative + Full Ad Ops Launch), and Tier 3 (Monthly Growth Retainer) deliverables, pricing matrix, revision limits, ad spend rules, and turnaround SLAs. |
| [docs/03-SOP-AD-OPS-AND-QA.md](docs/03-SOP-AD-OPS-AND-QA.md) | Founders / Ad Ops | Exact Campaign/Ad Set/Ad naming formulas, standard UTM strings, 10-Point Pre-Launch QA Checklist (dual-founder sign-off), and 3-Layer Weekly Diagnostic Scorecard. |
| [docs/04-SOP-SEO-REFINEMENT.md](docs/04-SOP-SEO-REFINEMENT.md) | Founders / Marketing Lead | Technical SEO audit checklist (GSC, crawlability, CWV, schema, internal linking) and search-intent landing page refinement workflow tying paid ad hooks to on-page conversion elements. |
| [docs/05-CLIENT-ONBOARDING-TEMPLATES.md](docs/05-CLIENT-ONBOARDING-TEMPLATES.md) | Client-Facing | Guided client intake form, step-by-step Partner Access instructions for Meta Business Portfolio & Google Ads MCC (no password sharing), and 1-page Tier 1 DIY Video Ad Upload & Launch Guide. |
| [docs/06-CONTRACTOR-ROLE-AGREEMENT.md](docs/06-CONTRACTOR-ROLE-AGREEMENT.md) | Founders / HR | Ready-to-customize 1-page Role & Scope Agreement for onboarding the Digital Marketing Lead (48-hour SLAs, payout structure, least-privilege access, IP & confidentiality). |
| [docs/07-TECH-STACK-AND-TOOLING-RESEARCH.md](docs/07-TECH-STACK-AND-TOOLING-RESEARCH.md) | Founders / Engineering | Payment gateway comparison (PayMongo, HitPay, Stripe), tracking/SEO/video tool stack, planned portal stack, and 5-Step Pre-Code Validation Checklist. |

---

## 3-Person Team Ownership Matrix

| Role | Primary Owner | Core Responsibilities | Hard Gates & Sign-Off Authority |
| :--- | :--- | :--- | :--- |
| **Tech Founder 1**<br>*(Systems & Ad Ops Infra)* | Co-Founder (Infra) | • Client portal architecture & payment/checkout flows (PayMongo, HitPay, Stripe)<br>• Meta Pixel + server-side Conversions API (CAPI) setup & `event_id` deduplication<br>• UTM & campaign naming taxonomy governance<br>• Domain verification, DNS/SSL, & Technical SEO audits (GSC, crawlability, CWV, schema) | • Owns `1_ONBOARDING` -> `2_INFRA_AND_AUDIT` transition<br>• Co-signs **10-Point Pre-Launch QA Checklist** (Infra/Tracking checks)<br>• Exclusive admin on Supabase migrations & billing |
| **Tech Founder 2**<br>*(Production & Automation)* | Co-Founder (Production) | • Video editing & aspect-ratio mastering (`9:16`, `1:1`, `16:9`)<br>• Landing page builds & search-intent conversion refinements<br>• Internal automation tooling (asset packaging, UTM builders, diagnostic alerts)<br>• Co-QA sign-off prior to campaign activation | • Owns `3_PRODUCTION` creative/page delivery quality<br>• Co-signs **10-Point Pre-Launch QA Checklist** (Creative/LP/UX checks)<br>• Approves final asset exports before Tier 1/2/3 handoff |
| **Digital Marketing Lead**<br>*(Assigned Execution)* | Contractor | • Direct-response ad copywriting (primary text, headlines, descriptions)<br>• Video hook angles, scripts, & creative iteration briefs<br>• Audience research & segmentation strategy<br>• Campaign trafficking (drafted in `PAUSED` state) & on-page keyword briefs | • 48-hour turnaround SLA on assigned briefs & builds<br>• Operates under least-privilege Advertiser/Editor access<br>• Cannot launch campaigns without dual-founder QA sign-off |

---

## Standing Workspace Rules

See [AGENTS.md](AGENTS.md) for mandatory session rules covering Founder-only vs. client-facing document boundaries, campaign naming/UTM enforcement, and database/Git safety constraints.
