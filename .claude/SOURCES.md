# Research Sources Registry

This document maintains a registry of all research report sources included in this repository. It provides metadata, citation formats, and guidelines for each source to ensure consistent attribution across all analysis documents.

---

## Currently Included Sources

### 📊 McKinsey & Company

**Status:** Active (Primary source)

**Description:** McKinsey & Company's annual "State of AI" reports provide survey-based research on AI adoption, implementation practices, and business impact across global organizations.

**Reports in Repository:**
- November 2025: "The state of AI in 2025: Agents, innovation, and transformation"
- March 2025: "The state of AI: How organizations are rewiring to capture value"
- May 2024: "The state of AI in early 2024: Gen AI adoption spikes and starts to generate value"
- August 2023: "The state of AI in 2023: Generative AI's breakout year"
- December 2022: "The state of AI in 2022—and a half decade in review"
- December 2021: "The state of AI in 2021"
- November 2020: "The state of AI in 2020"

**Methodology:**
- Survey-based research
- Sample sizes: ~1,500-2,000 participants per year
- Global coverage: ~100+ countries
- Respondents at all organizational levels (C-suite, senior managers, mid-level managers, other roles)
- Self-reported data on AI adoption, EBIT impact, and organizational practices
- Typically conducted quarterly or biannually

**Citation Format:**
- Full: `According to McKinsey's [Month Year] State of AI report, [finding] (Source: [Report name], Exhibit [X], page [Y])`
- Short: `📊 McKinsey [Month Year] reports that [finding]`
- When quoting: `As [Expert Name] stated in McKinsey's [Month Year] report, "[quote]"`

**Visual Marker:** 📊

**Key Characteristics:**
- Focus on organizational practices and self-reported outcomes
- Strong emphasis on "high performers" (organizations reporting >5% EBIT from AI in 2025)
- Longitudinal tracking since 2017
- Methodology changes noted: Threshold for "high performers" shifted from 20% (2021-2023) to 11% (2024) to 5% (2025)

**Location in Repository:**
- PDFs: `1-reports/*.pdf`
- Text versions: `1-reports/txts/*.txt`
- Analysis: `2-analysis/`

**Official Website:** https://www.mckinsey.com/capabilities/quantumblack/our-insights

---

## Reserved for Future Sources

The following source markers are reserved for when additional research sources are added to the repository. This ensures consistent visual markers and prevents confusion.

### 📈 Gartner

**Status:** Reserved (Not yet added)

**Planned Coverage:** Gartner Magic Quadrants, Hype Cycles, CIO Surveys, and AI-related research

**Citation Format:** `📈 Gartner [Report Name] [Year] reports that [finding]`

**Expected Methodology:** Vendor briefings, customer references, analyst assessment, market surveys

### 🔬 Forrester

**Status:** Reserved (Not yet added)

**Planned Coverage:** Forrester Wave reports, predictions, and AI adoption research

**Citation Format:** `🔬 Forrester [Report Name] [Year] reports that [finding]`

**Expected Methodology:** Wave methodology, weighted criteria evaluation, vendor assessments

### 📉 IDC

**Status:** Reserved (Not yet added)

**Planned Coverage:** IDC market forecasts, MaturityScapes, and AI spending research

**Citation Format:** `📉 IDC [Report Name] [Year] reports that [finding]`

**Expected Methodology:** Market sizing, forecasting, technology adoption tracking

---

## Source Comparison Framework

When the repository includes multiple sources, use this framework to compare and contrast findings:

### Methodological Differences

| Source | Primary Method | Sample Focus | Geographic Coverage | Update Frequency |
|--------|---------------|--------------|---------------------|------------------|
| 📊 McKinsey | Survey | All org levels | Global (~100+ countries) | Quarterly/Annually |
| 📈 Gartner | Mixed (surveys, vendor briefings) | IT executives primarily | Global | Ongoing/Quarterly |
| 🔬 Forrester | Wave/Evaluation | Enterprise decision-makers | Global | Annually by category |
| 📉 IDC | Market analysis/Survey | IT and business leaders | Global/Regional | Quarterly |

### When to Use Which Source

**📊 McKinsey:** Best for organizational practices, workforce impact, high-level adoption trends, self-reported business outcomes, CEO and C-suite perspectives

