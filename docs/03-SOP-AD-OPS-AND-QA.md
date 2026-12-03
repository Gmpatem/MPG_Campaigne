# 03 · Campaign naming, QA and operations

**Founder-owned SOP.** Issue the Lead an assignment-specific staging worksheet. Only founders import or publish to production.

## Token dictionary · MPG-NAMES-1

| Level | Formula | Valid example |
|---|---|---|
| Campaign | [CLIENT]_[REGION]_[OBJECTIVE]_[AUDIENCE]_[YYYYMM] | ACME_PH_LEAD_LOCAL5KM_202612 |
| Ad set / group | [PLATFORM]_[FUNNEL]_[TARGETING]_[PLACEMENT]_[OPTIMIZATION]_[YYYYMM] | META_TOF_LOCAL5KM_AUTO_MSG_202612 |
| Ad | [CONCEPT]_[HOOK-ID]_[FORMAT]_[RATIO]_[LENGTH]_[ITERATION] | MENU01_H02_VID_9X16_15S_V1 |

Emit ASCII uppercase letters/digits only within each token. Join with one underscore. Reject blanks, internal hyphens, lowercase and invalid calendar months. Registry entries are approved by Founder 1 before use. Retain version on the build and archived names for existing campaigns.

| Field | Admitted values or issuance rule |
|---|---|
| CLIENT, REGION | Immutable registered client code of 2–12 characters. Region uses ISO two-letter codes or approved GLOBAL/EU regional scope. |
| OBJECTIVE, AUDIENCE | CONV, LEAD, TRAF, RETARG, AWAR. Audience examples BROAD, LAL2PURCH, RETARG30D, LOCAL3KM, LOCAL5KM. Register new audience definitions once. |
| PLATFORM, FUNNEL | META or GOOG. TOF, MOF, BOF or ALL. Future platforms require dictionary review. |
| TARGETING, PLACEMENT, OPTIMIZATION | Registered compact codes such as LOCAL5KM, OPEN, LAL2PURCH / AUTO, FEED, REELS, SEARCH / MSG, PURCH, LEAD, MAXCONV. Store human-readable settings in the manifest. |
| CONCEPT, HOOK-ID, FORMAT | Registered concept and sequence e.g. MENU01. Hook = H plus two or more digits. Format = VID, IMG or CAR. |
| RATIO, LENGTH, ITERATION | 9X16, 4X5, 1X1 or 16X9. Duration is positive integer seconds plus S, or NA for static. V plus a positive integer identifies the export iteration. |
| YYYYMM | Four-digit launch year and month 01 through 12 in the account timezone. |

### Destination links

**Meta managed** (query string)

```text
?utm_source={{site_source_name}}&utm_medium=paid_social&utm_campaign={{campaign.name}}&utm_content={{ad.name}}&utm_term={{adset.name}}
```

**DIY static** (replace ADSET_TOKEN with the entire six-token ad-set name)

```text
?utm_source=meta&utm_medium=paid_social&utm_campaign=[CLIENT]_[REGION]_[OBJECTIVE]_[AUDIENCE]_[YYYYMM]&utm_content=[CONCEPT]_[HOOK-ID]_[FORMAT]_[RATIO]_[LENGTH]_[ITERATION]&utm_term=[ADSET_TOKEN]
```

**Google website** (final URL suffix, no leading question mark)

```text
utm_source=google&utm_medium=cpc&utm_campaign={campaignid}&utm_content={creative}&utm_term={adgroupid}
```

Join Google IDs to the approved names in the ownership ledger. Retain auto-tagging. Merge with existing query parameters before fragments, encode values once and reject duplicate or empty keys. Test all five resolved values on mobile after redirects. For native chat/Maps surfaces that cannot carry URL parameters, keep the five-field mapping, native IDs and reason in staging. Mark URL attribution unavailable there.

## Ten-point pre-launch QA

For each numbered item log founder, result, evidence and verified time against one launch_version. Explain any inapplicable subcheck and document the destination-specific substitute.

| # | Check | Pass evidence |
|---|---|---|
| 1 | Client account and authority | Correct owner, account, written scope and spend authority. |
| 2 | Funding and budget | Client confirms funding, cap, currency and daily/lifetime interpretation. |
| 3 | Conversion destination | Test inbox reply, Maps location/action or verified website event in the correct asset. |
| 4 | Signal integrity and consent | Web duplicate/reload and denied-consent cases, or native action and attribution limits documented. |
| 5 | Naming and ownership | Versioned dictionary pass, correct hierarchy, native IDs in ledger. |
| 6 | Links | Five intended UTMs, resolved redirect/mobile destination or documented native limitation. |
| 7 | Targeting and schedule | Geo/radius, exclusions, placements, timezone, start and end align with authorization. |
| 8 | Creative and policy | Export versions, ratios, safe zones, audio rights, captions, claim evidence and preview. |
| 9 | Offer and response path | Mobile offer, CTA, stock/hours and staff response owner verified. |
| 10 | Release and recovery | Imported campaign and ad sets PAUSED, incident contact, monitoring owner and pause instructions present. |

Founder 1 reviews settings/measurement. Founder 2 reviews assets, offer and actual platform preview. Both sign the same fixed manifest. Re-read it before activation. A change to budget, targeting, schedule, destination, tracking or creative opens a new version for both signatures. Log requested activation, observed status and first delivery separately. Creative auto-approval never authorizes spend.

## Three-layer weekly diagnostic scorecard

Before prescribing changes, record the numerator, denominator, prior comparable period, sample sufficiency, placement mix, attribution window, expected conversion lag and recent checkout/site/offer changes. Set a minimum evidence threshold per client and metric from the baseline. Mark inadequate or immature samples as insufficient and schedule another read.

| Layer | Review | Intervention when evidence supports it |
|---|---|---|
| Delivery | Authorized vs actual spend, delivery status, funding, frequency and account timezone | Diagnose constraints or escalate payment/restriction issues. Budget changes require recorded authority and a new version. |
| Creative | Three-second video plays / impressions and outbound link clicks / impressions on supported placements | Thumbstop below 25% prompts a hook review. Healthy thumbstop plus outbound CTR below 1% prompts offer/CTA review. Test one change against the same audience and body. For native chat use conversation metrics. |
| Business | Confirmed orders or qualified leads, conversion lag, cost per result, net revenue and refunds | Check tracking, site releases and checkout first. Compare platform ROAS separately from store/CRM records. MER = agreed total store revenue / total paid media spend across the same window. Route supported LP hypotheses to SEO. |

## Mid-flight incident and offboarding

- **Client ad card or GCash depleted:** log last delivery and affected IDs, contact the authorized payer, and track the interruption. Client replenishes their funding. Founder confirms recovery and any required reapproval.
- **Suspected false-positive restriction:** preserve the notice, time, affected asset and policy reference. Review claims and permissions, use the platform's official review/appeal channel and update the client. Keep disputed assets paused pending resolution.
- **Tracking loss, unexpected spend or wrong destination:** compare live settings with signed version, invoke the agreed containment authority, log impact, fix and re-test. Require fresh signatures for material changes.
- **Close:** confirm effective date, live-campaign disposition and who monitors spend. Deliver final MP4s, copy, links, baseline comparison and ownership inventory. Obtain receipt.
- Remove founder/agency Partner or MCC access and assigned contractor workspace access after handover. Review inherited grants, dashboards and active tokens. Apply agreed retention and confirm deletion of local copies. Request feedback and an optional referral after acknowledgment.
