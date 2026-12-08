---
description: Competitive intelligence — positioning, messaging, channels, gaps and opportunities
argument-hint: <client-slug> [competitor names or URLs]
---

Client and brief: $ARGUMENTS

Follow the protocol in CLAUDE.md.

## Required inputs
1. 3–5 competitors (names and URLs). If none given, propose candidates from the client
   context and ask the user to confirm before researching.
2. Scope: direct competitors, substitutes, or both
3. Markets / languages to assess
4. Specific questions (pricing, channels, content, ads, reviews)

## Method
- If web access is available, research each competitor's website, public ad libraries
  (Meta Ad Library, Google Ads Transparency Center), social profiles and public reviews.
  Record the URL and access date for every finding.
- If web access is not available, say so and build the framework for the user to fill in;
  do not present recalled information as current fact.
- Label every finding **Fact** (sourced), **Assumption**, **Estimate** or **Opinion**.

## Output
1. **Executive summary** — 5 bullets: where the client can win, where it is exposed
2. **Competitor profiles** (one table per competitor): positioning, target segment, offer and
   price signals, key messages, proof used, channels, content cadence, ad activity, review themes
3. **Messaging map** — each competitor's core claim plotted against the client's
4. **Positioning matrix** — two axes chosen for strategic relevance, with justification
5. **Gap analysis** — unclaimed positions, underserved segments, content and keyword gaps
6. **Threats** — where a competitor is stronger and how quickly that could hurt the client
7. **Recommendations** — 3–5 moves, each with rationale, effort (S/M/L), expected impact,
   and the first action to take
8. **Sources** — list with URLs and access dates
9. **Update suggestions for `client-context.md`** (competitors and differentiators sections)
