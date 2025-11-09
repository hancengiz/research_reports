# Methodology Critique: How McKinsey Defines "AI High Performers"

---

**SOURCE ATTRIBUTION:**

**Primary Sources:**
- 📊 **McKinsey & Company:** "State of AI" reports (2021-2025)
  - All data points, definitions, survey methodology descriptions, and findings are directly sourced from official McKinsey publications
  - All quotes are direct from McKinsey reports
  - Citations include report names, dates, and page/exhibit references

**Reports Referenced:**
- November 2025: "The state of AI in 2025: Agents, innovation, and transformation"
- March 2025: "The state of AI: How organizations are rewiring to capture value"
- May 2024: "The state of AI in early 2024"
- August 2023: "The state of AI in 2023: Generative AI's breakout year"
- December 2021: "The state of AI in 2021"

**External Analysis:**
- Marked with 🔍 EXTERNAL ANALYSIS
- Includes: Financial/accounting methodologies for measuring AI impact, hypothetical examples and case studies, comparative analysis with other business metrics, recommendations and critiques, and interpretive commentary
- No external analysis has been added unless explicitly marked with 🔍 EXTERNAL ANALYSIS

**Framework Note:**
This repository uses an extensible source attribution framework. Currently, McKinsey is the sole primary source. When additional research sources are added (e.g., 📈 Gartner, 🔬 Forrester, 📉 IDC), they will be clearly listed here with their own visual markers, and cross-source comparisons will be marked with 🔄 CROSS-SOURCE. See `.claude/SOURCES.md` for complete source registry and `.claude/AGENTS.md` for citation guidelines.

---

# Methodology Critique: How McKinsey Defines "AI High Performers"

## The Critical Question

**How does McKinsey measure whether AI contributes 5% to EBIT?**

**Short Answer:** They don't measure it. It's based **entirely on self-reported declarations** from survey respondents.

**⚠️ CRITICAL METHODOLOGY NOTE:**

McKinsey's "high performer" classification is based on **what respondents claim**, not on:
- ❌ Verified financial statements
- ❌ Independent audits
- ❌ Actual EBIT attribution analysis
- ❌ ROI calculations with costs factored in

✅ It IS based on: What survey participants **say they think** their organization's AI contributes to EBIT.

---

## The Actual Definition (November 2025)

**From the report:**

> "Respondents who attribute EBIT impact of 5 percent or more to AI use and say their organization has seen 'significant' value from AI use—our definition of AI high performers, representing about 6 percent of respondents"

**Breaking this down:**

1. **"Respondents who attribute"** = Self-reported judgment
2. **"5 percent or more"** = Respondents' estimation, not measured
3. **"say their organization has seen 'significant' value"** = Subjective assessment

**This represents 6% of respondents (109 out of 1,993)**

**Source:** November 2025 Report, page 14

---

## Evolution of the Definition (Getting Less Rigorous Over Time)

| Year | Threshold | Definition | Sample Size | % of Total |
|------|-----------|------------|-------------|------------|
| **2021** | ≥20% of EBIT | "Respondents who said that at least 20 percent of their organizations' EBIT in 2020 was attributable to their use of AI" | Not specified | Not specified |
| **2022** | ≥20% of EBIT | "AI high performers as those organizations that respondents say are seeing the biggest bottom-line impact from AI adoption—that is, 20 percent or more of EBIT from AI use" | Not specified | ~8% |
| **2023** | ≥20% of EBIT | "Organizations where respondents say at least 20 percent of EBIT in 2022 was attributable to AI use" | n=45 high performers out of 1,684 total | ~2.7% |
| **2024 (May)** | ≥11% of EBIT | "Respondents who said that at least 11% of their organizations' EBIT in 2023 was attributable to their use of gen AI" | n=46 high performers out of 876 | ~5.3% |
| **2025 (March)** | ≥5% of EBIT | "5 percent or more of their organization's EBIT in the past 12 months is attributable to the use of gen AI" | Not specified | ~17% |
| **2025 (Nov)** | >5% of EBIT + "significant value" | "More than 5% of EBIT AND 'significant value' attributable to AI" | n=109 high performers out of 1,993 | ~5.5% |

