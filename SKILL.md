---
name: investorlens
description: >
  Institutional-grade investment framework analysis for any publicly traded company.
  Automatically selects the right framework (Digital Health, AI Infrastructure, Consumer
  Fintech, EdTech, or Cybersecurity), researches the company via web search, scores each
  dimension 1–5 with cited evidence, and outputs a beautiful 1920×1080 HTML slide deck
  in the InvestorLens paper-and-ink design system. Use when the user wants a structured,
  repeatable investment framework analysis — not a generic AI summary.
---

# InvestorLens

Generate a structured investment framework analysis for any publicly traded company and
deliver it as a polished, self-contained HTML slide deck.

---

## How to invoke

```
/investorlens <TICKER>
/investorlens PLTR
/investorlens NVDA deep-dive
```

If no ticker is given, ask for one before proceeding.

---

## Phase 1 — Identify the company and select a framework

**Step 1.1 — Identify sector and business model**

Search for: `<TICKER> <Company Name> business model sector industry 2024 2025`

Determine:
- Sector and sub-industry
- Primary revenue model (subscription, enterprise SaaS, lending, advertising, etc.)
- Who pays and why

**Step 1.2 — Select the framework**

Match the company to exactly one framework from the library below:

| Company type | Framework ID |
|---|---|
| Digital health, consumer telehealth, DTC prescription | `digital_health_v1` |
| AI infrastructure, enterprise data/analytics software | `ai_infra_enterprise_v1` |
| Consumer fintech, neo-banking, digital lending | `consumer_fintech_v1` |
| Consumer subscription, edtech, language/skills apps | `consumer_subscription_edtech_v1` |
| Cybersecurity, network security, SASE, Zero Trust | `cybersecurity_network_v1` |

If the company does not fit any framework cleanly, tell the user and ask whether to apply the closest match or skip the framework slides.

---

## Phase 2 — Research

Run these searches in parallel. Cite every specific fact with its source.

| Search | Purpose |
|---|---|
| `<TICKER> 10-K annual report 2024 SEC EDGAR` | Business model, risk factors, financials |
| `<TICKER> <Company> Q4 2024 OR Q1 2025 earnings call transcript` | Forward guidance, management commentary |
| `<Company> <TICKER> analyst report OR investment thesis 2025` | Market consensus, key debates |
| `<Company> <TICKER> news 2025` | Recent developments, regulatory events |
| `site:sec.gov <Company> 10-K` | Direct SEC filing access |

Collect at minimum:
- Revenue, revenue growth YoY, gross margin, EBITDA margin
- Market cap, P/S ratio, P/E (forward and TTM if available)
- 2–3 peer companies with comparable multiples
- Key management names and roles
- 3–5 major risks disclosed or reported
- Framework-relevant evidence for each dimension

---

## Phase 3 — Apply the framework

For each dimension in the selected framework:

1. **Score 1–5** using this scale:
   - 5 = Exceptional, clearly best-in-class with strong evidence
   - 4 = Strong, above average with good evidence
   - 3 = Developing or mixed — directionally positive but not proven
   - 2 = Below average — concerning signals, weak evidence
   - 1 = Very weak — fundamental structural problem

2. **Evidence summary** — 1 sentence citing a specific fact, metric, or event from research

3. **Missing evidence** — 1 sentence on what you couldn't find but would change the score

4. **Analyst question** — 1 sharp professional question that an institutional investor would ask

5. **Confidence** — High / Medium / Low based on quality of sources found

**Scoring discipline:**
- Do not give 4s or 5s without a specific cited fact. If you have weak evidence, give 2–3 with Low confidence.
- Do not give the same score to every dimension. Real companies have variance.
- If a dimension is entirely inapplicable to this company, note it and score null.

---

## Phase 4 — Generate the slide deck

Output a single self-contained HTML file following the InvestorLens design system below.

### File name
`<TICKER>-investorlens-<YYYY-MM-DD>.html`

### Slide sequence

