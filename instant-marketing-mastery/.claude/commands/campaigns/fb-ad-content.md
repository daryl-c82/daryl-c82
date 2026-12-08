---
description: Build Meta (Facebook/Instagram) ad sets — copy, targeting, creative direction and test plan
argument-hint: <client-slug> [offer or campaign]
---

Client and brief: $ARGUMENTS

Follow the protocol in CLAUDE.md.

## Required inputs
1. Offer or product being promoted
2. Campaign objective: awareness, traffic, engagement, leads, sales
3. Target segment(s) and markets / languages
4. Funnel stage: cold, warm (engaged / visitors), hot (cart / form abandoners)
5. Destination: landing page URL, lead form, WhatsApp, Messenger
6. Budget band and flight dates (if known)
7. Available creative: photos, video, UGC, none

## Output
1. **Campaign architecture** — campaign → ad sets → ads, with objective and optimisation event
2. **Audience recommendations** per ad set (interests, lookalikes, retargeting windows,
   exclusions). Note any restricted-category or sensitive-targeting limits that apply.
3. **Ad copy — 5 variants per ad set**, each with:
   - Primary text (hook in first 125 chars; full version ≤ 3 short paragraphs)
   - Headline (≤ 40 chars)
   - Description (≤ 30 chars)
   - CTA button
   - Angle label (pain, aspiration, social proof, objection-handling, offer)
4. **Creative direction** per variant: format (single image, carousel, Reel), visual
   concept, on-image text (≤ 20% of frame), first-3-seconds plan for video
5. **A/B test plan** — one variable at a time, hypothesis, success metric, minimum spend
   or time before reading results
6. **Tracking checklist** — pixel/Conversions API events, UTM convention, lead-form consent wording
7. **Optimisation rules** — when to pause, scale or refresh (frequency, CPA, CTR thresholds)
8. **Compliance & claims check** — include platform policy (health, personal attributes,
   before/after) and local advertising rules