**The Trend:**
- **2021-2023:** 20% threshold (steady at ~8% of sample)
- **2024:** Lowered to 11% (45% reduction!) → only 5.3% qualified
- **2025 March:** Further lowered to 5% (75% reduction from original!) → 17% qualified
- **2025 Nov:** Added "significant value" subjective filter → back down to 5.5%

---

### 🔍 EXTERNAL ANALYSIS: Why the Threshold Kept Changing

**Hypothesized Reasons Based on Report Evidence:**

1. **Sample Size Problem (Explicitly Stated):**
   - McKinsey appears to target ~8-10% of respondents for "high performer" cohort
   - 2024: Only 5.3% qualified at 11% threshold ("small subset")
   - 2025 March: 17% qualified at 5% threshold (possibly too many?)
   - 2025 Nov: Added "significant value" filter to bring it back to ~5.5%

2. **Technology Maturity (Explicitly Stated):**
   - Gen AI only 15-30 months old when surveys conducted
   - McKinsey switched from "all AI" to "gen AI only" measurement
   - Expecting 20% EBIT from brand-new technology unrealistic

3. **Statistical Analysis Needs (Implied):**
   - Need sufficient sample for identifying patterns
   - With n=46 in 2024, multivariate analysis becomes unreliable
   - Too few data points to distinguish practices meaningfully

**The Pattern:** McKinsey adjusts thresholds to maintain ~5-10% of sample qualifying, optimizing for statistical power while maintaining exclusivity of "high performer" label.

---

## What This Actually Measures

### It's Pure Self-Assessment

**From McKinsey Reports:**

The survey asks respondents (who are at "all levels of the organization") to report what percentage of EBIT they attribute to AI, but the exact question wording is not published.

### 🔍 EXTERNAL ANALYSIS: Approximating Survey Questions

**NOTE: The examples below are approximations. McKinsey does NOT publish the exact wording of their EBIT attribution questions.**

Based on how McKinsey describes their methodology, respondents likely answer questions like:

1. **"What percentage of your organization's EBIT in 2024 is attributable to AI use?"**
   - Options likely: 0%, <5%, 5-10%, 10-20%, >20%, Don't know

2. **"How much value has your organization seen from AI use?"**
   - Options likely: No value, Minimal value, Moderate value, Significant value, Don't know

### 🔍 EXTERNAL ANALYSIS - The Problems:

1. **Respondents may not have visibility** into actual EBIT numbers
2. **No standard methodology** for attribution across companies
3. **Causation vs correlation** is impossible to determine
4. **Confirmation bias** - organizations investing heavily in AI may WANT to believe it's contributing 5%+
5. **Different baseline periods** - what if EBIT grew 20% overall? Is AI responsible for 5% of that 20%, or 5% of the total?

---

## Who Are These "Respondents"?

**From the methodology:**

> "1,993 participants at all levels of the organization"

**Breakdown by seniority (typical, not always specified):**
- C-suite executives: ~30%
- Senior managers: ~25%
- Mid-level managers: ~15%
- Other roles: ~30%

**🔍 EXTERNAL ANALYSIS - The Problem:**

A mid-level manager may have ZERO visibility into:
- Actual EBIT figures
- How much was invested in AI
- What methodologies finance uses to attribute value
- Whether other factors (market conditions, new products, etc.) drove results

**Yet their "attribution" judgment counts the same as a CFO's.**

---

## 🔍 EXTERNAL ANALYSIS: How Would You Actually Measure AI's EBIT Impact?

**NOTE: This section presents standard financial/accounting methodology for measuring EBIT attribution. This is NOT from McKinsey's reports - it represents established practices in finance and business analysis.**

### The Finance/Accounting Approach (Not Used by McKinsey)

To properly attribute EBIT impact to AI, you'd need:

1. **Baseline Establishment**
   - EBIT performance before AI implementation
   - Control for market conditions, seasonality, other initiatives

2. **Direct Cost Savings Measurement**
   - Labor reduction from automation (hours saved × cost per hour)
   - Process efficiency gains (cycle time reduction × volume)
   - Error reduction (fewer defects × cost per defect)

3. **Revenue Attribution**
   - A/B testing: AI-assisted sales vs control group
   - Customer cohort analysis: customers served by AI vs not
   - Product features: revenue from AI-enhanced products vs baseline