| # | Slide | Content |
|---|---|---|
| 0 | Cover | Ticker, company name, framework name, avg score /5, key metrics (market cap, growth, gross margin), generated date |
| 1 | Business Snapshot | Business summary, who pays, revenue model, vs traditional model, key competitors |
| 2 | Investment Thesis | Why interesting, framework match bullets, framework confidence |
| 3 | Financial Metrics | Key metrics grid (market cap, revenue TTM, revenue growth, gross margin, P/S, P/E fwd, P/E TTM, EBITDA margin) + peer comparison table |
| 4 | Valuation Analysis | AI valuation commentary: P/E, P/S, growth, peer comparison, overall verdict |
| 5 | Management Assessment | Key executives (name, role, background) + AI assessment (summary, strengths, risks, overall rating) |
| 6 | Framework Overview | All dimensions at a glance: name, score /5, dot rating, 1-line evidence |
| 7…N | Dimension Detail | One slide per dimension: name, weight, score, evidence summary, missing evidence, analyst question, why it matters, evaluation questions |
| N+1 | Open Questions | 4 key analytical questions with dimension name and analyst context |
| N+2 | Source Trail | All sources cited: type badge, title (linked), organization, date |

### Navigation
- Arrow keys Left/Right and Space to advance
- Slide counter bottom-center
- Print / ↗ PDF via Ctrl+P

---

## InvestorLens Design System

### Palette and variables
```css
:root {
  --paper: #F0EBDE;
  --ink: #1F2BE0;
  --ink-soft: #5560E5;
  --ink-dim: rgba(31, 43, 224, 0.18);
  --grid: rgba(31, 43, 224, 0.06);
  --stage-bg: #0a0a0a;
  --slide-bg: var(--paper);
}
```

### Typography
```css
/* Load from Google Fonts */
@import url('https://fonts.googleapis.com/css2?family=Newsreader:ital,wght@0,400;0,500;0,600;1,300;1,400;1,500&family=Hanken+Grotesk:wght@400;500;600;700&family=DM+Mono:wght@400;500&display=swap');

/* Labels / chrome */
.mono { font-family: 'DM Mono', monospace; font-size: 14px; letter-spacing: .12em; text-transform: uppercase; color: var(--ink-soft); }

/* Headings */
.serif { font-family: 'Newsreader', Georgia, serif; font-style: italic; color: var(--ink); }

/* Body / data */
.sans { font-family: 'Hanken Grotesk', sans-serif; color: var(--ink-soft); }
```

### Grid background (apply to .deck-stage::before)
```css
.deck-stage::before {
  content: '';
  position: absolute;
  inset: 0;
  background-image:
    linear-gradient(to right, var(--grid) 1px, transparent 1px),
    linear-gradient(to bottom, var(--grid) 1px, transparent 1px);
  background-size: 48px 48px;
  pointer-events: none;
  z-index: 0;
}
```

### Slide shell
Every slide uses a 3-row grid: top chrome (88px) | body (flex-1) | bottom chrome (88px).
Top and bottom chrome have a 2px solid `var(--ink)` border.
Body has `overflow: hidden`.

```css
.slide { display: grid; grid-template-rows: 88px 1fr 88px; }
.s-top, .s-bot { padding: 0 80px; display: flex; align-items: center; justify-content: space-between; }
.s-top { border-bottom: 2px solid var(--ink); }
.s-bot { border-top: 2px solid var(--ink); }
.s-body { overflow: hidden; position: relative; }
```

### Two-column layouts
```css
/* 50/50 split with right panel 560px */
.col2 { display: grid; grid-template-columns: 1fr 560px; height: 100%; }
.col2-main { padding: 72px 72px 72px 80px; border-right: 1px solid var(--ink-dim); overflow: hidden; }
.col2-side { padding: 72px 64px; overflow: hidden; display: flex; flex-direction: column; justify-content: space-between; }

/* 70/30 split with right panel 480px */
.col2-70 { display: grid; grid-template-columns: 1fr 480px; height: 100%; }
.col2-70-main { padding: 64px 64px 64px 80px; border-right: 1px solid var(--ink-dim); overflow: hidden; }
.col2-70-side { padding: 64px 56px; overflow: hidden; }
```

### Key components

