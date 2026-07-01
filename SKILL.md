---
name: investorlens
description: >
  Institutional-grade investment framework analysis for any publicly traded company.
  Automatically selects the right framework (Digital Health, AI Infrastructure, Consumer
  Fintech, EdTech, or Cybersecurity), researches the company via web search, scores each
  dimension 1–5 with cited evidence, and outputs a scrollable single-page HTML report with
  left sidebar navigation, SVG charts, and a PDF export button — in the InvestorLens
  paper-and-ink design system. Use when the user wants a structured, repeatable investment
  framework analysis — not a generic AI summary.
---

# InvestorLens

Generate a structured investment framework analysis for any publicly traded company and
deliver it as a polished, self-contained scrollable HTML document.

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

If the company does not fit any framework cleanly, tell the user and ask whether to apply the closest match or skip framework sections.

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
- Revenue breakdown by segment (for the revenue mix chart)
- Per-user metric trend data if framework is consumer-facing (for the trend chart)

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

## Phase 4 — Generate the HTML document

Output a **single self-contained scrollable HTML file** — not a slide deck. The document has a fixed top bar, a sticky left sidebar with table of contents, and a scrollable main content area.

### File name
`<TICKER>-investorlens-<YYYY-MM-DD>.html`

### Document structure

```
┌─────────────────────────────────────────────────────────┐
│  Top bar: TICKER · Company · Framework · Score  [↗ PDF] │ ← fixed, 60px
├──────────────┬──────────────────────────────────────────┤
│  Sidebar     │  Main content (scrollable)               │
│  264px fixed │  max-width ~900px                        │
│              │                                          │
│  Score: 3.5  │  Sections in order (see below)           │
│  TOC links   │  17–18px body text, no CSS scaling       │
│              │  SVG charts inline at key moments        │
└──────────────┴──────────────────────────────────────────┘
```

### Section sequence

| Section | Content |
|---|---|
| Business Snapshot | Business summary, who pays, revenue streams, vs. traditional model, peers |
| Investment Thesis | Framework match signals (tag-labeled), framework confidence, overall score |
| Financial Metrics | Scale + Revenue cards → **Revenue Mix chart** → Profitability cards → Insight boxes → Platform/ARPU cards → **Trend chart (conditional)** → Peer comparison tables |
| Valuation Analysis | P/E primary (if profitable), P/S secondary, growth commentary, verdict |
| Management | Key executives + assessment |
| Framework Overview | **Radar chart** → Dimension rows (all at a glance) |
| Dimension Detail × N | One section per dimension with score badge, evidence, missing evidence, analyst question |
| Open Questions | 4 substantive analytical questions as cards |
| Sources | Numbered, linked, with type badges |
| Definitions | Large Cap threshold, FY vs TTM explanation, data notes |

---

## InvestorLens Design System

### Palette

```css
:root {
  --paper: #F0EBDE;
  --ink: #1F2BE0;
  --ink-soft: #5560E5;
  --ink-dim: rgba(31,43,224,0.16);
  --ink-faint: rgba(31,43,224,0.05);
  --green: #1a7f4b;
  --amber: #b56f0c;
  --red: #c03030;
  --sidebar-w: 264px;
  --header-h: 60px;
}
```

### Typography (Google Fonts)

```html
<link href="https://fonts.googleapis.com/css2?family=Newsreader:ital,wght@0,400;0,500;0,600;1,300;1,400;1,500;1,600&family=Hanken+Grotesk:wght@400;500;600;700&family=DM+Mono:wght@400;500&display=swap" rel="stylesheet">
```

- **DM Mono** — labels, data values, mono text, 11–13px, letter-spacing 0.10–0.14em, uppercase
- **Newsreader italic** — section headings 36–44px, score numbers, italic style
- **Hanken Grotesk** — body text 17–18px, line-height 1.65–1.72

### Layout skeleton

