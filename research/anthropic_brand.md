# Anthropic Brand & Voice Reference

Source for design and voice: claude.com (customer-facing) and anthropic.com (research/company). Public web only — no internal Anthropic assets used.

## Visual palette (recreated, not copied)

The deck uses a palette evocative of Anthropic's public web presence without using their proprietary brand assets. Specific hex values:

| Role | Hex | Use |
|---|---|---|
| Cream / canvas | `#F5F1E8` | Slide backgrounds |
| Clay / signature accent | `#CC785C` | Headlines, accents, callouts |
| Slate / primary text | `#2C2929` | Body copy, dense text |
| Muted | `#8C8884` | Secondary text, captions |
| Soft accent | `#D4A47A` | Subtle highlights, dividers |
| White | `#FFFFFF` | Cards, contrast surfaces |

## Typography

| Role | Primary | Fallback (open-source, deck-safe) |
|---|---|---|
| Headlines | Tiempos Headline (proprietary) | **Source Serif Pro** |
| Body | Styrene B (proprietary) | **Inter** |
| Mono | — | **Source Code Pro** |

We use the open-source fallbacks in the deck because Tiempos and Styrene are licensed. Reads as Anthropic-adjacent without misappropriation.

## Voice

From [claude.com/pricing/enterprise](https://claude.com/pricing/enterprise) — verbatim:

1. *"Cut project timelines from days to hours, with 25–100% productivity gains that free up employees for more strategic work."*
2. *"Give every department the tools they need to tackle complex challenges beyond their usual expertise."*
3. *"Turn your organization's expertise into something every team can access, so quality stays consistent as you grow."*
4. *"Access your databases, CRM systems, project management tools, and development environments through secure, standardized integrations."*

Voice characteristics:
- Outcome-led ("days to hours," "25-100%")
- Plain English over jargon
- Confidence without hyperbole — "designed for," "trusted," "secure"
- Short clauses, parallel construction
- Mission-adjacent restraint — does not lean on safety-mission language in commercial copy

## Delivery model — Applied AI / Forward Deployed Engineering

Anthropic publicly staffs an **Applied AI** team whose customer-facing role is **Forward Deployed Engineer (FDE)**. Per the active job posting ([Greenhouse](https://job-boards.greenhouse.io/anthropic/jobs/4985877008)):

- *"Embeds directly with our most strategic customers to drive transformational AI adoption"*
- *"Deliver technical artifacts for customers like MCP servers, sub-agents, and agent skills"*
- *"Provide white glove deployment support for Anthropic products in enterprise environments"*
- 25–50% travel to customer sites to build in person

**In-deck usage:** First reference uses the formal "Applied AI / Forward Deployed Engineering" phrasing. Subsequent references use "FDE." BDR-appropriate framing — program-level differentiator, not a specific FDE assignment promise.

## Products in scope for this pitch

- **Claude Enterprise** — secure firmwide Claude.ai with SSO/SCIM, audit logs, no-training enterprise terms, project context that holds "Ten 30-minute sales transcripts, 15 full financial reports, 100K lines of code" ([source](https://claude.com/pricing/enterprise))
- **Claude Code** — terminal-native AI agent that "understands your entire codebase," targeted at engineering orgs ([source](https://claude.com/pricing/enterprise))
- **Claude API** (incl. via AWS Bedrock + Google Cloud Vertex) — already in use at Goldman through GS AI Assistant
- **Connectors** — managed integrations to enterprise systems (Atlassian, Cloudflare, Intercom listed publicly)

## Named enterprise customer wins (to cite as social proof)

| Customer | Result | Source |
|---|---|---|
| Zapier | 89% employee adoption, 800+ AI agents deployed | claude.com/pricing/enterprise |
| Canva | 65% of team uses AI daily/often | claude.com/pricing/enterprise |
| GitLab | 98% satisfaction rate | claude.com/pricing/enterprise |
| Quantium | 90% reduction in business proposal time | claude.com/pricing/enterprise |
| Lyft | 87% reduction in customer support time | claude.com/pricing/enterprise |

No named financial-services case studies are publicly featured on the enterprise page. The deck will not invent one.

## Models referenced (current generation, May 2026)

- **Claude Opus 4.7** — frontier reasoning, code, long context
- **Claude Sonnet 4.6** — balanced workhorse, currently used inside GS AI Assistant (predecessor 3.7 Sonnet)
- **Claude Haiku 4.5** — fast, cost-efficient

Always cite the model family currently deployed at Goldman (Sonnet 3.7 → upgrade path to Sonnet 4.6 / Opus 4.7) when relevant.

## Design rules for slides

- **One idea per slide.** No multi-thesis slides.
- **Headlines are sentences**, not labels. The headline says the takeaway.
- **Minimum 24pt body**, 36pt+ for headlines, 18pt minimum for footnotes.
- **Generous whitespace.** Cream canvas with focused content. Avoid the consulting-deck wall of text.
- **Clay accents sparingly.** One or two per slide max — used to highlight, not decorate.
- **Charts are line/bar only** in clay-on-cream. No 3D, no gradients, no clip art.
- **Citations on slide** in muted footer, full source list in appendix.
