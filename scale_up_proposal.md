# 1000-Company Scale-Up Proposal
## How to Build a Qualified ICP List of 1000 Federer Companies in One Month
### DeepThought Business Analytics Internship – Part B

---

## Executive Summary

A 1000-company qualified list requires a **funnel**, not a bulk download. Based on DeepThought's stated ~30% yield rate, I'd need to investigate approximately 3,000–3,500 companies to produce 1,000 genuinely qualified prospects. This proposal maps that funnel across 4 weeks.

---

## Where to Source the Initial Universe (~3,500 companies)

| Source | Why It Works for This ICP | Expected Yield |
|---|---|---|
| **MCA21 / Zauba Corp** | Filter by "Private Limited" + NIC code (specialty chemicals: 20, pharma: 21, biotech: 72) + paid-up capital Rs.1Cr–Rs.50Cr as revenue proxy | ~800 companies |
| **NSE/BSE SME Exchange** | Listed SMEs with disclosed revenues; already filtered for Rs.50Cr–Rs.500Cr range; audited financials available | ~200 companies |
| **DSIR R&D Recognition List** | Ministry of Science public PDF updated annually; every company on it has a recognized R&D centre – direct differentiation filter | ~150 companies |
| **USFDA Drug Master File database** | Any Indian company with a DMF is a specialty/regulated manufacturer – instant ICP qualifier for pharma segment | ~100 companies |
| **LinkedIn Company Search (API/scrape)** | Filter: India + Manufacturing industry + 51–500 employees + specific city – gives a mid-size manufacturer universe | ~700 companies |
| **Industry Association Member Lists** | FICCI Chemicals, ABLE (biotech), FHRAI, ASSOCHAM pharma – publicly available member directories | ~300 companies |
| **MIDC Online Directory** | State industrial zone tenant lists for Maharashtra, Gujarat, Karnataka, Telangana; confirms physical manufacturing | ~400 companies |
| **PLI Scheme Applicant Lists** | DPIIT releases PLI beneficiary lists for pharma, chemicals, food processing; every company is a manufacturer in a growing sector | ~150 companies |
| **Export Promotion Council Directories** | CHEMEXCIL (chemicals), PHARMEXCIL (pharma), APEDA (food/agri) – exporters are usually specialty/differentiated by definition | ~300 companies |
| **Tracxn / Crunchbase India** | Deep-tech and biotech startups with disclosed funding; VC-funded ones may be auto-disqualified but the universe reveals spinoffs and adjacent companies | ~100 companies |

**Total initial universe: ~3,200 companies (buffer above 3,000 needed)**

---

## How to Automate the Qualification Step

### Tiered Scoring Pipeline

**Tier 1 – Automated Hard Filters (run in bulk):**
- Revenue band check: Screener.in API or MCA paid-up capital proxy → auto-exclude <Rs.30Cr and >Rs.500Cr
- Ownership check: MCA shareholder pattern → auto-flag PE/VC/large-group subsidiaries
- Website freshness: HTTP HEAD request → auto-flag 404 or last-modified >2 years
- Trader flag: Search website text for "wholesale," "import," "trading" keywords → flag for manual review

**Tier 2 – Semi-Automated Scoring (AI-assisted):**
- Feed company website text to Claude API: "Does this company manufacture physical products in India? Is the founder technically trained? List any certifications, patents, or R&D mentions."
- Output: structured JSON with Yes/No + evidence per criterion
- Human spot-checks 10% of AI outputs for calibration

**Tier 3 – Manual Deep Dive (top 1,500 after Tier 1–2):**
- LinkedIn founder verification
- Revenue cross-check via Screener.in or annual report
- Recent news / hiring signals

---

## Quality Control Plan

| Problem | Solution |
|---|---|
| False positives (traders passing as manufacturers) | Mandate at least one of: DSIR recognition / USFDA DMF / ISO 13485 / NABL accreditation / AS9100 as a hard qualifier |
| Duplicate companies | Normalize company names + website domain as dedup key; check PAN/CIN via MCA |
| Missing revenue data | Use paid-up capital × 5–10x as rough proxy for private companies; flag as "estimated" |
| Stale data | Auto-flag any company with LinkedIn last-activity >18 months; human re-verify before adding |
| Borderline cases | Create a separate "borderline" tab; review weekly with a senior to calibrate scoring |

---

## Week-by-Week Plan

### Week 1: Data Infrastructure + Universe Building
- Set up data schema (Google Sheet → Airtable with automation)
- Pull MCA21 / DSIR / USFDA source data into master universe list
- Build LinkedIn scraper or use Phantombuster for city+industry filtering
- **Target: 3,000+ raw companies in master list by end of Week 1**
- Realistic output: ~3,200 raw companies

### Week 2: Tier 1 Automated Filtering
- Run revenue/ownership hard filters on full universe
- Website freshness + keyword trader-flag scan
- Claude API batch run on company descriptions (Tier 2 scoring)
- **Target: 1,500 companies surviving Tier 1+2 filters**
- Realistic output: ~1,400–1,600 companies

### Week 3: Manual Deep Dive + Scoring
- LinkedIn founder verification at scale (30–40 companies/day)
- Revenue cross-check and news scan for each
- Assign final 6-criterion scores with evidence
- Flag borderlines separately
- **Target: 1,000 fully scored companies + 200 borderlines**
- Realistic output: ~950–1,050 qualified + ~250 borderlines

### Week 4: Quality Control + Deliverable
- 10% spot-check: pick 100 random companies; verify 3 key facts each
- Fix errors, remove duplicates, fill missing fields
- Add personalization hooks for top 200 (highest-priority prospects)
- Format final CSV + upload to GitHub with methodology doc
- **Target: Final 1,000-company list delivered**
- Realistic output: 1,000 qualified + 200 borderlines documented

---

## Realistic Yield Estimates

| Stage | Input | Expected Yield | Output |
|---|---|---|---|
| Raw universe | 3,200 | — | 3,200 |
| After hard filters (revenue, ownership, website) | 3,200 | 55% | ~1,760 |
| After AI scoring (Tier 2) | 1,760 | 75% | ~1,320 |
| After manual deep dive (Tier 3) | 1,320 | 80% | ~1,056 |
| After quality control | 1,056 | 95% | **~1,000 qualified** |

---

## Tools Required

| Tool | Purpose |
|---|---|
| Claude API (Sonnet) | Batch website text analysis for criterion scoring |
| Phantombuster or LinkedIn Sales Navigator | Company universe + founder profile data |
| Screener.in | Revenue verification for listed companies |
| MCA21 API / Zauba Corp | CIN lookup, ownership structure |
| Airtable | Data pipeline management with automation |
| GitHub | Version-controlled deliverable storage |
| Google Sheets | Collaborative review during quality-check week |

---

## Hand-Drawn Diagram Reference
*(Submit this separately as a photo in Internshala chat)*

The diagram should show:
- A funnel: 3,200 → 1,760 → 1,320 → 1,056 → 1,000
- Data sources feeding into Week 1 (MCA, DSIR, LinkedIn, USFDA etc.)
- Week labels (W1: Universe, W2: Auto-filter, W3: Manual scoring, W4: QC)
- Quality gates at each stage
- Tool icons at each stage
- Branching to "Borderline" bucket at Week 3