**Score box** (used on Cover and Dimension slides):
```css
.score-box { border: 2px solid var(--ink); padding: 40px 48px; position: relative; }
.score-box::before { content: 'FRAMEWORK SCORE'; position: absolute; top: -11px; left: 20px;
  background: var(--paper); padding: 0 10px;
  font-family: 'DM Mono', monospace; font-size: 13px; letter-spacing: .14em; color: var(--ink-soft); }
.score-num { font-family: 'Newsreader', serif; font-size: 116px; font-weight: 600; color: var(--ink); line-height: 1; }
```

**Score dots** (5-dot visual rating):
```css
.dot-f { width: 14px; height: 14px; border-radius: 50%; background: var(--ink); }
.dot-e { width: 14px; height: 14px; border-radius: 50%; background: var(--ink-dim); }
```

**Evidence block** (used on Dimension slides):
```css
.ev-block { border-left: 3px solid var(--ink); padding-left: 20px; margin-bottom: 20px; }
.ev-label { font-family: 'DM Mono', monospace; font-size: 14px; letter-spacing: .14em;
  text-transform: uppercase; color: var(--ink-soft); margin-bottom: 6px; }
```

**Tag chips**:
```css
.tag { font-family: 'DM Mono', monospace; font-size: 14px; border: 1px solid var(--ink-dim);
  padding: 5px 14px; color: var(--ink-soft); border-radius: 2px; }
.tag-filled { font-family: 'DM Mono', monospace; font-size: 14px; border: 1px solid var(--ink);
  padding: 5px 14px; color: var(--ink); border-radius: 2px; }
.strength-chip { background: rgba(31,43,224,.06); border: 1px solid var(--ink); color: var(--ink); }
.risk-chip { background: rgba(200,68,68,.06); border: 1px solid #c44; color: #c44; }
```

**Source row**:
```css
.source-row { display: flex; align-items: flex-start; gap: 24px; padding: 18px 0; border-bottom: 1px solid var(--ink-dim); }
.source-type { font-family: 'DM Mono', monospace; font-size: 13px; border: 1px solid var(--ink-dim);
  padding: 4px 10px; color: var(--ink-soft); white-space: nowrap; margin-top: 2px; }
.source-link { font-family: 'Hanken Grotesk', sans-serif; font-size: 20px; font-weight: 500;
  color: var(--ink); text-decoration: none; }
```

### Navigation JS
```javascript
let cur = 0;
const slides = document.querySelectorAll('.slide');
const tot = slides.length;

function show(n) {
  slides.forEach((s, i) => {
    s.classList.toggle('active', i === n);
  });
  cur = n;
  document.getElementById('ctr').textContent =
    String(n + 1).padStart(2, '0') + ' / ' + String(tot).padStart(2, '0');
}

function go(d) { show(Math.max(0, Math.min(tot - 1, cur + d))); }

document.addEventListener('keydown', e => {
  if (e.key === 'ArrowRight' || e.key === ' ') { e.preventDefault(); go(1); }
  if (e.key === 'ArrowLeft') { e.preventDefault(); go(-1); }
});

function scale() {
  const s = document.getElementById('deck-stage');
  if (!s) return;
  const sc = Math.min(window.innerWidth / 1920, window.innerHeight / 1080);
  s.style.transform = `translate(${(window.innerWidth - 1920 * sc) / 2}px,${(window.innerHeight - 1080 * sc) / 2}px) scale(${sc})`;
}
show(0); scale(); window.addEventListener('resize', scale);
```

---

## Framework Library

### 1. Digital Health / Consumer Subscription Health
**ID:** `digital_health_v1`  
**Apply to:** DTC telehealth, prescription subscription, consumer healthcare apps  
**Used by:** Healthcare-focused VCs, consumer health equity investors

| Dimension | ID | Weight |
|---|---|---|
| Retention | `retention` | 5 |
| CAC / LTV | `cac_ltv` | 5 |
| Regulatory Risk | `regulatory_risk` | 4 |
| Clinical Trust | `clinical_trust` | 4 |
| Consumer Distribution | `consumer_distribution` | 5 |
| Pricing Power | `pricing_power` | 3 |
| Margin Structure | `margin_structure` | 4 |
| Competitive Moat | `competitive_moat` | 4 |

