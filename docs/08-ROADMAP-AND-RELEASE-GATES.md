# 08 · Roadmap and release gates

**Current decision: coding paused.** All gates are pending observed evidence. The founders record owner, run date, evidence reference, exceptions and decision. An example or a checklist in Git is not a completed rehearsal.

| Gate | Owners and activity | Exit evidence |
|---|---|---|
| 1 · Validate Local PHP Collection & Bank Settlement | Founder 1 obtains merchant approval, verifies a hosted link and matches the order, fee, payout batch and bank credit. | One verified PHP route. Record currency, gross, fees, net, settlement date and refund behavior privately. |
| 2 · Lock Contradiction-Free Specs | Both founders approve scope, cash costs, contractor payments, dictionary, privacy boundaries, destination tests and past-due terms. | Versioned price book, stage/adapter dictionary and valid/invalid fixtures. All public client exports reviewed for permitted content. |
| 3 · Run Pod Manually Across Both Tracks | Run a Track A chat/Maps pilot and Track B web pilot using Sheets, Drive and staged handoffs. Founders may play the contractor role until onboarding. | Actual deliverable counts, timestamps, dashboard references, client-safe folder tests, both QA decisions and time spent per role. |
| 4 · Rehearse Failure & Recovery Scenarios | Run the renewal rehearsal below and tabletop or simulate failures. Test a client who graduates from Track A to Track B. | Duplicate delivery, missing receipt, wrong amount/tenant, failed renewal, refund, folder timeout, stale approval, revoked access and denied tracking consent each have expected outcome and observed evidence. Same client survives graduation. |
| 5 · Build Lean Core Portal & Ledger | Only after Gates 1–4 pass and founders explicitly release coding. Sequence identity/tenant rules, order and invoice ledger, inbox/jobs, workspace provisioning and approvals. | Repeat import twice, compare counts and balances per currency, validate two-tenant access including downloads, and recover from partial external writes. Freeze the manual snapshot and choose one system of record. |
| 6 · Add Client Dashboard & Modular Plugins | Deliver safe progress, revisions and reporting. Add new rails, channels and background workers independently when capability and cost are verified. | Tenant isolation and offboarding confirmed, reporting ties to native IDs, failures isolated per client, documented restore and rollback. |

## Pre-code acceptance test · The Tier 3 renewal rehearsal

Use fictional tenant C1, engagement E1, a PHP Tier 3 service and a non-spending test build. Clearly label simulated events. Keep real merchant and bank evidence at Gate 1.

| Step | Action | Pass condition |
|---|---|---|
| 1 | Record first order O1, invoice I1 and period P1. Confirm a ₱55,000 test payment. Redeliver the same success. | One paid invoice, one entitlement, one client root and one engagement folder. Save their identifiers. |
| 2 | Lead prepares staged bundle. Founder imports paused objects. Both founders evaluate all ten checks on V1. | Two distinct signers, same version, campaign and ad sets PAUSED, spend zero. No activation in this rehearsal. |
| 3 | Issue O2/I2 for P2 on E1. Record a failed attempt, then a successful ₱55,000 renewal and a duplicate notification. | I2 is paid once. Exactly two paid invoices totaling ₱110,000, two periods, one client and one engagement. No new folder, invite or onboarding transition. |
| 4 | Delay an older failure event, simulate a lost Drive response, and compare platform settings and approvals to step 2. | I2 remains paid. Existing folder marker resolves the operation. Same V1, two signatures, no platform writes from billing and zero spend. |
| 5 | In a separate case, change a budget on a copy of the manifest. Test an unrelated client identity and an offboarded contractor. | V2 requires fresh approvals. Both actors are denied access outside their grants. Attach redacted evidence and record any discrepancy for rerun. |

## Three pilot automations in priority order

| Priority | Inputs → output | Success measure |
|---|---|---|
| 1. Naming, UTM and launch preflight | Staged manifest, dictionary and destination → invalid token/URL report and ten-check evidence pack. | Founder minutes per launch, first-pass acceptance and errors caught before activation. |
| 2. Payment reconciliation and resumable provisioning | Outstanding invoices, verified events, settlements and operation keys → matched payments and a human exception queue. | Unmatched cash, duplicate folders and manual touches per renewal. |
| 3. Read-only tracking and pacing checks | Ownership ledger, expected spend, event freshness and consent-safe totals → client-specific evidence and alert owner. | Detection time, actionable-alert fraction and review minutes per client. |

Measure the manual baseline first. Prioritize improvements by observed time saved and cost of failure. Compare founder review demand with available coverage before increasing managed-client volume.