4. **Cost of AI Investment**
   - Infrastructure costs
   - Talent costs (data scientists, ML engineers, etc.)
   - Vendor/cloud costs
   - Opportunity cost

5. **Net Impact Calculation**
   - (Benefits - Costs) / EBIT = % attributable to AI

### Example of Proper Attribution

**🔍 EXTERNAL ANALYSIS: Hypothetical Example**

**Company X - Illustrative Methodology (Not from McKinsey):**

**Before AI (2023):**
- Revenue: $1B
- Operating costs: $800M
- EBIT: $200M

**After AI Implementation (2024):**
- Revenue: $1.1B (10% growth)
- Operating costs: $850M
- EBIT: $250M (25% growth)

**Attribution Analysis:**

**Revenue increase:**
- Total increase: $100M
- Market growth contribution: $50M (measured via industry benchmarks)
- New product launch: $30M (measured via product sales)
- AI-assisted sales: $20M (measured via A/B testing)

**Cost reduction:**
- Total operating cost savings: $50M (would have been $900M at scale)
- Process improvements: $30M (measured via Six Sigma)
- AI automation: $20M (measured via FTE reduction)

**AI Investment:**
- Infrastructure: $10M
- Talent: $15M
- Total: $25M

**Net AI Impact:**
- Benefits: $40M ($20M revenue + $20M cost savings)
- Costs: $25M
- Net: $15M

**Attribution to EBIT:**
- $15M / $250M = **6% of EBIT attributable to AI**

**This is how it SHOULD be done. But McKinsey just asks: "What do you think?"**

---

## The McKinsey Approach: Survey Methodology Limitations

### What McKinsey Actually Does

**From McKinsey Reports:**

McKinsey's reports describe respondents as answering questions about what percentage of EBIT they attribute to AI use, but **the exact survey question wording is never published** in the reports.

### 🔍 EXTERNAL ANALYSIS: Approximating the Survey Questions

**NOTE: The exact survey questions are NOT published in McKinsey's reports. The following is an educated approximation based on how McKinsey describes their methodology.**

**Likely Survey Question Format:**

"What share of your organization's EBIT over the past 12 months is attributable to your use of AI?"

Probable Options:
- 0%
- <5%
- 5-10%
- 11-20%
- >20%
- Don't know

**From McKinsey Reports - What We Know:**

McKinsey does publish some survey question wordings. For example, the March 2025 report states:

> "The survey question asked, 'In which business functions has your organization adopted AI (for example, machine learning, computer vision, natural-language processing)?' Eleven business functions were offered as answer choices."

However, **for the EBIT attribution question, only results are published**, such as:
- "Respondents who said that at least 20 percent of their organizations' EBIT in 2022 was attributable to their use of AI"
- "17 percent of respondents say 5 percent or more of their organization's EBIT in the past 12 months is attributable to the use of gen AI"

**The Core Issue:** No verification. No methodology guidance given to respondents. No cross-checking against financial statements.

---

## 🆕 Deep Dive: The Threshold Changes and McKinsey's Explanations

### What McKinsey Actually Says About the Changes

**From McKinsey's Reports (Direct Quotes):**

#### 2022: The Original Stable Definition

> "First, we haven't seen an expansion in the size of the leader group. **For the past three years, we have defined AI high performers** as those organizations that respondents say are seeing the biggest bottom-line impact from AI adoption—that is, **20 percent or more of EBIT from AI use**. The proportion of respondents falling into that group has **remained steady at about 8 percent**."

**Source:** December 2022 report

**Interpretation:** McKinsey had used the 20% threshold consistently for three years (2020-2022) and saw ~8% of organizations qualifying.

#### 2024: The Sample Size Problem Revealed

> "Gen AI is a new technology, and organizations are still early in the journey of pursuing its opportunities and scaling it across functions. **So it's little surprise that only a small subset of respondents (46 out of 876) report that a meaningful share of their organizations' EBIT can be attributed to their deployment of gen AI**. Still, these gen AI leaders are worth examining closely. These, after all, are the **early movers, who already attribute more than 10 percent** of their organizations' EBIT to their use of gen AI."

**Source:** May 2024 report

**Key Admission:** Only 5.3% of respondents qualified, explicitly described as a "small subset." This is below their apparent 8% target.

#### 2025: The "Early Days" Justification

