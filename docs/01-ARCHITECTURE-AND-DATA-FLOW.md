# 01 · Architecture and data flow

**Audience:** founders. Run the first engagements using one verified PHP collection route and manual registers. Each adapter below names a responsibility that a founder performs today and a worker can assume later.

## Lifecycle and exit evidence

| Stage | Owner and work | Evidence to leave |
|---|---|---|
| `0_ACQUISITION_AND_AUDIT` | Founder 1 records the landing-page or chat lead, qualifying answers, audit offer and accepted quote. | A diagnostic can close with the delivered action plan. For a sale, record the scope, destination, agreed currency, credit and unique order reference before checkout. |
| `1_ONBOARDING` | Founder 1 reconciles first payment and verifies the named contact. Create or reuse the client's restricted delivery root, then provision the engagement once. | Receipt reconciled, access granted for purchased channels, usable originals received and baseline captured or missing coverage explicitly recorded. |
| `2_INFRA_AND_AUDIT` | Founder 1 checks the destination using the matrix below. Founder 2 prepares the creative brief. | Dated test evidence for each contracted destination. DIY needs a usable destination and link sheet. Website implementation and SEO run only where purchased. |
| `3_PRODUCTION` | Lead stages scripts, copy, targeting and import rows. Founder 2 edits each purchased variant and logs revisions. | Approved/versioned creative, complete export manifest, resolved landing links where supported and staged build for managed work. |
| `4_QA_AND_HANDOFF` | Founder 2 delivers DIY files. For managed work a founder imports in PAUSED and both sign the same launch version. | DIY closes on delivery acceptance. Managed work records client budget authority, ten check results, both distinct approvals and observed activation. |
| `5_LIVE_AND_OPTIMIZE` | Founder 1 checks pacing and Lead prepares assigned reports. | Pack 2 closes after day-7 pacing and handoff. Tier 2 closes at day 14 after the 72-hour check. Monthly work repeats by paid period. Apply the offboarding checklist on closure. |

Record blockage, reason, owner, next review and time separately from stage. Track consent, payment status, entitlement and observed platform status independently.

| destination_type | Access and baseline | Test and result |
|---|---|---|
| CLICK_TO_MESSENGER | Assigned Page, correct inbox, response owner and dated conversation count | Preview opens correct chat, staff can reply, test conversation excluded from results. Compare platform starts, qualified inquiries and client-confirmed outcomes separately. |
| GOOGLE_MAPS_LOCAL | Authorized Business Profile, location, hours and prior profile performance | Open directions/call/menu on mobile. Store profile-level actions separately from paid campaign results and client-reported walk-ins. |
| WEBSITE_PIXEL_CAPI | Client domain, authorized store/CRM and purchased measurement destinations | Confirm action from backend. For Meta, same dataset, event name and ID in browser and server, one server sender. GA4 web purchase uses transaction_id. Google Ads uses the selected conversion action and order identity. Test retries, blocked browser and consent decisions. |

## Record dictionary for Sheets and future Postgres

Each register has a permanent primary ID. Store native identifiers as text. Validate tenant-parent relationships on every join and write. Restricted registers have separate sharing boundaries.

| Registers | Row grain and required relationships |
|---|---|
| clients, contacts, client_memberships | One business, one person, one authorized person–business role. An email may represent multiple businesses. Access revocation has a date. |
| engagements, engagement_channels | One agreed scope/version for one client, one included channel and destination assignment per row. Retain effective dates for scope changes. |
| orders, service_periods, invoices | One priced purchase instruction, one dated entitlement under an engagement, one amount due. Invoice links to its order or renewal period. Persist credits, price version, collection mode and currency. |
| payment_attempts, payment_adjustments, settlements | One provider attempt, one refund/dispute/credit adjustment, one payout batch. Allocate transactions to payouts and retain gross, fees, net, currency and bank date. |
| webhook_inbox | One receipt keyed by provider, merchant, environment and stable event ID or documented equivalent. Record received_at, attempted_at, completed_at, result and redacted error. Completion starts empty. |
| workspace_items, provisioning_jobs | One Drive object or one idempotent side effect keyed by client, engagement where applicable, and purpose. Persist native ID, parent, permissions, template version and retry status. |
| platform_assets, access_grants | One account/dataset/property/domain and one actor-to-asset permission with owner, scope, verification and revocation dates. |
| baseline_snapshots, metric_snapshots | One source/metric/entity/window and capture time. Record denominator, timezone, currency, attribution window, freshness and missing-data reason. |
| campaign_ownership_ledger | One MPG-managed native campaign per platform/account and effective ownership interval. Attach engagement, launch version, approved UTM mapping and attribution limits. Client retains legal ownership. |
| launch_versions, qa_checks, qa_approvals | One fixed manifest, ten evidence rows, one decision per distinct founder/version. Preserve signer, role and timestamp. Material change opens another version. |
| deliverables, revision_rounds | One scoped asset or export with file/version and acceptance, one consolidated feedback round per purchased pack or monthly batch. |
| seo_tasks, seo_observations, stage_history | One action, one dated measurement or one stage transition. Link evidence to the task, URL, deployment or engagement it describes. |