```css
body { font-family:'Hanken Grotesk',sans-serif; background:var(--paper); color:var(--ink-soft); font-size:17px; }

#topbar {
  position:fixed; top:0; left:0; right:0; height:var(--header-h);
  background:var(--paper); border-bottom:2px solid var(--ink);
  display:flex; align-items:center; justify-content:space-between;
  padding:0 32px 0 calc(var(--sidebar-w) + 40px); z-index:100;
}

#sidebar {
  position:fixed; top:var(--header-h); left:0; bottom:0; width:var(--sidebar-w);
  border-right:1px solid var(--ink-dim); overflow-y:auto; background:var(--paper);
  padding:28px 0 40px; z-index:90;
}

#main {
  margin-left:var(--sidebar-w); margin-top:var(--header-h);
  padding:64px 64px 120px; max-width:calc(var(--sidebar-w) + 900px);
}

.section { margin-bottom:88px; scroll-margin-top:calc(var(--header-h) + 24px); }
.section-label { font-family:'DM Mono',monospace; font-size:12px; letter-spacing:.14em; text-transform:uppercase; }
.section-title { font-family:'Newsreader',serif; font-style:italic; font-size:44px; color:var(--ink); line-height:1.15; margin-bottom:28px; }
```

### Sidebar TOC

```css
.sidebar-link { display:block; padding:7px 24px; font-size:14px; color:var(--ink-soft); text-decoration:none; border-left:2px solid transparent; }
.sidebar-link.active { color:var(--ink); border-left-color:var(--ink); font-weight:600; }
.sidebar-link.sub { padding-left:36px; font-size:13px; }
```

JavaScript to highlight active section on scroll:
```javascript
const links = document.querySelectorAll('.sidebar-link');
const sections = document.querySelectorAll('.section');
function onScroll() {
  let cur = '';
  sections.forEach(s => { if (s.getBoundingClientRect().top <= 84) cur = s.id; });
  links.forEach(l => l.classList.toggle('active', l.getAttribute('href') === '#' + cur));
}
window.addEventListener('scroll', onScroll, { passive:true });
onScroll();
```

### Export button (top-right)

```html
<button onclick="window.print()" style="font-family:'DM Mono',monospace;font-size:12px;letter-spacing:.1em;text-transform:uppercase;padding:8px 18px;cursor:pointer;background:none;border:1px solid var(--ink);color:var(--ink);">↗ Export PDF</button>
```

```css
@media print {
  #topbar, #sidebar { display:none; }
  #main { margin:0; padding:40px; max-width:100%; }
}
```

### Metric cards

Color-coded top border conveys performance at a glance:
- `.m-card.g` — green top border: strong/positive metric
- `.m-card.a` — amber top border: watch / elevated multiple
- `.m-card.r` — red top border: risk / concern
- `.m-card.b` — ink blue top border: neutral/informational

```css
.m-card { border:1px solid var(--ink-dim); padding:20px 22px; background:var(--ink-faint); border-top:3px solid var(--ink-dim); }
.m-card.g { border-top-color:var(--green); }
.m-card.a { border-top-color:var(--amber); }
.m-card.r { border-top-color:var(--red); }
.m-card.b { border-top-color:var(--ink); }
.m-label { font-family:'DM Mono',monospace; font-size:11px; letter-spacing:.12em; text-transform:uppercase; color:var(--ink-soft); margin-bottom:8px; }
.m-val { font-family:'Newsreader',serif; font-size:36px; font-weight:600; color:var(--ink); line-height:1.05; }
.m-sub { font-family:'DM Mono',monospace; font-size:12px; color:var(--ink-soft); margin-top:6px; }
.trend-up { color:var(--green); }
.trend-dn { color:var(--red); }
.trend-n  { color:var(--amber); }
```

### Insight callout box

Used after data blocks to provide the "so what" analysis. Color variant by type:
- Default (blue border): general insight
- `.insight.green`: positive signal
- `.insight.amber`: watch item / nuance
- `.insight.red`: risk / concern

```css
.insight { background:var(--ink-faint); border:1px solid var(--ink-dim); border-left:4px solid var(--ink); padding:20px 28px; margin:24px 0; }
.insight.green { border-left-color:var(--green); }
.insight.amber { border-left-color:var(--amber); }
.insight.red   { border-left-color:var(--red); }
.insight-label { font-family:'DM Mono',monospace; font-size:11px; letter-spacing:.14em; text-transform:uppercase; color:var(--ink); margin-bottom:8px; }
.insight-body  { font-size:17px; line-height:1.65; color:var(--ink-soft); }
```

### Peer comparison bar table