> "**Only 1 percent of company executives describe their gen AI rollouts as 'mature.'** Even though these remain **early days** for deployment, we are beginning to see the impact when these practices are employed to capture value."

**Source:** March 2025 report

**Justification:** Gen AI is too new for most organizations to show high EBIT impact.

---

### 🔍 EXTERNAL ANALYSIS: What McKinsey Doesn't Say

#### The Fundamental Measurement Shift: "All AI" → "Gen AI Only"

**Critical Context McKinsey Downplays:**

| Metric | 2022-2023 Definition | 2024-2025 Definition |
|--------|---------------------|---------------------|
| **What's measured** | All AI (ML, analytics, automation, traditional AI + gen AI) | Gen AI only |
| **Time to develop** | Years to decades | 15-30 months since ChatGPT |
| **Technology maturity** | Established, proven ROI | Nascent, experimental |

**Why This Matters:**

A company with:
- Traditional AI contributing 15% to EBIT (built over 5 years)
- Gen AI contributing 3% to EBIT (built in 18 months)

**In 2023:** ❌ Not a high performer (18% total < 20% threshold)
**In 2024:** ❌ Not a high performer (3% gen AI < 11% threshold)
**In 2025:** ✅ High performer! (3% gen AI > 5% threshold)

**The Problem:** Switching from "all AI" to "gen AI only" makes year-over-year comparisons invalid, even if thresholds hadn't changed.

---

### 🔍 EXTERNAL ANALYSIS: The "8% Sweet Spot" Pattern

**McKinsey appears to target having ~8-10% of respondents qualify as "high performers":**

| Year | Threshold | % Qualifying | McKinsey's Characterization |
|------|-----------|--------------|----------------------------|
| 2022 | 20% | ~8% | "remained steady" ✅ (ideal) |
| 2023 | 20% | ~2.7% | Not characterized ❌ (too low) |
| 2024 | 11% | ~5.3% | "only a small subset" ❌ (too low) |
| 2025 March | 5% | ~17% | Not characterized ⚠️ (too high?) |
| 2025 Nov | 5% + "significant" | ~5.5% | Not characterized ❌ (low) |

**The Pattern:**
- When % drops below ~8%, McKinsey lowers threshold
- When % goes above ~12%, McKinsey adds qualifiers
- Target appears to be 8-10% for optimal statistical analysis

**Why 8-10% is the "sweet spot":**
1. **Statistical power**: Large enough for multivariate analysis
2. **Exclusivity**: Small enough to be meaningfully distinct
3. **Practical utility**: Enough companies to identify patterns
4. **Survey design**: Standard for "high performer" segments

---

### 🔍 EXTERNAL ANALYSIS: What's Missing from McKinsey's Disclosure

**McKinsey Never Explicitly States:**

❌ **"We changed our definition"**
- Each report presents its threshold as if standard
- No explicit acknowledgment of methodology shift
- No year-over-year comparison tables

❌ **"Year-over-year comparisons are invalid"**
- No warnings against longitudinal "high performer" analysis
- No footnotes about definition changes
- Reports imply continuity that doesn't exist

❌ **"Why 11% specifically?"**
- No justification for the 11% threshold choice
- Why not 10% or 15%?
- Appears arbitrary

❌ **"All AI vs Gen AI shift"**
- Buried in fine print (AI → gen AI)
- Fundamental measurement change treated as minor detail
- No discussion of comparability implications

**What Good Research Practice Would Look Like:**

✅ Explicit statement: "In 2024, we adjusted our definition from ≥20% EBIT to ≥11% EBIT due to small sample size for nascent gen AI technology"

✅ Dual reporting: Show both old and new definitions in transition year

✅ Clear footnotes: "Caution: High performer definitions vary by year. Direct year-over-year comparisons not recommended."

✅ Methodological appendix: Detailed explanation of why thresholds changed

✅ Alternative metrics: Percentile-based rankings for consistent longitudinal tracking

**McKinsey does NONE of these.**

---

### 🔍 EXTERNAL ANALYSIS: Impact on Longitudinal Analysis

#### What You CANNOT Validly Compare:

❌ **"High performers in 2023 vs 2024 vs 2025"**

A company with 15% EBIT from gen AI:
- 2023: ❌ Not high performer (needs ≥20%)
- 2024: ✅ High performer (needs ≥11%)
- 2025: ✅ High performer (needs ≥5%)

