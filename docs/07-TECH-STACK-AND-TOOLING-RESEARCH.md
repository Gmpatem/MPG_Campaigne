# 07 · Tool selection and validation evidence

**Founder reference.** The v1 operating design uses one PHP rail, manual renewal tracking and client-owned ad accounts. Merchant approval and bank settlement are open evidence items until Gate 1 is signed. Tool availability does not establish access for MPG.

| Workflow | V1 operator and tools | Evidence and later adapter |
|---|---|---|
| Prospect research | Lead or founder reviews public Meta Ad Library, Google Ads Transparency Center, Page/Maps listings and the public customer journey. Founder records a short Loom/OBS teardown. | Save dated public examples and one testable hypothesis. Ad visibility alone does not establish a competitor's spend or conversion rate. |
| PHP checkout | Founder 1 chooses either PayMongo or HitPay hosted links/checkout after merchant verification. Issue a unique order reference, check the dashboard, post receipt and reconcile actual bank payout. | PaymentRailAdapter maps native events to the internal contract. Verify product-specific event types and signatures. A PayMongo payment-link success and hosted checkout success use different native event names. [PayMongo events](https://docs.paymongo.com/docs/developer-tools-webhooks-events) |
| PHP recurring service | Founder issues an invoice and hosted link each period, tracks due dates and contacts the payer. | Capture preferred payment methods during the pilot. Future auto-collection needs enabled method, mandate, second cycle, failure, cancellation and refund evidence. [PayMongo subscriptions](https://docs.paymongo.com/docs/payment-acceptance-subscriptions) · [HitPay PH recurring guide](https://hitpayapp.com/blog/recurring-billing-ph) |
| USD extension | Deferred until the contracting entity, fee terms and bank payout are verified. Pilot a business wire or eligible Stripe account. | Same PaymentRailAdapter with billed, collected and settled currencies, FX, bank charges and reconciliation. A USD price does not establish Stripe merchant eligibility. [Stripe country availability](https://stripe.com/global) |
| Creative | Founder 2 uses CapCut, DaVinci Resolve or Premiere templates with safe zones. Review in Frame.io or timestamped Drive feedback. | Track original file, hook, version, rights, ratios, feedback rounds and release copy. |
| Website tracking | Founder 1 selects a client-owned native integration, GTM server-side (Stape/Cloud Run) or a future direct Node.js Meta CAPI sender. Use one server sender per event/destination. | TrackingDestination routes by installation and environment. Test Events, GA4 diagnostics and the client's store/CRM provide independent evidence. Local chat and Maps need native action tests. |
| SEO | GSC for property and query evidence, Screaming Frog for scoped crawl, Lighthouse for lab performance, Ahrefs Webmaster Tools for verified-site research. | Preserve baseline and dated follow-ups. Use the 500-URL free crawl limit in scope estimates. [Crawler limits](https://www.screamingfrog.co.uk/seo-spider/pricing/) |
| Files and reporting | Founder 1 maintains private registers, client-specific Drive folders and approved reporting exports. Looker Studio may read a client-scoped source after an access test. | WorkspaceProvisioner reconciles folder IDs, inherited grants and verified recipients. ChannelAdapter stores native IDs, ownership periods and observed state. |
| Future portal | After Gate 5 approval, standard Next.js App Router, TypeScript, Tailwind and Supabase/Postgres with RLS. Prototype non-commercially on Vercel Hobby; deploy commercial production to Cloudflare Pages/Workers (\$0–\$5/mo flat) or a single revenue-funded Vercel Pro seat. | Start with finance/entitlements and founder evidence. Expose client views after tenant and recovery tests. Defer workers, USD and new channels to their validated gates. |

## Zero-Fixed-Cost Architecture Guardrails (\$0/Month Fixed Stack)

Before writing any application code or provisioning cloud resources at Gate 5, all engineering decisions must enforce these four cost-protection rules:

1. **Zero Video/Media Storage in Supabase or Web Host:** Never upload raw or exported video files to Supabase Storage (1 GB free cap) or serve media through Vercel/Cloudflare bandwidth. Store only **Google Drive folder/file URLs** and lightweight metadata (`workspace_items`, `deliverables`) in Postgres.
2. **Commercial Hosting Portability (Cloudflare Pages / Workers vs. Vercel):** Keep the Next.js App Router codebase 100% standard and vendor-neutral (avoid proprietary platform lock-in). Use Vercel Hobby strictly for non-commercial prototyping, and deploy commercial production to **Cloudflare Pages/Workers** (\$0–\$5/mo flat, unlimited bandwidth, zero per-seat founder fees) or a single Vercel Pro seat only after client revenue covers it.
3. **Zero-Cost Direct Meta CAPI:** Fire server-side Meta Conversions API (`POST` to Graph API with SHA-256 hashed PII + `fbp`/`fbc` + `event_id`) directly from our Next.js API routes (\$0/mo) rather than paying \$20–\$50/mo for third-party GTM server hosting until a Track B client explicitly funds dedicated container hosting in Tier 2 or Tier 3.
4. **Database Keep-Alive & Free Transactional Email:** Include a free GitHub Actions scheduled ping (`/api/health` every 3 days) to prevent Supabase Free 7-day inactivity pauses, and use **Resend Free** (3,000 emails/month) or **Gmail SMTP** for automated payment receipts, intake confirmations, and onboarding alerts.

## Pod coordination

**Notion Founder HQ** holds pricing decisions, finance, credentials references and QA authority in a founder-restricted space. **Client Delivery Pod** contains per-client assigned tasks, sanitized briefs, staged imports, status and due dates. Create separate permission scopes for each assignment and delivery folder. A hidden view is insufficient isolation.

| Slack channel | Members and event | Authoritative record |
|---|---|---|
| #founder-finance | Founders only. Payment discrepancy or renewal due. | Invoice/settlement register. |
| #intake | Founders and assigned operators receive a minimal intake-ready reference. | Scoped intake and baseline record. |
| #production | Assigned pod receives creative-ready or feedback-ready message. | Deliverable version and due date. |
| #launch-qa | Founders review pending release and record decision. | Fixed manifest and both signed decisions. |
| #incidents | Restricted founders/privacy contact. Contractors can report directly to the named contact for relay. | Access-controlled incident record with discovery time and owner. |

Use private membership and client-scoped threads or restricted channels where membership differs. A thread never grants confidentiality from the parent channel. Send references and owners, keep sensitive details in the restricted record and review access at offboarding. The [six release gates](08-ROADMAP-AND-RELEASE-GATES.md) govern when tools enter production.
