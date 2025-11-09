# Template: Adding a New Research Source

This template provides a step-by-step guide for adding new research report sources (such as Gartner, Forrester, IDC, or other industry analysts) to this repository.

---

## Prerequisites Checklist

Before adding a new source, ensure:

- [ ] The source is reputable and authoritative in the AI/technology research space
- [ ] You have legal right to include the reports (purchased, licensed, or publicly available)
- [ ] The source's methodology is documented and can be described
- [ ] The source provides value complementary to existing sources
- [ ] You have at least 2-3 reports from the source to analyze

---

## Step 1: Select Visual Marker

Choose an appropriate emoji marker for the source that is not already in use:

**Already Used:**
- 📊 McKinsey & Company
- 📈 Gartner (reserved)
- 🔬 Forrester (reserved)
- 📉 IDC (reserved)
- 🔍 EXTERNAL ANALYSIS
- 🔄 CROSS-SOURCE

**Available Options:**
- 📋 (report/clipboard)
- 📑 (bookmark tabs)
- 📐 (triangular ruler - for technical/analytical sources)
- 🔭 (telescope - for future-focused/prediction sources)
- 🧭 (compass - for strategic guidance sources)
- 📏 (ruler - for measurement/benchmarking sources)
- 🎯 (bullseye - for targeted/specialized sources)

**Selected Marker:** [ Your choice ]

---

## Step 2: Document Source Metadata

Complete this template and add to `.claude/SOURCES.md`:

```markdown
### [Marker] [Source Name]

**Status:** Active

**Description:** [1-2 sentence description of what this source provides and its focus area]

**Reports in Repository:**
- [Month Year]: "[Report Title]"
- [Month Year]: "[Report Title]"
- [Add all reports]

**Methodology:**
- [Primary research method: survey, case studies, vendor assessment, etc.]
- Sample sizes: [typical sample sizes if survey-based]
- Geographic coverage: [geographic scope]
- Respondents/focus: [who they survey or assess]
- [Key methodology details]
- Update frequency: [how often new reports published]

**Citation Format:**
- Full: `According to [Source Name]'s [Report Name] ([Year]), [finding] (Source: [specifics])`
- Short: `[Marker] [Source Name] [Year] reports that [finding]`
- When quoting: `As [Expert Name] stated in [Source Name]'s [Report], "[quote]"`

**Visual Marker:** [Marker]

**Key Characteristics:**
- [What makes this source unique]
- [What types of insights it provides]
- [Any notable biases or perspectives]
- [Methodology limitations to note]

**Location in Repository:**
- PDFs: `1-reports/[source-folder]/*.pdf`
- Text versions: `1-reports/[source-folder]/txts/*.txt`
- Analysis: `2-analysis/[source-folder]/` or `2-analysis/cross-source/`

