# Instant Marketing Mastery

A Claude Code workspace for producing on-brand, compliance-checked marketing deliverables
for any client, across every major channel — from one shared set of commands.

## How it works

Every command combines three layers:

| Layer | File | Changes |
|---|---|---|
| Agency standards | `.claude/copywriting-rules.md` | Rarely — house style, channel limits, compliance checklist |
| Client context | `clients/<slug>/client-context.md` | Per client — offer, audience, voice, proof, constraints |
| Deliverable template | `.claude/commands/**/<command>.md` | Per format — inputs, structure, output |

`CLAUDE.md` defines the protocol every command follows: resolve client → load rules →
check context gaps → ask for the brief → produce → compliance check → save to `outputs/`.

**Why commands are shared, not copied per client:** copying the full template set into
every client folder means ten files to maintain per client, and an improvement to one
template has to be repeated by hand for each client. Keeping one shared set and passing the
client slug as the first argument means a template fix reaches every client at once, and
adding a client is one context file. Subfolders become a namespace prefix, so the commands
register as `/content:blog-post`, `/campaigns:fb-ad-content`, `/setup:weekly-reporting` and
so on (verified on Claude Code 2.1.x). The older `/project:...` prefix is no longer used.

## Structure

```
instant-marketing-mastery/
├── CLAUDE.md                       # Protocol every command follows
├── .claude/
│   ├── copywriting-rules.md        # Global agency standards + compliance checklist
│   └── commands/
│       ├── new-client.md           # /new-client
│       ├── content/
│       │   ├── blog-post.md        # /content:blog-post
│       │   ├── client-interview.md # /content:client-interview
│       │   └── yt-shorts-script.md # /content:yt-shorts-script
│       ├── campaigns/
│       │   ├── fb-ad-content.md    # /campaigns:fb-ad-content
│       │   ├── google-ad-content.md# /campaigns:google-ad-content
│       │   └── landing-page.md     # /campaigns:landing-page
│       └── setup/
│           ├── competitor-analysis.md  # /setup:competitor-analysis
│           ├── onboarding-call.md      # /setup:onboarding-call
│           ├── onboarding-checklist.md # /setup:onboarding-checklist
│           └── weekly-reporting.md     # /setup:weekly-reporting
├── clients/
│   ├── _template/client-context.md # Copy source for new clients
│   ├── jinspired/                  # Health & wellness tourism (B2B2C) — public-safe context
│   └── example-b2b-saas/           # Fictional B2B SaaS example
└── outputs/                        # Generated deliverables (gitignored)
```

## Quick start

```bash
cd instant-marketing-mastery
claude
```

Then:

```
/new-client acme https://acme.example      # scaffold + pre-fill from website
/setup:onboarding-call acme                      # discovery agenda
/setup:competitor-analysis acme
/content:blog-post acme "how to choose a wellness retreat in Malaysia"
/campaigns:fb-ad-content acme
/setup:weekly-reporting acme ./data/week-49.csv
```

The first argument is always the client slug. Anything after it is the brief; the command
asks for whatever is missing.

## Commands

| Command | Produces |
|---|---|
| `/new-client` | Client folder scaffolded from the template, pre-filled from sources |
| `/setup:onboarding-call` | Discovery agenda and question bank; or context updates from call notes |
| `/setup:onboarding-checklist` | Phased, owner-assigned onboarding checklist with critical path |
| `/setup:competitor-analysis` | Sourced competitor profiles, positioning matrix, gaps, recommendations |
| `/content:blog-post` | SEO/AEO article with meta, FAQ, schema, internal links, repurposing hooks |
| `/content:yt-shorts-script` | Shot-by-shot short-form video scripts with hooks and test plan |
| `/content:client-interview` | Interview guide; or transcript → article, LinkedIn posts, clips |
| `/campaigns:fb-ad-content` | Meta campaign structure, audiences, 5 copy variants per ad set, tests |
| `/campaigns:google-ad-content` | Search structure, keywords, RSAs with character counts, assets |
| `/campaigns:landing-page` | Single-goal page copy, form design, message-match variants, CRO backlog |
| `/setup:weekly-reporting` | KPI scorecard, insights, actions and client summary from raw data |

## Data safety — read this

This folder lives in a **public** repository.

- `outputs/` and `clients/*/private/` are gitignored. Put pricing, contracts, partner
  terms and performance data in `clients/<slug>/private/notes.md`.
- Only keep public-safe positioning in `client-context.md`.
- For real client work, move this folder into a **private** repository.

## Compliance

`.claude/copywriting-rules.md` §7 is appended as a check to every deliverable. It covers
claim substantiation, health and wellness claims, tourism licensing, consumer protection,
personal data and ad-platform policy, with Malaysian references as the default. It is a
drafting aid, not legal advice — flagged items go to the client's legal reviewer.

## Extending

- **New deliverable:** add a `.md` file under `.claude/commands/<group>/` with
  `description` and `argument-hint` front matter, a "Required inputs" list and an "Output"
  section. Start the body with `Client and brief: $ARGUMENTS` and
  `Follow the protocol in CLAUDE.md.`
- **New industry pattern:** add an `example-<industry>` client to show how context changes output.
- **Roadmap ideas:** email sequences, LinkedIn ads, TikTok ads, webinar promotion,
  monthly reporting, content calendar.
