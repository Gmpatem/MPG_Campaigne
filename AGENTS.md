# MPG_Campaigne workspace rules

## Scope and audience

The coding pause is active. Edit Markdown only during pre-code validation. Application scaffolding, package manifests, environment files, database creation and migrations are deferred until the founders release Gate 5 in [the roadmap](docs/08-ROADMAP-AND-RELEASE-GATES.md).

README, this file and docs/01–04 and 06–09 are internal operating material. Use only [the onboarding templates](docs/05-CLIENT-ONBOARDING-TEMPLATES.md) and reviewed client-specific exports in client folders, portals and PDFs. Give the contractor an assigned execution brief and their own agreement. Exclude margin models, other clients, founder tooling, payout tables and internal links from customer handoffs. The repository is public at this revision: a founder-only label defines intended use but provides no confidentiality. Keep actual financial records, signed agreements, client data, credentials and access evidence in restricted systems.

## Campaign governance

Dictionary version **MPG-NAMES-1** lives in [docs/03](docs/03-SOP-AD-OPS-AND-QA.md). Campaign = `[CLIENT]_[REGION]_[OBJECTIVE]_[AUDIENCE]_[YYYYMM]`. Ad set = `[PLATFORM]_[FUNNEL]_[TARGETING]_[PLACEMENT]_[OPTIMIZATION]_[YYYYMM]`. Ad = `[CONCEPT]_[HOOK-ID]_[FORMAT]_[RATIO]_[LENGTH]_[ITERATION]`. Every emitted token uses uppercase ASCII letters and digits separated from adjacent tokens by one underscore. Brackets and the hyphen in the field label HOOK-ID are notation. Validate real months. Version future changes, retain historical names and join on native IDs.

All URL-capable templates require utm_source, utm_medium, utm_campaign, utm_content and utm_term. Use the canonical Meta dynamic, DIY static and Google templates in docs/03. For native destinations with no editable URL, retain the full intended attribution mapping and record the limitation.

## Authority and change control

- The Digital Marketing Lead prepares staging sheets and import bundles only. Founders perform production imports. Both founders must sign the same launch version against all ten checks. New campaigns and ad sets default to `PAUSED`, including future Meta and Google automation.
- Preserve all six stage identifiers from [docs/01](docs/01-ARCHITECTURE-AND-DATA-FLOW.md). First purchase provisions once. Renewal releases a new period on the existing engagement. Billing alone never activates or changes platform spend.
- Never change database migrations or force-push without explicit user confirmation. Push only requested commits. Keep secrets, environment files, access tokens and client PII out of Git.
- Synchronize the README index on document additions, moves or removals. Use concrete examples, owners, exit evidence and scope limits. Keep the price book, dictionary and release criteria in their respective canonical documents.
