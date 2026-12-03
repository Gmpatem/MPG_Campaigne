# AGENTS.md — MPG_Campaigne Workspace Rules

Standing conventions for all Antigravity sessions operating in `E:\projects\MPG_ campaigne`.

---

## 1. Repository & Document Separation Policy

Strictly separate **Founder-Only System / Financial Documentation** from **Client-Facing Deliverables**:

| Classification | Permitted Locations | Contents | Sharing Rule |
| :--- | :--- | :--- | :--- |
| **Founder-Only (Internal)** | `AGENTS.md`, `README.md`, `docs/01-*`, `docs/02-*` (internal margin/SLA rules), `docs/03-*`, `docs/04-*`, `docs/06-*`, `supabase/` (future), `src/` (internal tooling) | Architecture, database schemas, contractor payouts, internal QA gates, agency pricing logic, operational SOPs | Never copy, link, or leak into client portals, client PDFs, or client-facing folders |
| **Client-Facing Deliverables** | `docs/05-CLIENT-ONBOARDING-TEMPLATES.md`, future `deliverables/<client>/` | Intake forms, partner access guides, DIY upload guides, creative exports, client reports, keyword briefs | Must contain zero references to contractor rates, internal margins, or founder-only system internals |

When generating client-facing artifacts or future portal UI views, verify that no internal payout tables, contractor terms, or internal database credentials are exposed.

---

## 2. Mandatory Ad Ops Naming Taxonomy & UTM Governance

All Ad Ops templates, campaign builders, database seeds, and reporting scripts MUST enforce the exact naming and UTM conventions defined in [docs/03-SOP-AD-OPS-AND-QA.md](docs/03-SOP-AD-OPS-AND-QA.md).

### Campaign Level Formula
```text
[CLIENT]_[REGION]_[OBJECTIVE]_[AUDIENCE]_[YYYYMM]
```
- **Example:** `ACME_US_CONV_LAL2PURCH_202612`
- Use uppercase alphanumeric tokens separated by single underscores (`_`). Never include spaces or special characters.

### Ad Set & Ad Level Formulas
- **Ad Set:** `[PLATFORM]_[FUNNEL]_[TARGETING]_[PLACEMENT]_[OPTIMIZATION]_[YYYYMM]`
- **Ad:** `[CONCEPT]_[HOOK-ID]_[FORMAT]_[RATIO]_[LENGTH]_[ITERATION]`

### Standard UTM Parameter String
- **Dynamic (Meta Ads / Trafficked Campaigns):**
  ```text
  ?utm_source={{site_source_name}}&utm_medium=paid_social&utm_campaign={{campaign.name}}&utm_content={{ad.name}}&utm_term={{adset.name}}
  ```
- **Static (Tier 1 Pre-Built DIY Links):**
  ```text
  ?utm_source=meta&utm_medium=paid_social&utm_campaign=[CLIENT]_[REGION]_[OBJECTIVE]_[AUDIENCE]_[YYYYMM]&utm_content=[CONCEPT]_[HOOK-ID]_[FORMAT]_[RATIO]_[LENGTH]_[ITERATION]&utm_term=[ADSET_TOKEN]
  ```

Never generate an Ad Ops template, tracking link, or campaign configuration that omits `utm_source`, `utm_medium`, `utm_campaign`, `utm_content`, or `utm_term`.

---

## 3. Database, Migration & Git Safety Rules

1. **Never modify database migration files** (e.g., `supabase/migrations/*.sql`) without explicit user confirmation.
2. **Never force-push to remote** (`git push --force`, `git push -f`, or `git push --force-with-lease`) without explicit user confirmation.
3. **Never push unrequested commits** to remote branches, and never commit `.env`, `.env.local`, API keys, Meta/Google access tokens, or client PII.
4. **Dual-Founder QA Gate:** Any future automation that interacts with live Meta Marketing API or Google Ads API must default newly created campaigns/ad sets to `PAUSED` until both Tech Founder 1 and Tech Founder 2 sign off on the 10-Point Pre-Launch QA Checklist.

---

## 4. Documentation Standards

- Keep the `docs/` index in [README.md](README.md) synchronized whenever files are added, renamed, or removed.
- Write concrete tables, schemas, formulas, and checklists—never leave `TBD` or empty placeholder sections.
- Ensure state names (`1_ONBOARDING`, `2_INFRA_AND_AUDIT`, `3_PRODUCTION`, `4_QA_AND_HANDOFF`, `5_LIVE_AND_OPTIMIZE`) remain identical across documentation, SQL enums/constraints, and future application code.
