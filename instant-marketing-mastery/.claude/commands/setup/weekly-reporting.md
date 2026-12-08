---
description: Turn raw channel data into a client-ready weekly performance report with insights and actions
argument-hint: <client-slug> [data file paths or pasted data]
---

Client and brief: $ARGUMENTS

Follow the protocol in CLAUDE.md.

## Required inputs
1. Reporting period and comparison period (previous week; same week last year if available)
2. Data: CSV/XLSX exports or pasted figures from analytics, ad platforms, CRM
3. KPIs and targets (from client context if present)
4. Notable events in the period (launches, outages, promotions, holidays)

## Rules
- Use only the data supplied. Never estimate a missing metric; mark it `n/a` and list it
  under data gaps.
- Calculate changes explicitly and show the formula basis (e.g. CPA = spend ÷ conversions).
- Treat small samples carefully — flag when a change is within normal week-to-week noise.
- Separate **what happened** (data) from **why** (hypothesis) from **what next** (action).

## Output
1. **Headline** — one sentence on the week
2. **KPI scorecard**

| KPI | This week | Last week | Δ % | Target | Status |
|---|---|---|---|---|---|

3. **Channel breakdown** — paid search, paid social, organic, email, referral (as applicable)
4. **What worked / what didn't** — top and bottom performers (ads, keywords, pages, posts)
5. **Insights** — 3 max, each with evidence and confidence (high/medium/low)
6. **Actions for next week** — owner, expected impact, how we will measure it
7. **Budget pacing** — spend to date vs plan
8. **Data gaps and tracking issues**
9. **Client-facing summary email** (≤ 150 words, plain English)