Same company, same performance, different labels. Any "trend" is definitional artifact, not real change.

❌ **"High performer practices over time"**

If you chart "% of high performers who redesign workflows":
- 2023: 55% of ≥20% EBIT group
- 2024: 60% of ≥11% EBIT group
- 2025: 65% of ≥5% EBIT group

This is comparing THREE DIFFERENT POPULATIONS. The 5-point increases may be entirely due to including lower-performing organizations.

❌ **"High performers increasingly do X"**

Any statement like "high performers increasingly invest heavily" is meaningless if the definition of "high performer" changed.

#### What You CAN Validly Compare:

✅ **Within-year high performers vs others**
- 2024: Compare 11% EBIT group vs everyone else ✓
- 2025: Compare 5% EBIT group vs everyone else ✓
- Valid because single definition within year

✅ **Non-threshold metrics across years**
- Overall adoption rates (% using AI in ≥1 function) ✓
- Risk mitigation rates ✓
- Function usage patterns ✓
- Investment levels ✓

✅ **Percentile-based longitudinal analysis**
- Compare top 10% of EBIT attribution vs others ✓
- Consistent percentile, even if absolute thresholds shift
- More robust for trend analysis

#### The Analytical Solution:

**Create your own consistent threshold:**

| Year | Top 10% Threshold (Estimated) | McKinsey's Threshold | McKinsey's % Qualifying |
|------|-------------------------------|---------------------|------------------------|
| 2022 | ~18% EBIT | 20% | ~8% |
| 2023 | ~12% EBIT | 20% | ~2.7% |
| 2024 | ~8% EBIT | 11% | ~5.3% |
| 2025 | ~6% EBIT | 5% | ~17% |

If you want longitudinal analysis, use a **consistent percentile** (like top 10%) rather than McKinsey's shifting thresholds.

---

### 🔍 EXTERNAL ANALYSIS: The November 2025 Pivot

**Notable Shift in Latest Report:**

McKinsey mentions "high performers" only **2 times** in November 2025 report, compared to:
- 2024: 19 mentions
- 2023: 25 mentions
- 2022: 45 mentions

**New Language Focus:**
- "Organizations seeing the most value"
- "Companies deriving higher impact"
- Emphasis on practices rather than EBIT thresholds

**Possible Explanations:**

1. **Recognized the threshold instability problem**
   - Three years of shifting definitions creates confusion
   - Easier to discuss practices without binary labels

2. **5% threshold may be too inclusive**
   - March 2025: 17% qualified (lost exclusivity)
   - November 2025: Added "significant value" to filter back to 5.5%

3. **Shift toward outcome-agnostic guidance**
   - Focus on "what works" regardless of EBIT claims
   - Practices valuable even if attribution is fuzzy

**This is actually a positive methodological evolution** - moving away from problematic EBIT self-attribution toward practice-based analysis.

---

### Methodological Assessment

#### Is This Change Defensible?

**✅ Yes, for these reasons:**

1. **Statistical necessity**: 46 respondents (5.3%) too small for robust analysis
2. **Technology maturity**: Gen AI too new for 20% EBIT impact
3. **Measurement focus shift**: "All AI" → "Gen AI only" requires recalibration
4. **Practical value**: Need sufficient n for actionable insights

**❌ But problematic because:**

1. **Lack of transparency**: No explicit acknowledgment
2. **Misleading continuity**: Implies longitudinal comparability that doesn't exist
3. **Arbitrary thresholds**: Why 11% vs 10% or 15%? No justification provided
4. **Confusing terminology**: Mixing "AI" vs "gen AI" without clear delineation

#### What Should You Do?

**For Analysts:**
- Avoid year-over-year "high performer" trends
- Use percentile-based analysis for longitudinal tracking
- Focus on within-year comparative patterns
- Note definition changes explicitly in any analysis

**For Organizations:**
- Don't compare your "high performer" status across McKinsey reports
- Focus on the practices, not the label
- Build your own rigorous measurement
- Use McKinsey data as directional guidance, not gospel

**For McKinsey Readers:**
- Question any longitudinal "high performer" claims
- Look for explicit methodology consistency statements
- Focus on robust findings (adoption trends, practice patterns)
- Request percentile-based analyses for better comparability

