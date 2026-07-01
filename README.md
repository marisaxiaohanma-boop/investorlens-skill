# InvestorLens Skill

A Claude Code skill that applies a structured investment framework to any publicly traded company and outputs a polished scrollable HTML report — in seconds, for any ticker.

## What it does

Type `/investorlens PLTR` and Claude will:

1. **Identify the company** and automatically select the right investment framework (AI infrastructure, consumer fintech, edtech, digital health, or cybersecurity)
2. **Research in real time** — SEC EDGAR filings, earnings call transcripts, analyst reports, and news via web search
3. **Score each dimension 1–5** with cited evidence, missing evidence, and institutional-quality analyst questions
4. **Generate a scrollable HTML report** — a self-contained file you can open in any browser, navigate via the sidebar TOC, and export to PDF

## Frameworks included

| Framework | Best for |
|---|---|
| AI Infrastructure & Enterprise Software | Palantir, Snowflake, DataBricks-type companies |
| Consumer Fintech / Neo-Banking | SoFi, Robinhood, Chime-type companies |
| Consumer Subscription & EdTech | Duolingo, Coursera, Notion-type companies |
| Digital Health / Consumer Subscription Health | Hims & Hers, Teladoc, Noom-type companies |
| Cybersecurity & Network Security | Cloudflare, Zscaler, CrowdStrike-type companies |

## Report sections

1. Business Snapshot — what the company does, who pays, vs traditional model
2. Investment Thesis — why interesting, framework match signals
3. Financial Metrics — metric cards + revenue mix donut chart + peer comparison tables
4. Valuation Analysis — P/E primary (if profitable), P/S secondary, commentary
5. Management Assessment — key executives + strengths/risks
6. Framework Overview — hexagonal radar chart + all dimensions at a glance
7. Dimension Details — one section per framework dimension (scored 1–5 with evidence)
8. Open Questions — 4 institutional-quality questions with analyst context
9. Sources — all cited sources with type badges and links
10. Definitions — Large Cap threshold, FY vs TTM, data notes

## Charts

Two charts are always included:
- **Framework Radar** — hexagonal SVG showing dimension scores 1–5, colored dots highlight concerns (amber = 3, red = 1–2)
- **Revenue Mix Donut** — SVG donut showing revenue segment breakdown for the most recent reported period

One chart is conditional (consumer-facing frameworks only):
- **Per-User Metric Trend** — ARPU trend for `consumer_fintech_v1`, subscriber trend for `consumer_subscription_edtech_v1`, subscriber/LTV trend for `digital_health_v1`

## Installation

```bash
# 1. Copy the skill to your Claude skills directory
cp -r /path/to/investorlens-skill ~/.claude/skills/investorlens

# 2. That's it — no dependencies, no API keys, no config
```

> **Requires:** Claude Code with web search access (claude.ai or Claude Code CLI with Firecrawl or built-in web search MCP enabled)

## Usage

```
/investorlens PLTR
/investorlens NVDA
/investorlens SOFI deep-dive
/investorlens CRWD
```

The output is a `.html` file in your current directory. Open it with:

```bash
open PLTR-investorlens-2026-06-30.html
```

Scroll to navigate. Use the left sidebar TOC to jump to any section. Export to PDF with the button in the top-right corner (uses browser print).

## Design system

The report uses the InvestorLens paper-and-ink aesthetic:
- **Paper** `#F0EBDE` — warm cream background
- **Ink** `#1F2BE0` — deep electric blue typography and borders
- **Typography** — Newsreader (serif headings), Hanken Grotesk (body/data), DM Mono (labels/mono)
- **Color signals** — Green `#1a7f4b` / Amber `#b56f0c` / Red `#c03030` for metric card top borders

## Why this exists

Claude has web search and strong analytical reasoning — but free-form prompts produce inconsistent output. This skill enforces:
- A **repeatable, curated framework** matched to company type
- **Consistent document structure** that institutional investors recognize
- **Scored dimensions** that force prioritization over narrative
- **Cited evidence** that separates informed judgment from vibes

The result is closer to what a junior analyst at a growth equity fund would hand you — not a Wikipedia summary.

## Relationship to InvestorLens (web app)

This skill is the Claude-native version of the InvestorLens Next.js web app. The web app has hardcoded seed data for 5 tickers and runs on Vercel Hobby's 30-second Edge Function limit. This skill has no such constraints — it can analyze any ticker, searches in real time, and requires zero infrastructure.

## License

MIT — use freely, modify as needed.