**Evaluation questions per dimension:**
- **Retention:** What is 12-month subscriber retention by category? Are chronic-condition cohorts retained longer? Does LTV justify CAC at scale?
- **CAC/LTV:** What is blended LTV-to-CAC ratio? How is CAC trending as brand matures? What is payback period?
- **Regulatory Risk:** What is FDA/CMS exposure? Are there compounding, formulary, or reimbursement risks? How would adverse rulings impact revenue?
- **Clinical Trust:** What clinical oversight standards are in place? Are there third-party outcome audits? How does the company respond to safety scrutiny?
- **Consumer Distribution:** What is the organic vs paid acquisition mix? Is brand-driven CAC declining? What is total addressable market?
- **Pricing Power:** Can the company raise prices without subscriber loss? Is pricing set against branded alternatives or cost of care?
- **Margin Structure:** What are gross margins by product? How does fulfillment cost differ across categories? What is the long-run EBITDA margin path?
- **Competitive Moat:** What prevents a well-funded competitor from replicating the model in 18 months? Are there network effects or proprietary data?

---

### 2. AI Infrastructure & Enterprise Software
**ID:** `ai_infra_enterprise_v1`  
**Apply to:** AI platforms, enterprise data analytics, government AI, defense tech software  
**Used by:** Enterprise SaaS growth equity, technology-focused hedge funds

| Dimension | ID | Weight |
|---|---|---|
| Net Revenue Retention | `net_revenue_retention` | 5 |
| Rule of 40 | `rule_of_40` | 4 |
| Platform vs. Point Solution | `platform_vs_point_solution` | 5 |
| AI / Data Moat | `ai_moat` | 5 |
| Go-to-Market Efficiency | `go_to_market` | 4 |
| Government / Defense Exposure | `government_exposure` | 3 |

**Evaluation questions per dimension:**
- **Net Revenue Retention:** What is NRR by segment (government vs commercial)? Is AIP driving expansion or new logos? How durable is the expansion rate?
- **Rule of 40:** What is revenue growth + FCF margin? How much does SBC inflate GAAP profitability? What is the underlying cash Rule of 40?
- **Platform vs Point Solution:** How many modules does a typical customer deploy? What is the switching cost in years of operational data? How does the platform compete with hyperscaler-native AI tooling?
- **AI / Data Moat:** Is the moat in the ontology structure (data), the LLM capability (commoditizable), or the deployment methodology? How does it hold as foundation models become APIs?
- **Go-to-Market:** What is the sales cycle length? What is the AIP Boot Camp or equivalent close rate? How is partner/reseller channel developing?
- **Government Exposure:** What percentage of revenue is government? What is contract renewal risk? How exposed is the business to defense budget cuts or geopolitical events?

---

### 3. Consumer Fintech / Neo-Banking
**ID:** `consumer_fintech_v1`  
**Apply to:** Digital banks, neo-lenders, payment apps, embedded finance  
**Used by:** Fintech-focused VCs, consumer finance growth equity, credit investors

| Dimension | ID | Weight |
|---|---|---|
| Unit Economics | `unit_economics` | 5 |
| Product Breadth / Cross-Sell | `product_breadth` | 5 |
| Regulatory / Banking Risk | `regulatory_banking` | 4 |
| Credit Quality / Loss Rates | `credit_quality` | 4 |
| Engagement & Retention | `engagement_retention` | 5 |
| Path to Profitability | `path_to_profitability` | 4 |

**Evaluation questions per dimension:**
- **Unit Economics:** What is NIM on deposit-funded loans vs warehouse lines? What is contribution margin per member? How does unit economics improve as deposits scale?
- **Product Breadth:** What is multi-product member adoption rate? What is LTV differential between single vs multi-product members? What is the cross-sell velocity?
- **Regulatory Risk:** How does the bank charter create competitive advantage? What is CFPB exposure? How does the Durbin amendment affect interchange revenue?
- **Credit Quality:** What is net charge-off rate by product? How are delinquencies trending? Is the ACL reserve adequate for a mild recession?
- **Engagement & Retention:** What is annual member retention? What percentage of members are active in the last 30 days? How does engagement track with product adoption?
- **Path to Profitability:** Is GAAP profitability structural or driven by one-time items? What is the operating leverage trajectory? What is the downside scenario in a credit cycle downturn?

