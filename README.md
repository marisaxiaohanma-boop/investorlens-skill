# InvestorLens Skill

A Claude Code skill that applies a structured investment framework to any publicly traded company and outputs a polished 1920×1080 HTML slide deck — in seconds, for any ticker.

## What it does

Type `/investorlens PLTR` and Claude will:

1. **Identify the company** and automatically select the right investment framework (AI infrastructure, consumer fintech, edtech, digital health, or cybersecurity)
2. **Research in real time** — SEC EDGAR filings, earnings call transcripts, analyst reports, and news via web search
3. **Score each dimension 1–5** with cited evidence, missing evidence, and institutional-quality analyst questions
4. **Generate a slide deck** — a self-contained HTML file you can open in any browser, print to PDF, or share as-is

## Frameworks included

| Framework | Best for |
|---|---|
| AI Infrastructure & Enterprise Software | Palantir, Snowflake, DataBricks-type companies |
| Consumer Fintech / Neo-Banking | SoFi, Robinhood, Chime-type companies |
| Consumer Subscription & EdTech | Duolingo, Coursera, Notion-type companies |
| Digital Health / Consumer Subscription Health | Hims & Hers, Teladoc, Noom-type companies |
| Cybersecurity & Network Security | Cloudflare, Zscaler, CrowdStrike-type companies |

## Slide types

1. Cover — ticker, framework, avg score, key metrics
2. Business Snapshot — what the company does, who pays, vs traditional model
3. Investment Thesis — why interesting, framework match bullets
4. Financial Metrics — full metrics grid + peer comparison table
5. Valuation Analysis — P/E, P/S, growth, peer comparison commentary
6. Management Assessment — key executives + strengths/risks assessment
7. Framework Overview — all dimensions at a glance
8. Dimension slides — one per framework dimension (scored 1–5 with evidence)
9. Open Questions — 4 institutional-quality questions with analyst context
10. Source Trail — all cited sources with type badges and links

## Installation

```bash
# 1. Copy the skill to your Claude skills directory
cp -r /path/to/investorlens-skill ~/.claude/skills/investorlens

# 2. That's it — no dependencies, no API keys, no config
```

> **Requires:** Claude Code with web search access (claude.ai or Claude Code CLI with the Firecrawl or built-in web search MCP enabled)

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

Navigate with arrow keys or spacebar. Print to PDF with Cmd+P (Mac) / Ctrl+P (Windows).

## Design system

The deck uses the InvestorLens paper-and-ink aesthetic:
- **Paper** `#F0EBDE` — warm cream background
- **Ink** `#1F2BE0` — deep electric blue typography and borders
- **Grid** — subtle blue grid pattern at 48px intervals
- **Typography** — Newsreader (serif headings), Hanken Grotesk (body/data), DM Mono (labels/mono)

## Why this exists

Claude has web search and strong analytical reasoning — but free-form prompts produce inconsistent output. This skill enforces:
- A **repeatable, curated framework** matched to company type
- **Consistent slide structure** that institutional investors recognize
- **Scored dimensions** that force prioritization over narrative
- **Cited evidence** that separates informed judgment from vibes

The result is closer to what a junior analyst at a growth equity fund would hand you — not a Wikipedia summary.

## Relationship to InvestorLens (web app)

This skill is the Claude-native version of the InvestorLens Next.js web app. The web app has hardcoded seed data for 5 tickers and runs on Vercel Hobby's 30-second Edge Function limit. This skill has no such constraints — it can analyze any ticker, searches in real time, and requires zero infrastructure.

## Dependencies on other skills

InvestorLens borrows its slide output conventions from two skills:
- **frontend-slides** — 1920×1080 fixed-stage HTML presentation methodology, `viewport-base.css` scaling approach
- **beautiful-html-templates** — design vocabulary, color system, typography pairing

These skills are referenced for design inspiration; InvestorLens does not call them directly. You do not need them installed for InvestorLens to work.

## License

MIT — use freely, modify as needed.
