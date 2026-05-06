# Goldman Sachs — Sourced Facts

All figures in this file are pulled from public sources. Each claim cites its source. Anything not cited is excluded from the deck.

## Firm scale

- **~46,000 employees** firmwide as of 2025 ([Fortune, Mar 2025](https://fortune.com/2025/03/19/goldman-sachs-cio-ai/))
- Engineering is "a quarter to a third" of the firm depending on source. Public figures range from ~3,100 to ~10,000 engineers; the deck will use the conservative phrasing **"engineering as roughly a quarter of the workforce"** ([CNBC 2018](https://www.cnbc.com/2018/04/30/computer-engineers-now-make-up-a-quarter-of-goldman-sachs-workforce.html); [BrainStation](https://brainstation.io/magazine/goldman-sachs-digital-team-grows-to-10000-developers-25-of-workforce))
- Major engineering hubs: New York, London, Bengaluru, Hyderabad ([Goldman Sachs Engineering](https://www.goldmansachs.com/careers/our-firm/engineering))

## Current AI deployment — GS AI Assistant

- Rolled out firmwide starting **January 2025**, initially to ~10,000 employees, then expanded across the firm through 2025 ([CNBC, Jan 21 2025](https://www.cnbc.com/2025/01/21/goldman-sachs-launches-ai-assistant.html); [Fortune, Jun 24 2025](https://fortune.com/2025/06/24/goldman-sachs-internal-ai-assistant/))
- **Multi-model architecture**: routes between OpenAI GPT-4o, Google Gemini 2.0 Flash, **Claude 3.7 Sonnet**, plus open source — users can pick the model that fits the task ([CNBC, Jan 2025](https://www.cnbc.com/2025/01/21/goldman-sachs-launches-ai-assistant.html))
- Function-specific versions: investment bankers, research analysts, developers, asset & wealth management each have tailored interfaces ([CNBC, Jan 2025](https://www.cnbc.com/2025/01/21/goldman-sachs-launches-ai-assistant.html))
- Reported productivity gains: ~25-35% reduction in email handling time, ~40% acceleration on code generation for quants and devs, document analysis distilling 100+ page reports into "actionable insights in minutes" ([reruption.com industry case writeup](https://reruption.com/en/knowledge/industry-cases/goldman-sachs-genai-turbocharging-banker-efficiency))

**Strategic implication for this deck:** Goldman is **already an Anthropic customer at the API layer.** The pitch is expansion, not acquisition.

## Marco Argenti — CIO public commentary

- Title: Chief Information Officer, Goldman Sachs ([Goldman Sachs Insights](https://www.goldmansachs.com/insights/goldman-sachs-exchanges/ai-exchanges-cio-marco-argenti-on-the-future-of-ai-in-the-workplace))
- Public framing on the engineer's evolving role: engineers are "no longer primarily in the business of writing code but are increasingly in the business of supervising the machines that write it for them" ([Prism News](https://www.prismnews.com/workplace/goldman-sachs/goldman-sachs-cio-details-how-ai-is-reshaping-developer))
- 2026 predictions: AI models will handle **far more context** and will **function like an operating system** — browsing, accessing files, executing multistep tasks ([Fox Business, 2026](https://www.foxbusiness.com/fox-news-tech/intensifying-global-competition-personal-agents-what-expect-from-artificial-intelligence-2026))
- Measured rollout philosophy — Goldman is "very, very, very intentional with regards to driving people change management" ([Fortune, Mar 2025](https://fortune.com/2025/03/19/goldman-sachs-cio-ai/))

**Strategic implication for this deck:** Argenti's own 2026 thesis (more context + agentic, multi-step task execution) maps onto Claude Sonnet 4.6 / Opus 4.7 + Claude Code more cleanly than onto any single competing platform. The pitch can quote him back.

## Other named contacts

- **George Lee** — Co-Head, Goldman Sachs Office of Applied Innovation
- **Jeff Wecker** — Co-Head, Goldman Sachs Office of Applied Innovation
- **David Solomon** — CEO; has spoken publicly about AI as productivity multiplier

## Modernization signals

- Java + Spring + Hibernate + SQL + UNIX listed as core stack in current Goldman engineering job postings ([Goldman careers](https://higher.gs.com/roles/119977))
- Public statements describe ongoing "constant, gradual modernization" — technical-debt reduction, database upgrades, retirement of unsupported libraries ([Goldman Sachs Engineering Blog](https://www.goldmansachs.com/careers/blog/engineering-at-gs-product-data-engineering))
- Note: Goldman's proprietary Slang language modernization is widely discussed in industry circles but I could not find a primary-source GS statement to cite. Excluded from the deck unless we add a credible citation.

## What we are NOT claiming

- No specific dollar figure for Goldman tech spend (not surfaced in this research pass).
- No claim about Slang language modernization without a primary citation.
- No specific revenue forecast or ROI projection for an Anthropic deployment — only directional ROI math anchored to publicly reported productivity gains.
