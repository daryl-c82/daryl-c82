---
description: Generate a tailored, trackable client onboarding checklist
argument-hint: <client-slug> [services in scope]
---

Client and brief: $ARGUMENTS

Follow the protocol in CLAUDE.md.

## Required inputs
1. Services in scope (e.g. SEO content, paid social, Google Ads, landing pages, reporting)
2. Contract start date and first deliverable date
3. Agency owner(s) and client contact(s)

## Output
A checklist grouped by phase. For each item give owner (agency/client), due date relative
to start (e.g. D+3), and dependency.

1. **Commercial & legal** — signed agreement, scope, approval workflow, data processing
   terms (PDPA/GDPR), invoicing details
2. **Access & tools** — analytics, tag manager, ad accounts (agency added as partner, not
   given personal logins), CMS, CRM, brand asset library, shared drive
3. **Discovery** — onboarding call (`/setup:onboarding-call`), `client-context.md` completed and
   signed off by the client, competitor analysis (`/setup:competitor-analysis`)
4. **Measurement baseline** — conversion tracking audit, KPI definitions, baseline numbers
   recorded, reporting cadence agreed
5. **Compliance** — licences and regulatory constraints captured, legal reviewer named,
   claims list approved
6. **Plan** — 90-day roadmap, first campaign brief, content calendar
7. **Launch** — first deliverables approved and live, tracking verified
8. **First review** — D+30 review booked

Finish with:
- **Critical path** — the 5 items that, if late, delay everything else
- **Risks** and mitigation
- Offer to export as CSV for a project tool (Notion, Airtable, Asana, ClickUp)