**📈 Gartner:** Best for vendor comparisons, technology maturity assessment, IT strategy guidance, CIO perspectives, Magic Quadrant positioning

**🔬 Forrester:** Best for solution evaluation, competitive analysis, customer experience focus, B2B and B2C distinctions, detailed vendor capabilities

**📉 IDC:** Best for market size and forecasts, technology spending trends, regional market analysis, technology adoption curves, competitive market share

---

## Citation Guidelines Across Sources

### Single-Source Citations

When citing a single source, use the source marker and provide complete attribution:

```markdown
📊 McKinsey's November 2025 report found that 88% of organizations use AI in at least one business function (Source: McKinsey November 2025, Exhibit 1, page 4).
```

### Cross-Source Comparisons

When comparing multiple sources, use the 🔄 CROSS-SOURCE marker:

```markdown
🔄 CROSS-SOURCE: AI adoption rates vary by research source and definition:
- 📊 McKinsey: 88% use AI in ≥1 function (Nov 2025, n=1,993)
- 📈 Gartner: 75% enterprise-wide deployment (2025, n=2,000 IT executives)
- 🔬 Forrester: 65% production deployment (2024, n=1,500 business leaders)

**Methodological note:** McKinsey's broader definition ("use in at least one function") likely accounts for higher percentage versus Gartner/Forrester focus on enterprise-wide deployment.
```

### Conflicting Data

When sources conflict, present both and explain potential reasons:

```markdown
🔄 CROSS-SOURCE: CONFLICTING DATA ON AI BUSINESS VALUE

- 📊 McKinsey: 39% report any EBIT impact (Nov 2025)
- 📈 Gartner: 65% achieve measurable business value (2025)

**Explanation:** Different definitions (EBIT vs. "business value"), different respondents (all levels vs. IT executives), different attribution methodologies (self-reported EBIT % vs. qualitative value assessment).
```

### External Analysis of Sources

When adding your own analysis about source methodologies, use 🔍 EXTERNAL ANALYSIS:

```markdown
🔍 EXTERNAL ANALYSIS: McKinsey's survey-based methodology captures organizational perceptions but lacks financial verification. For actual financial impact assessment, sources like company financial statements or case studies with disclosed ROI would be more authoritative.
```

---

## Adding New Sources

When adding a new research source to the repository, follow these steps:

1. **Select an appropriate visual marker** (emoji) not already in use
2. **Document source metadata** in this file:
   - Description and focus
   - Methodology
   - Sample characteristics
   - Geographic coverage
   - Update frequency
   - Citation format
3. **Add reports** to appropriate directory (consider `1-reports/[source-name]/`)
4. **Update `.claude/AGENTS.md`** with source-specific guidance
5. **Update `readme.md`** to reflect multi-source nature
6. **Create analysis documents** with appropriate source attribution headers
7. **Test** by creating cross-source comparison document

See `.claude/ADD-NEW-SOURCE.md` for detailed checklist and templates.

---

## Source Authority and Credibility

All sources included in this repository are reputable industry research firms with established methodologies. However, users should understand:

**Strengths of survey-based research** (McKinsey, Gartner surveys):
- Large sample sizes
- Broad geographic coverage
- Longitudinal tracking
- Pattern identification

**Limitations of survey-based research:**
- Self-reported data (not independently verified)
- Perception vs. reality gap
- Response bias
- Attribution challenges

**Strengths of vendor assessments** (Gartner, Forrester):
- Detailed capability evaluation
- Competitive comparison
- Structured criteria
- Expert analyst judgment

**Limitations of vendor assessments:**
- Vendor self-reporting
- Limited to vendors who participate
- Criteria may not match all use cases
- Point-in-time snapshots

Users should:
- Consider multiple sources when available
- Understand methodological differences
- Apply appropriate skepticism
- Look for convergent findings across sources
- Note when sources conflict and why

---

## Maintenance

**This registry should be updated when:**
- New reports are added to the repository
- Source methodologies change significantly
- New sources are added
- Citation formats need refinement
- Cross-source comparison frameworks evolve

**Last Updated:** 2025-11-10

**Maintained By:** Repository contributors

**Questions:** Consult `.claude/AGENTS.md` for detailed attribution guidance or `.claude/ADD-NEW-SOURCE.md` for adding new sources.
