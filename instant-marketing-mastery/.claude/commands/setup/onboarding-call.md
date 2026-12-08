---
description: Prepare a client discovery/onboarding call agenda, or turn call notes into a completed client context
argument-hint: <client-slug> [call notes path]
---

Client and brief: $ARGUMENTS

Follow the protocol in CLAUDE.md. If `clients/<slug>/` does not exist yet, suggest running
`/new-client <slug>` first.

## Mode A — Before the call
Produce:
1. **Call objectives** (what we must leave the call knowing)
2. **60-minute agenda** with timings:
   - Introductions and goals for the engagement (5 min)
   - Business and offer (10 min)
   - Audience and customer journey (10 min)
   - Brand, voice and proof (10 min)
   - Competition and market (5 min)
   - Current marketing, data and tools (10 min)
   - Success metrics, approvals, next steps (10 min)
3. **Question bank** mapped to each section of `client-context.md`, prioritising fields
   currently marked `TODO`
4. **Access request list**: analytics, ad accounts, CMS, brand assets, CRM — request
   least-privilege access only
5. **Pre-read** to send the client 48 hours before the call

## Mode B — After the call (notes or transcript supplied)
1. Draft updates to every section of `clients/<slug>/client-context.md`. Show the diff
   and ask before writing. Anything confidential goes to `clients/<slug>/private/notes.md`.
2. List open questions and owners
3. Draft a follow-up email: summary, agreed next steps, dates, outstanding access requests