### First purchase, renewal and graduation

1. Save an order before issuing its hosted link. Validate actual merchant, reference, amount, currency and successful payment against the accepted quote. Resolve mismatches manually before fulfillment.
2. For `first_purchase`, release the order once, start the new engagement in `1_ONBOARDING`, and verify the workspace and recipient before inviting anyone. Create any missing engagement subfolder under the same client root.
3. For `subscription_renewal`, issue one invoice for one new service period against the existing engagement. A verified payment releases that period once. Preserve workspace IDs, access, stage, approvals and platform spend. A declined attempt stays on the same invoice. Maintain a daily outstanding-invoice reconciliation during manual operation.
4. When a Track A client buys the ordering-page bridge or a Track B package, reuse client_id and existing contacts. Create a scoped add-on order or a new engagement as sold, attach WEBSITE_PIXEL_CAPI and its access grants, capture a fresh web baseline and collect fresh launch approvals. Keep local campaign history and reporting windows intact.

## Adapter contracts (illustrative JSON, version 1)

**PaymentRailAdapter.** Operator or adapter translates native checkout evidence into a financial event. These examples are internal records and use fictional IDs.

```json
{"v":1,"provider":"PAYMONGO","merchant":"DEMO","environment":"test","provider_event_id":"EVT2","provider_payment_id":"PAY2","kind":"subscription_renewal","order_id":"O2","invoice_id":"I2","client_id":"C1","engagement_id":"E1","period_id":"P2","amount_minor":5500000,"currency":"PHP","result":"paid"}
```

Derive kind and client from the locally matched order. On future webhook receipt verify the provider signature before acknowledgment, durably store the receipt, then apply the payment and enqueue work atomically. Deduplicate the payment independently of its event IDs and the entitlement independently of its receipts. A second successful charge on one invoice enters finance review. Never let a late failure reverse a later confirmed payment. Reconcile against the provider if events conflict.

**TrackingDestination.** One verified business event can deliver once per authorized destination. Match consent and dataset to the installation. Keep source order IDs and proposed spend out of browser control.

```json
{"v":1,"client_id":"C1","engagement_id":"E1","destination_type":"WEBSITE_PIXEL_CAPI","platform":"META","asset_ref":"PIXEL1","event_name":"Purchase","event_id":"PURCHASE77","source_ref":"ORDER77","observed_at":"2026-12-03T03:00:00Z","consent":"granted","environment":"test"}
```

For click-to-chat and Maps, adapt verified native interactions and aggregate observations at their supported grain. Gate server and browser dispatch on the applicable permissions. Normalize and hash eligible contact fields per platform. Keep identifiers, hashes and unredacted customer data out of Sheets and logs. Agency checkout and client-store conversions have separate destinations.

**WorkspaceProvisioner.** One effect per operation key. On timeout, look up the durable marker and inspect the parent and access list before attempting another creation or invite.

```json
{"v":1,"operation":"ensure_engagement_folder","key":"C1:E1:DELIVERY","client_id":"C1","engagement_id":"E1","parent_ref":"CLIENTROOT1","template_version":1,"recipient_ref":"MEMBER1","result":{"status":"ready","native_folder_id":"FOLDER1"}}
```

**ChannelAdapter.** Accept a founder-approved account mapping and versioned manifest. Return native IDs, desired and observed status, timestamp and provider errors. Creation defaults to PAUSED at campaign and ad-set level. Activation is a separate founder-authorized command. Re-read the effective settings immediately before activation. A contractor can supply only the staging inputs.

Future portal controls include tenant membership/assignment checks for reads and writes, tenant-consistent foreign keys and founder-only finance grants. Protect workers with scoped credentials, keep service secrets server-side, and verify reports, files, views and exports using two tenants and a revoked user.