---

### 4. Consumer Subscription & EdTech
**ID:** `consumer_subscription_edtech_v1`  
**Apply to:** Language learning apps, skills platforms, consumer education subscriptions  
**Used by:** Consumer growth equity, edtech-focused investors

| Dimension | ID | Weight |
|---|---|---|
| DAU / MAU Ratio | `dau_mau` | 5 |
| Subscription Retention | `subscription_retention` | 5 |
| Freemium Conversion | `freemium_conversion` | 4 |
| International Expansion | `international_expansion` | 4 |
| AI / Personalization Moat | `ai_personalization` | 4 |

**Evaluation questions per dimension:**
- **DAU/MAU:** What is the DAU/MAU ratio vs consumer app benchmarks? Are gamification mechanics sustaining or degrading daily habit formation? Does streak behavior increase or substitute for real learning?
- **Subscription Retention:** What is annual subscriber retention for each paid tier? Is rapid subscriber growth masking underlying churn from earlier cohorts? How does retention differ by plan type?
- **Freemium Conversion:** What is the monetization rate (paid subscribers / MAU)? At what MAU scale does conversion plateau? Can the premium tier expand ARPU without cannibalizing base conversion?
- **International Expansion:** What is ARPU and monetization rate by region? Is localized pricing achieving viable unit economics in high-growth, lower-ARPU markets? Which regions are the next conversion opportunity?
- **AI Personalization:** Does the AI personalization demonstrably improve learning outcomes vs. control? Is it a defensible moat vs. general-purpose AI tutors? How does the AI feature tier (e.g., Max) track toward 20%+ of paid mix?

---

### 5. Cybersecurity & Network Security
**ID:** `cybersecurity_network_v1`  
**Apply to:** Network security, SASE/Zero Trust, threat intelligence, CDN/security convergence  
**Used by:** Cybersecurity-focused growth equity, enterprise technology hedge funds

| Dimension | ID | Weight |
|---|---|---|
| Platform Consolidation Opportunity | `platform_consolidation` | 5 |
| Net Revenue Retention | `net_revenue_retention_cyber` | 5 |
| Zero Trust / SASE Positioning | `zero_trust_positioning` | 4 |
| Threat Intelligence / Data Moat | `threat_intelligence` | 4 |
| Federal / Commercial Mix | `federal_commercial_mix` | 3 |

**Evaluation questions per dimension:**
- **Platform Consolidation:** In enterprise SASE evaluations, how often is the company chosen as the platform consolidator vs. a point tool? How many modules does a typical enterprise deploy?
- **Net Revenue Retention:** Is NRR expansion driven by security product expansion or usage-based growth? Which segment has more durable expansion potential? What is NRR by customer size?
- **Zero Trust Positioning:** What is the win rate vs. Zscaler and Palo Alto Networks in head-to-head SASE evaluations? Is the primary buying criterion performance, security breadth, or pricing?
- **Threat Intelligence:** How does the network-level threat intelligence moat compare to endpoint-centric security vendors? Is the data advantage durably defensible as zero-trust moves to the endpoint layer?
- **Federal/Commercial Mix:** What percentage of revenue is federal? Do IL4/IL5 certifications exist for classified workloads? How exposed is federal revenue to budget cycles or geopolitical events?

---

## Output quality checklist

Before writing the HTML file, verify:
- [ ] Every dimension has a score (1–5) or explicit null with reason
- [ ] Every score has at least one cited fact from research
- [ ] No two adjacent dimensions have the same score without justification
- [ ] Financial metrics are filled in (use estimates with note if exact data not found)
- [ ] At least 3 sources are cited (ideally: 1 SEC filing, 1 earnings call, 1 news/analyst)
- [ ] Valuation commentary addresses the specific multiples found
- [ ] Management section has real names and real backgrounds from search results
- [ ] 4 open questions are substantive — not generic, not answerable from search

After writing the HTML file:
- [ ] Open it: `open <filename>.html`
- [ ] Check slide count matches expected total (N dimensions + 9 fixed slides)
- [ ] Verify no text overflows any slide boundary (all containers have `overflow: hidden`)
- [ ] Confirm fonts load and grid background renders