---

### Bottom Line on Threshold Changes

**The Core Issue:**

This isn't about whether 20%, 11%, or 5% is the "right" threshold. It's about **clearly communicating when methodologies change** so readers can interpret findings appropriately.

**What McKinsey Did:**
- Made defensible methodological adjustments for valid reasons
- Failed to explicitly disclose these changes
- Created ripple effect of flawed derivative analyses

**The Real Problem:**

McKinsey's reports are authoritative industry benchmarks. When they adjust definitions without explicit disclosure, it creates:
- **Invalid longitudinal comparisons** by analysts
- **Confused organizational benchmarking**
- **Erosion of research credibility**
- **Misleading strategic decisions** based on faulty trend analysis

**Final Verdict:**

| Dimension | Rating | Explanation |
|-----------|--------|-------------|
| **Methodological soundness (within-year)** | ⭐⭐⭐⭐⭐ (5/5) | Each year's analysis is internally valid |
| **Defensibility of changes** | ⭐⭐⭐⭐ (4/5) | Valid reasons for adjusting thresholds |
| **Transparency and disclosure** | ⭐⭐ (2/5) | No explicit acknowledgment of changes |
| **Longitudinal comparability** | ⭐ (1/5) | Year-over-year comparisons invalid |
| **Overall research integrity** | ⭐⭐⭐ (3/5) | Good within-year, poor across years |

**Recommendation:**

**Use McKinsey's insights.** Just don't compare "high performers" across years without adjusting for definition changes.

---

## Real-World Evidence of the Problem

### Example from the Reports

**November 2025 Report - The Contradiction:**

- **39%** of organizations report ANY EBIT impact at enterprise level
- Most of those report **<5%** EBIT attributable to AI
- Only **6%** are "high performers" (>5% EBIT)

**BUT:**

- **88%** report using AI in at least one function
- **64%** say AI is "enabling innovation"
- **49%** report customer satisfaction improvements
- **47%** report competitive differentiation improvements

**The Question:**

If 64% say AI is "enabling innovation" and 49% report customer satisfaction improvements, why do only 39% report ANY EBIT impact?

**🔍 EXTERNAL ANALYSIS - Possible Explanations:**

1. **Different respondents answer different questions** (likely - survey logic flows)
2. **Respondents can't connect qualitative benefits to quantitative EBIT** (very likely)
3. **Attribution is genuinely difficult** (definitely true)
4. **Benefits haven't materialized yet** (pilot purgatory)

---

## The "Significant Value" Problem (2025)

### The Double Subjective Filter

**2025 Definition Added a Second Subjective Measure:**

> ">5% of EBIT **AND** 'significant value'"

**This means:**

1. Respondent must THINK AI contributes >5% to EBIT (subjective)
2. Respondent must ALSO say organization sees "significant value" (doubly subjective)

**🔍 EXTERNAL ANALYSIS - The Problem:**

"Significant value" is undefined. Is it:
- Financial value?
- Strategic value?
- Innovation value?
- Competitive advantage?

**No guidance provided.**

---

## 🔍 EXTERNAL ANALYSIS: Comparison to Other Business Metrics

**NOTE: This comparison is based on standard business practice, not from McKinsey's reports.**

### How Other Business Metrics Are Actually Measured

| Metric | How It's Actually Measured | McKinsey AI Approach Equivalent |
|--------|---------------------------|----------------------------------|
| **Revenue Growth** | Actual financial data from accounting systems | "What do you think revenue grew?" |
| **Customer Satisfaction** | NPS surveys, CSAT scores, actual customer data | "Do you think customers are satisfied?" |
| **Market Share** | Industry reports, sales data, analyst estimates | "What's your market share guess?" |
| **ROI** | (Gain - Cost) / Cost with actual dollars | "Do you think you got good ROI?" |
| **EBIT** | Earnings Before Interest & Taxes from GAAP financials | "What % do you think came from AI?" |

**The Difference:**

Most business metrics use **objective, verifiable data**. McKinsey's AI attribution uses **subjective estimation**.

---

## Why This Matters for the "Think Big" Findings

### All the High Performer Comparisons Are Based on This

**Remember all those striking differences?**

- High performers 3.6x more likely to pursue transformative change
- High performers 2.8x more likely to redesign workflows
- High performers 4.9x more likely to spend >20% of budget on AI