**Official Website:** [URL]
```

---

## Step 3: Organize Reports in Directory Structure

Choose an organizational approach:

### Option A: Source-Specific Subfolder (Recommended for multiple sources)

```
1-reports/
├── mckinsey/
│   ├── *.pdf
│   └── txts/*.txt
├── [new-source]/
│   ├── *.pdf
│   └── txts/*.txt
└── sources-index.md
```

### Option B: Keep Current Structure (For now, add to existing)

```
1-reports/
├── *.pdf (all sources mixed)
├── txts/*.txt (all sources mixed)
└── source-labels-in-filenames
```

**Decision:** [ Your choice ]

**Actions:**
- [ ] Create necessary directories
- [ ] Move/organize PDF files
- [ ] Convert PDFs to TXT (see existing process)
- [ ] Update file naming to indicate source (if mixed structure)

---

## Step 4: Update `.claude/AGENTS.md`

Add source-specific guidance:

**Location:** After the "Managing Multiple Primary Sources" section

```markdown
#### Citing [Source Name]

[Source Name] uses [methodology description]. When citing [Source Name]:

**Standard citation:**
`[Marker] [Source Name]'s [Report Title] ([Year]) found that [finding] (Source: [Page/Exhibit reference])`

**When comparing to McKinsey:**
`🔄 CROSS-SOURCE: 📊 McKinsey reports X while [Marker] [Source Name] reports Y. The difference stems from [methodological difference explanation].`

**Key methodological differences from McKinsey:**
- [Difference 1: e.g., vendor-focused vs. organization-focused]
- [Difference 2: e.g., different sample populations]
- [Difference 3: e.g., qualitative vs. quantitative measures]
```

- [ ] Add citation guidance to AGENTS.md
- [ ] Document methodological differences from existing sources
- [ ] Provide example comparisons

---

## Step 5: Update Analysis Document Headers

Create extensible headers that list all sources:

```markdown
---
**SOURCE ATTRIBUTION:**

**Primary Sources:**
- 📊 McKinsey & Company: "State of AI" reports (2020-2025)
  - All McKinsey content cited with report names, dates, and exhibit references
- [Marker] [Source Name]: [Report series/type] ([Years])
  - All [Source] content cited with [source-specific reference format]

**External Analysis:**
- Marked with 🔍 EXTERNAL ANALYSIS
- Represents interpretive commentary, methodological comparisons, or hypothetical examples

**Cross-Source Analysis:**
- Marked with 🔄 CROSS-SOURCE
- Comparisons between sources with explicit notation of methodological differences
---
```

- [ ] Update `2-analysis/analysis.md` header
- [ ] Update `2-analysis/specific-examples-transformative-approach.md` header
- [ ] Update `2-analysis/methodology-critique-high-performers.md` header
- [ ] Update any other analysis documents

---

## Step 6: Update `readme.md`

Add new source to repository description:

**Update these sections:**

### Overview Section

```markdown
This repository contains analysis of industry research on AI adoption and transformation,
including reports from:
- 📊 McKinsey & Company (State of AI series, 2020-2025)
- [Marker] [Source Name] ([Report series], [Years])
```

### Sources Section (Add new entry)

```markdown
### [Marker] [Source Name]

[Brief description of reports analyzed]

**Reports:** [Number] reports covering [Years]

**Key themes:** [1-2 sentence summary]

See [sources.md](.claude/sources.md) for complete source metadata and citation guidelines.
```

- [ ] Update Overview section
- [ ] Add source to sources list
- [ ] Update repository structure diagram if needed
- [ ] Update file count and statistics

---

## Step 7: Create Initial Analysis

Start with a cross-source comparison document to validate the framework:

**Create:** `2-analysis/cross-source-[topic].md`

**Template:**

```markdown
# Cross-Source Analysis: [Topic]

---

**SOURCE ATTRIBUTION:**

This document compares findings across multiple research sources:
- 📊 McKinsey & Company
- [Marker] [Source Name]

All cross-source comparisons are marked with 🔄 CROSS-SOURCE and explain
methodological differences that may account for variance in findings.

---

## [Topic]: Findings Across Sources

### 📊 McKinsey's Findings

[Present McKinsey data with citations]

### [Marker] [Source Name]'s Findings

[Present new source data with citations]

### 🔄 CROSS-SOURCE: Comparison and Synthesis

**Where sources agree:**
- [Finding 1 with both citations]
- [Finding 2 with both citations]

**Where sources differ:**
- 📊 McKinsey: [Finding with citation]
- [Marker] [Source]: [Finding with citation]
- **Explanation:** [Methodological differences that explain variance]

### 🔍 EXTERNAL ANALYSIS: Implications

[Your synthesis and interpretation, clearly marked]
```

- [ ] Create first cross-source analysis document
- [ ] Validate citation format works correctly
- [ ] Ensure clear separation between sources and external analysis
- [ ] Test that visual markers render correctly

---

## Step 8: Test and Validate

Run through validation checklist:

- [ ] All reports accessible in correct directories
- [ ] TXT versions created for searchability
- [ ] Source entry complete in `.claude/SOURCES.md`
- [ ] AGENTS.md includes source-specific guidance
- [ ] Readme updated with new source
- [ ] At least one cross-source analysis document created
- [ ] Visual marker (emoji) renders correctly across platforms
- [ ] Citation format is consistent and clear
- [ ] Methodological differences documented
- [ ] No confusion between sources when reading documents

---

## Step 9: Create Source-Specific Analysis (Optional)

If the source provides unique insights, create source-specific analysis:

**Create:** `2-analysis/[source-name]-analysis.md`

Use same attribution header format as McKinsey analysis documents, adapted for new source.

- [ ] Create source-specific analysis document if needed
- [ ] Maintain same level of rigor as McKinsey analysis
- [ ] Include proper citations and exhibit references
- [ ] Mark external analysis appropriately

---

## Step 10: Update Cross-References

Ensure all documents reference new source appropriately:

- [ ] Check existing analysis documents for places where new source adds value
- [ ] Add cross-source comparisons where relevant
- [ ] Update `.claude/SOURCES.md` with "Last Updated" date
- [ ] Commit changes with clear commit message

**Example commit message:**
```
Add [Source Name] to repository with [N] reports ([Years])

- Documented source metadata in SOURCES.md
- Added [Marker] visual marker for [Source Name]
- Updated AGENTS.md with citation guidance
- Created cross-source comparison framework
- Updated readme and analysis document headers
```

---

## Maintenance After Addition

**When adding new reports from this source:**
- [ ] Add to `.claude/SOURCES.md` report list
- [ ] Maintain consistent file naming
- [ ] Extract to TXT for searchability
- [ ] Update any relevant analysis documents
- [ ] Create/update cross-source comparisons

**Periodically review:**
- [ ] Citation format consistency across documents
- [ ] Methodological descriptions remain accurate
- [ ] Cross-source comparisons remain valid
- [ ] Visual markers render correctly

---

## Common Pitfalls to Avoid

1. **Mixing sources without clear attribution** - Always mark which source provided which data
2. **Treating all sources as equivalent** - Document methodological differences explicitly
3. **Creating synthetic statistics** - Never average data from different sources
4. **Inconsistent citation formats** - Follow the format defined in SOURCES.md
5. **Forgetting to update AGENTS.md** - AI agents need source-specific guidance
6. **Skipping the test phase** - Create at least one cross-source document to validate framework

---

## Questions and Issues

If you encounter issues while adding a new source:

1. Review `.claude/AGENTS.md` for attribution principles
2. Check `.claude/SOURCES.md` for existing source examples
3. Examine existing McKinsey analysis documents as templates
4. Ensure methodological differences are clearly documented
5. Test that visual markers don't create confusion

---

## Template Version

**Version:** 1.0
**Created:** 2025-11-10
**Last Updated:** 2025-11-10

**Feedback:** If you identify improvements to this template, document them and update the version number.
