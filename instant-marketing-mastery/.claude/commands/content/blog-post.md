---
description: Write an SEO/AEO-optimised blog post for a client
argument-hint: <client-slug> [topic]
---

Client and brief: $ARGUMENTS

Follow the protocol in CLAUDE.md (resolve client → load `.claude/copywriting-rules.md` →
check context → ask for missing inputs → write → compliance check → save).

## Required inputs (ask for any not given, in one grouped question)
1. Topic or angle
2. Target audience segment (from the client context)
3. Content type: how-to, thought leadership, listicle, comparison, destination/guide, case study
4. Primary keyword and 2–4 secondary keywords (offer suggestions if the user has none)
5. Search intent: informational / commercial / transactional
6. Target length (default 1,200–1,800 words)
7. Supporting material: sources, data, quotes, product pages to link

## Output
1. **Header** (client, deliverable, date)
2. **Strategy note** (3–5 lines): segment, intent, angle, why this will rank or be cited
3. **Three headline options**, then the chosen H1
4. **Title tag** (≤ 60 chars) and **meta description** (≤ 155 chars)
5. **URL slug**
6. **Article**: direct-answer opening (≤ 100 words), H2/H3 structure, short paragraphs,
   `[STAT NEEDED]` wherever evidence is missing
7. **FAQ block** (3–5 Q&As written as direct answers)
8. **Internal-link suggestions** (anchor text → target page) and 2–3 external authoritative sources
9. **Schema suggestion** (Article / FAQPage, with fields to populate)
10. **Repurposing hooks**: 3 social posts and 1 Shorts idea derived from the article
11. **Compliance & claims check**
12. **Open questions for the client**