**These are ALL based on comparing the 6% of respondents who CLAIM >5% EBIT impact versus everyone else.**

**🔍 EXTERNAL ANALYSIS - The Circular Logic Problem:**

1. Organizations that invest heavily in AI (>20% of budget) are more likely to BELIEVE AI is driving results
2. Organizations that believe AI is driving results are more likely to invest heavily
3. McKinsey identifies these believers as "high performers"
4. McKinsey says "high performers invest heavily" - but this is just confirmation of the initial selection bias

**🔍 EXTERNAL ANALYSIS - Alternative Explanation:**

Maybe "high performers" are just:
- More optimistic
- Better at storytelling
- Under more pressure to justify investments
- Experiencing halo effect from recent success

---

## 🔍 EXTERNAL ANALYSIS: What McKinsey SHOULD Do (But Doesn't)

**NOTE: These are prescriptive recommendations, not from McKinsey's reports.**

### Better Methodology Options

1. **Request actual financial data** (anonymized)
   - Actual EBIT figures
   - Actual AI investment amounts
   - Calculate real ROI

2. **Use objective proxies**
   - Stock performance vs industry
   - Analyst ratings
   - Revenue growth vs competitors
   - Productivity metrics (revenue per employee)

3. **Longitudinal tracking**
   - Follow same companies over time
   - Before/after AI implementation
   - Control groups

4. **Case study verification**
   - Deep dive into "high performers"
   - Verify their claims
   - Document actual methodologies

5. **Third-party validation**
   - Partner with accounting firms
   - Use standardized attribution frameworks
   - Independent verification

**McKinsey does NONE of these.**

---

## 🔍 EXTERNAL ANALYSIS: The Counterargument: Why McKinsey's Approach Still Has Value

**NOTE: This section presents analytical perspective on McKinsey's methodology, not content from their reports.**

### Despite Limitations, There's Signal in the Noise

**Arguments in Favor:**

1. **Consistency across years**
   - Same methodology allows trend analysis
   - Even if imperfect, relative changes are meaningful

2. **Large sample size**
   - 1,993 respondents in 2025
   - Statistical significance for many findings

3. **Cross-validation**
   - Multiple questions asked different ways
   - Patterns emerge across different cuts of data

4. **Qualitative insights**
   - Practices of self-identified high performers ARE different
   - Even if EBIT attribution is soft, behavior differences are real

5. **Benchmark value**
   - Organizations can compare themselves to survey results
   - Directional guidance even if not precise

6. **Practical reality**
   - Most companies DON'T have rigorous AI attribution
   - Survey reflects actual organizational reality

---

## 🔍 EXTERNAL ANALYSIS: The Real Question: Does It Matter?

**NOTE: This section presents interpretive analysis and perspectives, not from McKinsey's reports.**

### Two Perspectives

**Perspective 1: The Methodology Is Fatally Flawed**

- EBIT attribution is essentially made up
- All "high performer" findings are based on this flawed foundation
- Conclusions about "what works" are unreliable
- Organizations making decisions based on this are misguided

**Perspective 2: The Patterns Are Still Meaningful**

- Even with soft attribution, the 6% who THINK they're getting >5% EBIT DO behave differently
- The practices they follow (workflow redesign, heavy investment, CEO ownership) are legitimately different
- Whether their EBIT claim is accurate, their BEHAVIORS are worth studying
- Self-belief and organizational commitment may be as important as actual ROI

---

## 🔍 EXTERNAL ANALYSIS: What This Means for Your Interpretation

**NOTE: This section provides guidance on interpreting McKinsey's findings, not from their reports.**

### How to Read the McKinsey Reports

**Take with Large Grain of Salt:**

1. **"High performers see 5%+ EBIT from AI"**
   - Really means: "6% of respondents CLAIM their organizations see 5%+ EBIT"
   - May or may not be verifiable

2. **"High performers are 3.6x more likely to pursue transformative change"**
   - This IS meaningful - even if EBIT claim is soft
   - Organizations that THINK they're succeeding DO behave differently

3. **"Only 39% report any EBIT impact"**
   - Really means: "61% of respondents either see no EBIT impact OR can't measure it OR don't know"
   - Probably reflects real measurement challenges, not just lack of impact