```css
.bar-table { width:100%; border-collapse:collapse; margin:20px 0; }
.bar-table th { font-family:'DM Mono',monospace; font-size:11px; letter-spacing:.1em; text-transform:uppercase; text-align:left; padding:10px 14px; border-bottom:2px solid var(--ink-dim); }
.bar-table td { font-size:15px; padding:11px 14px; border-bottom:1px solid var(--ink-dim); vertical-align:middle; }
.bar-table td.num { font-family:'DM Mono',monospace; color:var(--ink); font-size:14px; }
.bar-table tr.self td { color:var(--ink); font-weight:700; background:var(--ink-faint); }
.bar-track { height:8px; background:var(--ink-dim); flex:1; min-width:80px; }
.bar-fill { height:8px; background:var(--ink); }
.bar-wrap { display:flex; align-items:center; gap:10px; }
```

For peer comparison: **use P/E as the primary metric if the company is GAAP-profitable**. Use P/S as secondary context. Mark companies that are not yet profitable as "N/A" in P/E column.

### Inline citations

```html
<a href="#src-1" class="cite">[1]</a>
```
```css
.cite { font-family:'DM Mono',monospace; font-size:11px; color:var(--ink); vertical-align:super; margin-left:2px; text-decoration:none; border-bottom:1px solid var(--ink-dim); }
```

### Data labeling conventions

Always clarify data provenance in metric card subtitles:
- `FY2025 (Full Year · Audited)` — not "FY2025" alone
- `TTM (Jul 2025–Jun 2026)` — always specify the date range
- `Large Cap (>$10B by convention)` — not just "Large Cap"
- Estimates must be prefixed with `~` and noted as estimates in source footnotes

---

## Charts — Always include

### Chart 1: Revenue Mix Donut (SVG)

Place in the **Financial Metrics** section after the revenue/scale metric cards.

Shows revenue segment breakdown for the most recent reported quarter or year. SVG donut using stroke-dasharray on overlapping circles. Render beside a text legend.

**SVG technique:**
- Circle `r=100`, `stroke-width=50`, `circumference=628.3`
- Each segment is a `<circle>` with `stroke-dasharray="seg_length 628.3"` and `stroke-dashoffset="-cumulative_previous"`
- Group rotated `transform="rotate(-90 150 150)"` so segments start at 12 o'clock
- Label each segment in the legend with: amount · percentage · one-word characterization

**Segment colors:**
- Primary recurring revenue (NII, subscription base): `#1F2BE0` (ink)
- Secondary transactional revenue: `#5560E5` (ink-soft)
- High-risk or cyclical revenue (PFOF, crypto): `#9BA3F7` (light purple)
- Growth revenue (new subscription tier, advisory): `#b56f0c` (amber)

Adapt segment labels to the company's actual revenue model. If fewer than 3 distinct segments exist, combine "other" into one. Always note the data period (e.g., "Q4 2025") and cite the source.

### Chart 2: Framework Radar (SVG hexagonal)

Place in the **Framework Overview** section, above the dimension rows.

Shows all framework dimension scores on a hexagonal radar. Always rendered regardless of framework — adapt to the number of dimensions (typically 5–8). For non-hexagonal counts, use an N-gon polygon.

**SVG technique (for 6-dimension hexagonal radar):**