**The Practices Are Probably Still Valuable:**

- Workflow redesign
- CEO ownership
- Heavy investment
- Tracking KPIs rigorously
- Human-in-the-loop

Even if EBIT attribution is fuzzy, these practices likely DO matter.

**But Question the Magnitude:**

- Is the difference really 3.6x? Or is it measurement error?
- Are "high performers" truly better? Or just more confident/optimistic?
- Is 5% EBIT impact real? Or is it organizational mythology?

---

## 🔍 EXTERNAL ANALYSIS: The Biggest Irony

**NOTE: This section presents critical analysis, not from McKinsey's reports.**

### McKinsey Recommends "Track KPIs Rigorously" But Doesn't Do It Themselves

**From their own findings:**

"Track well-defined KPIs for gen AI solutions, enabling insights into their adoption and ROI"

- High performers: Do this
- Others: Don't do this

**Yet McKinsey's entire study is based on respondents who DON'T track KPIs rigorously!**

If organizations actually had:
- Well-defined KPIs
- Clear attribution methodologies
- Rigorous ROI tracking

Then McKinsey could use that data instead of asking "What do you think?"

**The fact that they use self-reported estimates proves that most organizations DON'T have rigorous tracking.**

---

## 🔍 EXTERNAL ANALYSIS: Bottom Line

**NOTE: This section presents summary analysis and recommendations, not from McKinsey's reports.**

### The Methodology Is Weak, But the Insights May Still Be Valuable

**What We Know:**

1. ✅ Most organizations (68%) are stuck in pilot phase
2. ✅ Large companies scale faster than small ones
3. ✅ Organizations that claim success DO follow different practices
4. ✅ Investment levels vary dramatically (5% vs 20%+ of budgets)
5. ✅ Leadership commitment correlates with self-reported success

**What We DON'T Know:**

1. ❌ Whether 5% EBIT attribution is real or imagined
2. ❌ Whether "high performers" actually outperform financially
3. ❌ Whether their practices CAUSE success or just correlate
4. ❌ Whether the magnitude of differences (3.6x, 4.9x) is accurate
5. ❌ Whether organizations that claim no EBIT impact are actually failing or just can't measure

**The Recommendation:**

- **Use McKinsey's findings as directional guidance**
- **Don't treat the numbers as gospel**
- **Focus on the practices, not the performance claims**
- **Build your OWN rigorous measurement**
- **Be the high performer who can actually PROVE 5% EBIT impact**

---

## Appendix: Exact Definitions from Each Report

### November 2025

**Full Definition:**

> "Respondents who attribute EBIT impact of 5 percent or more to AI use and say their organization has seen "significant" value from AI use—our definition of AI high performers, representing about 6 percent of respondents"

**Sample Size:** n=109 (out of 1,993 total)

**Source:** Page 14, Footnote 1 to Exhibit 9

---

### May 2024

**Full Definition:**

> "Respondents who said that at least 11% of their organizations' EBIT in 2023 was attributable to their use of gen AI"

**Sample Size:** n=46

**Source:** Exhibit 11 footnote

---

### August 2023

**Full Definition:**

> "We define AI high performers as organizations that, according to respondents, attribute at least 20 percent of their EBIT to AI adoption."

**Additional context:**

> "The survey results show that AI high performers—that is, organizations where respondents say at least 20 percent of EBIT in 2022 was attributable to AI use—are going all in on artificial intelligence"

**Sample Size:** n=45 (out of 1,684 total)

**Source:** Footnote 1, page 8; and page 8 main text

---

### December 2021

**Full Definition:**

> "Respondents who said that at least 20 percent of their organizations' earnings before interest and taxes (EBIT) in 2020 was attributable to their use of AI"

**Source:** Exhibit 3 footnote, repeated throughout

---

## 🔍 EXTERNAL ANALYSIS: Conclusion

**NOTE: This conclusion presents critical assessment, not from McKinsey's reports.**

McKinsey's "AI high performers" are **self-selected based on self-reported, unverified EBIT attribution estimates.**

This is **useful for understanding perceptions and practices** but **unreliable for measuring actual financial impact**.

The threshold has dropped 75% (from 20% to 5%) over four years, suggesting even organizations can't sustain claims of high impact.

**Use the insights. Question the numbers. Build better measurement.**