Center `(240, 220)`, max radius `140`. Axes at 60° intervals, starting from top (12 o'clock):

```
Axis angles (from top, clockwise):
  0°  → dx= 0,      dy=-140   → (240, 80)
 60°  → dx=+121.2,  dy=-70    → (361, 150)
120°  → dx=+121.2,  dy=+70    → (361, 290)
180°  → dx= 0,      dy=+140   → (240, 360)
240°  → dx=-121.2,  dy=+70    → (119, 290)
300°  → dx=-121.2,  dy=-70    → (119, 150)
```

Grid rings at scale 0.2, 0.4, 0.6, 0.8, 1.0 (fill="none", faint stroke).
Data polygon: each vertex at `center + axis_vector * (score/max_score)`.
Fill: `rgba(31,43,224,0.09)`, stroke `#1F2BE0` 2.5px.

Score dot colors:
- Score 4–5: `#1F2BE0` (ink)
- Score 3: `#b56f0c` (amber)
- Score 1–2: `#c03030` (red, larger dot r=7)

Labels: DM Mono 10.5px uppercase outside each vertex; score in Newsreader serif 15px below label. Use text-anchor="end" for left-side labels, "start" for right, "middle" for top/bottom.

ViewBox `"0 0 480 440"` accommodates label overflow around the hexagon.

---

## Charts — Conditional

### Chart 3: Per-User Metric Trend Line (SVG)

**Include only for these frameworks:** `consumer_fintech_v1`, `consumer_subscription_edtech_v1`, `digital_health_v1`

**Do not include** for `ai_infra_enterprise_v1` or `cybersecurity_network_v1` (enterprise ARR per contract is not meaningful as a per-user trend).

Place in the **Financial Metrics** section after the per-user / platform metric cards.

**Metric to trend by framework:**
- `consumer_fintech_v1`: ARPU (Annual Revenue Per Funded User)
- `consumer_subscription_edtech_v1`: DAU/MAU ratio or paying subscriber count
- `digital_health_v1`: Subscriber count or LTV trend

Show 4–6 data points across the most recent 2–3 years. Mark estimates with `~` prefix on value labels. Use `✓` on cited data points. Label each X-axis point with the quarter or period.

**SVG technique:**
- ViewBox `"0 0 680 210"`, chart area `x:60–660`, `y:20–170`
- `<polyline>` for the line, `fill="none" stroke="#1F2BE0" stroke-width="2.5"`
- `<polygon>` area fill with linear gradient (ink 12% opacity → 2%)
- `<circle r="5">` for each data point; the most recent cited point uses `r=7`
- Horizontal grid lines with `stroke-dasharray="4 4"` at round Y values
- Annotate the most recent YoY change with a dashed leader line and `▲ +X% YoY` label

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
- **Net Revenue Retention:** What is NRR by segment (government vs commercial)? Is the platform driving expansion or new logos? How durable is the expansion rate?
- **Rule of 40:** What is revenue growth + FCF margin? How much does SBC inflate GAAP profitability? What is the underlying cash Rule of 40?
- **Platform vs Point Solution:** How many modules does a typical customer deploy? What is the switching cost in years of operational data? How does the platform compete with hyperscaler-native AI tooling?
- **AI / Data Moat:** Is the moat in the data, the LLM capability (commoditizable), or the deployment methodology? How does it hold as foundation models become APIs?
- **Go-to-Market:** What is the sales cycle length? What is the boot camp or equivalent close rate? How is partner/reseller channel developing?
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
- **AI Personalization:** Does the AI personalization demonstrably improve learning outcomes vs. control? Is it a defensible moat vs. general-purpose AI tutors? How does the AI feature tier track toward 20%+ of paid mix?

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
- **Zero Trust Positioning:** What is the win rate vs. key competitors in head-to-head SASE evaluations? Is the primary buying criterion performance, security breadth, or pricing?
- **Threat Intelligence:** How does the network-level threat intelligence moat compare to endpoint-centric security vendors? Is the data advantage durably defensible as zero-trust moves to the endpoint layer?
- **Federal/Commercial Mix:** What percentage of revenue is federal? Do IL4/IL5 certifications exist for classified workloads? How exposed is federal revenue to budget cycles or geopolitical events?

---

## Output quality checklist

Before writing the HTML file, verify:
- [ ] Every dimension has a score (1–5) or explicit null with reason
- [ ] Every score has at least one cited fact from research
- [ ] No two adjacent dimensions have the same score without justification
- [ ] Financial metrics clarify data period: `FY2025 (Full Year · Audited)` vs `TTM (Jul–Jun)`
- [ ] Market cap classification includes the threshold: `Large Cap (>$10B by convention)`
- [ ] Estimated values are prefixed with `~` in both metric cards and chart labels
- [ ] At least 3 sources are cited (ideally: 1 SEC filing, 1 earnings call, 1 news/analyst)
- [ ] Peer comparison uses P/E as primary metric if the company is GAAP-profitable
- [ ] Revenue Mix donut chart is included and segments match the company's actual revenue model
- [ ] Framework Radar chart is included with correct polygon coordinates for N dimensions
- [ ] Per-user trend chart is included **only** for `consumer_fintech_v1`, `consumer_subscription_edtech_v1`, `digital_health_v1`
- [ ] Insight callout boxes follow each data block with a "so what" analysis sentence
- [ ] Valuation commentary addresses the specific multiples found
- [ ] Management section has real names and real backgrounds from search results
- [ ] 4 open questions are substantive — not generic, not answerable from search
- [ ] Definitions block at bottom of Sources section explains Large Cap / FY / TTM / ARPU

After writing the HTML file:
- [ ] Open it: `open <filename>.html`
- [ ] Scroll through all sections — no content truncated, no overflow
- [ ] Confirm sidebar TOC links scroll to correct sections
- [ ] Confirm radar chart polygon renders correctly (red dot on weak dimensions)
- [ ] Confirm donut chart segments fill the full circle with no gaps
- [ ] Export PDF button visible in top-right corner
