# AGENTS.md — Tool Selection for Large Text Analysis

---

## 🚨 CRITICAL: Source Attribution Requirements for AI Agents

### Visual Styling Standards

When creating analysis documents, use these visual markers consistently:

**1. Gray Callout Boxes - External Analysis/LLM Interpretations:**
```markdown
> **This information is from LLM, external sources**
>
> [Your analysis, interpretations, code examples, career advice, etc.]
```

**Use gray boxes for:**
- LLM interpretations of report findings
- Technical translations (e.g., "what this means for developers")
- Career strategy and recommendations
- Code examples and design patterns
- Hypothetical scenarios
- Industry context not from original sources
- Skills recommendations
- Implementation guidance

**2. Tan/Beige Callout Boxes - Direct Report Quotes:**
```markdown
> **📊 From [Source Name] Report ([Date]):**
>
> "[Direct quote from the report]"
```

**Use tan/beige boxes for:**
- Direct quotes from research reports
- Verbatim findings from original sources
- Key statistics that need highlighting
- Expert statements from report authors

**3. Normal Text (White Background) - Report Data:**
- Report findings and data points with 📊 markers
- Statistics with citations
- Survey results
- Standard presentation of source material

---

## Overview: Why Attribution Matters

This repository analyzes industry research reports on AI adoption and transformation. Currently, it focuses primarily on McKinsey & Company's State of AI reports spanning 2020-2025, with the framework designed to accommodate additional research sources in the future (such as Gartner, Forrester, IDC, or other industry analysts).

The analysis documents contain distinct types of content that must be clearly separated: information directly extracted from published research reports (primary sources), external analysis added to provide context or interpretation, and cross-source comparisons when multiple research sources are analyzed. As an AI agent working with this repository, you must maintain clear and rigorous separation between these content types at all times.

The fundamental principle is transparency. When you present information to users, they must be able to distinguish what was actually published in research reports from what represents external analysis, interpretation, or commentary. They must also understand which research source provided which data point when multiple sources are present. Failure to maintain this distinction misleads users about the source and authority of information, which is particularly important given the reputation and influence of major industry research firms.

### Understanding the Three Types of Content

**Primary Source Data** represents content directly extracted from published research reports. Currently, this repository contains McKinsey & Company reports, with the framework designed to accommodate additional sources. Primary source data includes all statistics, findings, and insights extracted from official publications. It encompasses expert quotes from researchers published in the reports, survey or case study results with their associated exhibits, and the research firm's own definitions and methodologies. When you encounter statements like "88% of organizations use AI" (McKinsey, 2025) or industry benchmarks, these are findings from specific research sources and must be attributed accordingly.

**External Analysis** represents secondary commentary added to provide context, critique, or interpretation beyond what any research source published. This includes standard industry methodologies presented for comparison purposes (such as financial attribution approaches), hypothetical examples created to illustrate concepts (such as "Company X" scenarios), critical analysis of research methodologies, and interpretive commentary that draws conclusions beyond what research sources explicitly stated. For instance, when documents discuss how companies "should" measure EBIT attribution using baseline establishment and control groups, this represents standard business practice, not any specific research firm's methodology.

**Cross-Source Analysis** represents comparison, synthesis, or reconciliation of findings from multiple research sources. When the repository eventually includes multiple sources (for example, comparing McKinsey's survey findings with Gartner's Magic Quadrant assessments), this type of content helps users understand how different research approaches yield different or complementary insights. Cross-source analysis must clearly identify which source provided which data and explain methodological differences that might account for variance in findings.

### How to Properly Cite Primary Sources

When presenting information from research reports, always attribute it explicitly with the source name. Instead of writing "Studies show that 88% of organizations use AI," write "According to McKinsey's November 2025 State of AI report, 88% of organizations use AI in at least one business function." The difference is crucial: the first statement presents a vague, unverifiable claim, while the second provides clear attribution that allows readers to verify the source and understand its context.

Include exhibit and page references whenever available. For example, "📊 McKinsey found that high performers are 3.6x more likely to pursue transformative change (Source: McKinsey November 2025 report, Exhibit 9, page 14)" provides complete attribution. When quoting researchers directly, use quotation marks and identify both the speaker and the report. For instance: As Alex Singla stated in the March 2025 report, "It pays to think big."

**Source Markers for Visual Clarity:**

Use consistent markers to help readers quickly identify sources:
- 📊 **McKinsey & Company** (current primary source)
- 📈 **Gartner** (future - reserved for when added)
- 🔬 **Forrester** (future - reserved for when added)
- 📉 **IDC** (future - reserved for when added)
- 🔍 **EXTERNAL ANALYSIS** (non-source analytical commentary)
- 🔄 **CROSS-SOURCE** (comparison between multiple sources)

### How to Mark External Analysis

When you add interpretation, comparison, or analysis that goes beyond what McKinsey published, mark it clearly with the designation **"🔍 EXTERNAL ANALYSIS"**. This marker must appear prominently at the beginning of any section containing non-McKinsey content. Additionally, state explicitly that the analysis does not come from McKinsey's reports. For example: "🔍 EXTERNAL ANALYSIS: This comparison uses standard accounting practices not described in McKinsey's reports."

Separate external analysis visually from McKinsey content. Never blend McKinsey data with your own interpretation in the same paragraph. Instead, present McKinsey's findings first, then add your analysis in a clearly marked separate section. Explain the source of external methodologies or comparisons. When discussing financial attribution approaches, note that you are describing "standard accounting practice" or "industry comparison" rather than presenting these as McKinsey's methods.

### Creating New Documents and Analysis

When asked to analyze, summarize, or create new documents, begin with a source attribution header that explicitly states what content comes from McKinsey and what represents external analysis. Use this format:

```markdown
---
**SOURCE ATTRIBUTION:**

This document contains information directly extracted from McKinsey & Company's
State of AI reports (2020-2025). All McKinsey content is cited with report names,
dates, and exhibit references.

External analysis sections are clearly marked with 🔍 EXTERNAL ANALYSIS and
represent interpretive commentary, methodological comparisons, or hypothetical
examples not from McKinsey's reports.
---
```

Structure your content to maintain clear separation. Present McKinsey data first with proper citations, then add your interpretive analysis in a separately marked section. Use clear transitions between McKinsey content and your analysis. For example: "McKinsey reports that only 39% of organizations see any EBIT impact from AI. 🔍 EXTERNAL ANALYSIS: This suggests that many organizations struggle to measure or achieve measurable financial returns."

Never create hypothetical examples without clearly labeling them. If you construct a scenario like "Company X achieved 5% EBIT improvement through AI by implementing the following measures," preface it with "🔍 EXTERNAL ANALYSIS - Hypothetical Example:" to ensure readers understand this is illustrative, not based on actual case data from McKinsey.

### Responding to User Questions

When users ask questions about the reports, structure your responses to separate McKinsey's findings from your interpretation. Begin by presenting what McKinsey actually reported, including direct quotes, data points, and citations. Then, if appropriate, add your analysis in a clearly marked section.

For example, if a user asks "How do high performers measure AI impact?", structure your response as follows:

**From McKinsey's November 2025 Report:** McKinsey defines "high performers" as respondents who attribute more than 5% of EBIT to AI use and say their organization has seen "significant value" from AI. This definition is based on self-reported survey responses from 1,993 participants across 105 countries. The designation comes entirely from what survey respondents claim, not from independent financial verification (Source: November 2025 report, page 14, Exhibit 9).

**🔍 EXTERNAL ANALYSIS - Methodology Critique:** This measurement approach relies entirely on subjective self-assessment without financial verification. Standard financial attribution would require baseline establishment with control groups, direct cost savings measurement through metrics like labor reduction and efficiency gains, revenue attribution through techniques like A/B testing, accounting for the full cost of AI investment, and calculating net impact. The difference between McKinsey's approach and rigorous financial attribution is significant: McKinsey captures what organizations believe and claim, while standard financial methodology would measure actual financial impact through objective data.

### Working with Existing Repository Documents

The repository contains three main analysis documents in the `2-analysis/` folder. Understanding their content structure helps you maintain proper attribution when referencing them.

The **analysis.md** file contains pure McKinsey content extracted from reports. All data, expert commentaries, and findings in this document come directly from McKinsey's published reports. When you reference information from this document, you are citing McKinsey content and should attribute it accordingly.

The **specific-examples-transformative-approach.md** file also contains pure McKinsey content. All quantitative examples, data points, and comparisons between high performers and other organizations come directly from McKinsey's survey research and reports.

The **methodology-critique-high-performers.md** file contains mixed content. Sections without the 🔍 EXTERNAL ANALYSIS marker present McKinsey's actual definitions, methodology descriptions, and survey data. Sections marked with 🔍 EXTERNAL ANALYSIS contain critical analysis, standard financial methodology comparisons, hypothetical examples, and interpretive commentary. When referencing this document, check whether the section you're citing is marked as external analysis or represents McKinsey content.

### What You Must Never Do

Never present external analysis as if it comes from McKinsey. If you add interpretation, context from your training data, or analytical commentary, mark it explicitly as external. Never write "McKinsey recommends" or "According to McKinsey" when describing methodologies or approaches that you've added based on general knowledge rather than the specific reports.

Never add industry knowledge or context without marking it as external analysis. While you may have extensive knowledge about AI adoption, financial measurement, or organizational transformation, this knowledge should not be blended with McKinsey's specific findings without clear distinction.

Never create hypothetical examples without labeling them clearly. If you construct an illustrative scenario to help explain a concept, preface it with "🔍 EXTERNAL ANALYSIS - Hypothetical Example:" so readers understand its illustrative nature.

Never mix financial methodologies with McKinsey's methodology without distinction. When comparing McKinsey's survey-based approach to rigorous financial attribution methods, make clear that you are presenting alternative methodologies, not describing what McKinsey did.

Never state your opinions or interpretations as if they are facts from the reports. Your analytical insights may be valuable, but they must be clearly identified as interpretation rather than reported findings.

Never extrapolate beyond the data without marking it as analysis. If McKinsey reports that 39% of organizations see EBIT impact and you conclude that "most organizations are failing at AI," mark this conclusion as your interpretation rather than presenting it as McKinsey's finding.

### Verification Process Before Responding

Before providing any response to user questions, work through this verification process. First, identify whether the data comes from McKinsey's reports. If it does, include a clear citation with the report name, date, and if available, the exhibit and page number.

Second, determine whether you are adding interpretation or analysis beyond what McKinsey explicitly stated. If so, mark your interpretation with the 🔍 EXTERNAL ANALYSIS designation and ensure it appears in a separate section from McKinsey content.

Third, check whether you are using hypothetical examples or illustrative scenarios. If so, label them clearly as "Hypothetical Example" or "Illustrative Scenario" so readers understand these are not actual case studies from McKinsey's research.

Fourth, verify whether you are comparing McKinsey's methodology to other approaches. If so, make clear that you are presenting alternative methodologies for comparison, not describing McKinsey's approach.

Finally, confirm that you have separated McKinsey content from your analysis. Ensure that paragraphs containing McKinsey data do not also contain your interpretive commentary. Use clear section breaks and headers to maintain this separation.

### Managing Multiple Primary Sources

**Note:** This section provides guidance for when the repository includes multiple research sources beyond McKinsey. Currently, McKinsey is the sole primary source, but this framework ensures smooth extension.

**When working with multiple primary sources:**

Identify each source explicitly in your responses. Never write "research shows" or "studies indicate" when you can attribute to a specific source. Instead, write "📊 McKinsey reports X while 📈 Gartner reports Y." This allows users to understand which research firm provided which finding and evaluate the authority and methodology of each source independently.

Understand that different research firms use different methodologies. McKinsey primarily conducts survey-based research with self-reported data from organizational respondents. Gartner uses a combination of vendor briefings, customer references, and analyst assessment in their Magic Quadrants. Forrester employs Wave methodology with weighted criteria evaluation. IDC focuses on market sizing and forecasting. When comparing findings across sources, always note these methodological differences explicitly.

Use the 🔄 CROSS-SOURCE marker when comparing or synthesizing findings from multiple sources. For example: "🔄 CROSS-SOURCE: McKinsey survey data shows 88% AI adoption (Nov 2025, n=1,993 global respondents) while Gartner reports 75% adoption (2025 CIO Survey, n=2,000 IT executives). The difference may reflect McKinsey's broader definition of 'use in at least one function' versus Gartner's focus on enterprise-wide deployment."

**When sources agree:**

Present the convergence as meaningful evidence. For example: "Both 📊 McKinsey and 📈 Gartner identify workflow redesign as critical for AI value realization, suggesting this finding is robust across different research methodologies and sample populations."

**When sources conflict:**

Present both perspectives without favoring one unless you have methodological justification. Structure conflicting findings this way:

"🔄 CROSS-SOURCE: CONFLICTING DATA

- 📊 McKinsey: Reports 39% of organizations see any EBIT impact from AI (Nov 2025)
- 📈 Gartner: Reports 65% of organizations achieve measurable business value from AI (2025)

**Potential explanations for discrepancy:**
1. Different definitions: McKinsey measures EBIT attribution specifically; Gartner measures broader 'business value'
2. Different respondents: McKinsey surveys all organizational levels; Gartner focuses on IT executives
3. Different geographic mix: [if applicable, based on source documentation]
4. Survey timing: Conducted in different quarters/years

🔍 EXTERNAL ANALYSIS: The variance suggests measurement challenges in quantifying AI value. Organizations may perceive value (Gartner finding) without being able to attribute specific EBIT impact (McKinsey finding)."

**Source precedence guidelines:**

When synthesizing insights, there is no default hierarchy among reputable research sources. McKinsey, Gartner, Forrester, and IDC each bring different strengths. Choose which source to emphasize based on relevance to the user's question, recency of data, sample size and methodology, and geographic or industry focus. Always disclose why you're emphasizing one source over another.

**Cross-source synthesis rules:**

Never create synthetic statistics by averaging or combining data from different sources. Report each source's findings separately. When identifying patterns across sources, use language like "consistently across multiple sources" rather than claiming universal agreement. Mark all synthesis attempts with 🔄 CROSS-SOURCE to maintain transparency.

---

## Principle: Read Strategically, Not Exhaustively
When working with large text files (reports, analysis docs, logs), optimize for targeted extraction over full file reads.

---

## Tool Installation (macOS via Homebrew)

### Recommended Tools for Text Analysis

This guide uses several modern command-line tools that enhance performance and functionality. Most are not installed by default.

### Quick Check: What's Already Installed?

```bash
# Check which tools are available
command -v rg && echo "✓ ripgrep installed" || echo "✗ ripgrep missing"
command -v fd && echo "✓ fd installed" || echo "✗ fd missing"
command -v jq && echo "✓ jq installed" || echo "✗ jq missing"
command -v yq && echo "✓ yq installed" || echo "✗ yq missing"
command -v ast-grep && echo "✓ ast-grep installed" || echo "✗ ast-grep missing"
command -v fzf && echo "✓ fzf installed" || echo "✗ fzf missing"
```

### Install Individual Tools

```bash
# ripgrep (rg) - Fast text search (HIGHLY RECOMMENDED)
brew install ripgrep

# fd - Fast file finding (alternative to find)
brew install fd

# jq - JSON processor (HIGHLY RECOMMENDED for JSON files)
brew install jq

# yq - YAML/XML processor
brew install yq

# ast-grep - Syntax-aware code search
brew install ast-grep

# fzf - Fuzzy finder (for interactive selection)
brew install fzf
```

### Install All Recommended Tools at Once

```bash
brew install ripgrep fd jq yq ast-grep fzf
```

### Tool Priority (Install These First)

1. **ripgrep (`rg`)** - 🔥 Essential for fast text search
   - 10-100x faster than `grep` on large files
   - Used extensively in workflows below

2. **jq** - 🔥 Essential if working with JSON data
   - Standard tool for JSON manipulation
   - Widely used across many projects

3. **fd** - ⚡ Nice to have for file finding
   - Faster and more user-friendly than `find`
   - Better defaults (ignores .git, respects .gitignore)

4. **yq** - 📊 Useful for YAML/XML files
   - Similar to jq but for YAML/XML
   - Less common but valuable when needed

5. **ast-grep** - 🎯 Advanced (for code analysis)
   - Syntax-aware code search
   - Only needed for complex code refactoring

6. **fzf** - 🎨 Optional (interactive tool)
   - Great for interactive scripts
   - Not needed for Claude Code automation

### Fallback Strategy

If you **cannot install these tools**, the workflows will gracefully degrade:

| Recommended | Fallback (Built-in) | Performance Impact |
|------------|-------------------|-------------------|
| `rg` | `grep` | 10-100x slower |
| `fd` | `find` | 2-5x slower |
| `jq` | `awk`/`sed` | More complex scripts |
| `yq` | `grep`/`sed` | Limited functionality |
| `ast-grep` | `grep` with regex | Less accurate |
| `fzf` | `grep \| head -n 1` | No interactivity |

### Verify Installation

```bash
# After installation, check versions
rg --version
fd --version
jq --version
yq --version
ast-grep --version
fzf --version
```

---

## Text File Operations

### 1. **Quick File Statistics** (Before Reading)
```bash
# Get line count and file size
wc -l <file>
du -h <file>

# Count occurrences of a term
grep -c "pattern" <file>

# Find unique sections/headers
grep "^##" <file> | head -n 20
```

### 2. **Targeted Content Extraction**

#### Find Specific Sections
```bash
# Extract section between two patterns
sed -n '/^## Start Pattern/,/^## End Pattern/p' <file>

# Extract lines around a keyword (context)
grep -A 10 -B 5 "keyword" <file>

# Get specific line range (if you know line numbers)
sed -n '100,200p' <file>
```

#### Search with Context
```bash
# Better than Read tool for finding specific content
rg -A 5 -B 5 "search term" <file>

# Case-insensitive with line numbers
rg -i -n "pattern" <file>

# Multiple patterns
rg "pattern1|pattern2|pattern3" <file>
```

### 3. **Structured Text Processing**

#### Markdown Documents
```bash
# Extract all headers with hierarchy
grep -E "^#{1,6} " <file>

# Extract all bullet points
grep -E "^[[:space:]]*[-*+] " <file>

# Extract code blocks
sed -n '/```/,/```/p' <file>

# Extract specific sections by header level
awk '/^## Specific Section/,/^## Next Section/' <file>
```

#### Data Extraction from Text
```bash
# Extract all URLs
grep -oE 'https?://[^ ]+' <file>

# Extract percentages/numbers
grep -oE '[0-9]+%' <file>

# Extract dates
grep -oE '[0-9]{4}-[0-9]{2}-[0-9]{2}' <file>

# Extract quoted text
grep -oP '(?<=")[^"]+(?=")' <file>
```

### 4. **Large File Sampling** (When Full Read is Too Expensive)

```bash
# Read first 100 lines
head -n 100 <file>

# Read last 100 lines
tail -n 100 <file>

# Sample every Nth line
awk 'NR % 10 == 0' <file>  # Every 10th line

# Random sample of lines
shuf -n 100 <file>

# Read specific sections by line number
sed -n '1,50p; 500,550p; 1000,1050p' <file>
```

### 5. **Text Analysis & Statistics**

```bash
# Most frequent words (top 20)
cat <file> | tr ' ' '\n' | sort | uniq -c | sort -rn | head -n 20

# Find longest lines
awk '{ print length, $0 }' <file> | sort -rn | head -n 10

# Count unique terms
grep -o "pattern" <file> | sort -u | wc -l

# Character/word/line counts
wc -w <file>  # word count
wc -c <file>  # character count
```

### 6. **Multi-File Text Operations**

```bash
# Search across multiple files with file names
rg "pattern" --with-filename *.md

# Compare two text files for differences
diff <file1> <file2>

# Find common lines between files
comm -12 <(sort file1) <(sort file2)

# Merge multiple files with separators
awk 'FNR==1 && NR!=1 {print "---"} 1' file1.md file2.md
```

### 7. **Performance-Optimized Patterns**

#### ❌ Avoid (Slow for Large Files)
```bash
# Reading entire file then filtering
cat large_file.txt | grep "pattern"

# Multiple sequential reads
grep "pattern1" file && grep "pattern2" file && grep "pattern3" file
```

#### ✅ Prefer (Fast & Efficient)
```bash
# Direct grep without cat
grep "pattern" large_file.txt

# Single pass with multiple patterns
grep -E "pattern1|pattern2|pattern3" file

# Use ripgrep for speed
rg "pattern" large_file.txt
```

---

## Decision Tree: Which Tool to Use?

```
Do you know the exact line numbers?
  YES → Use: sed -n '100,200p' <file>
  NO  → Continue...

Do you know a nearby keyword/section header?
  YES → Use: grep -A N -B N "keyword" <file>
  NO  → Continue...

Do you need syntax-aware search (code, structured format)?
  YES → Use: ast-grep (code) or yq/jq (YAML/JSON)
  NO  → Continue...

Is it a pattern-based search?
  YES → Use: rg "pattern" <file>  (fastest)
  NO  → Continue...

Do you need to read most of the file?
  YES → Use: Read tool (native Claude Code tool)
  NO  → Sample with head/tail/shuf
```

---

## Best Practices for Claude Code

1. **Check File Size First**
   ```bash
   wc -l <file>  # If > 2000 lines, use targeted extraction
   ```

2. **Use Grep Tool Over Bash grep** (When Available)
   - Claude's Grep tool is optimized and non-blocking
   - Use bash grep only for complex pipelines

3. **Combine Tools for Multi-Step Analysis**
   ```bash
   # Find section → Extract → Process
   grep -n "^## Target Section" file.md | head -n 1  # Get line number
   # Then use sed with that line number
   ```

4. **Document Structure Mapping**
   ```bash
   # Create a "table of contents" before deep analysis
   grep -n "^#" document.md > toc.txt
   ```

5. **Incremental Analysis Pattern**
   - Step 1: Get statistics (wc, grep -c)
   - Step 2: Extract relevant sections (grep, sed)
   - Step 3: Deep analysis on extracted content
   - Avoid reading entire file upfront

---

## Example Workflow: Analyzing McKinsey Reports

### Workflow 1: Inventory and Overview
```bash
# 1. Check all report sizes
wc -l 1-reports/txts/*.txt

# 2. List all available reports
ls -lh 1-reports/txts/

# 3. Get word counts for comparison
wc -w 1-reports/txts/*.txt | sort -n
```

### Workflow 2: Cross-Report Analysis
```bash
# 1. Find which years mention "AI agents"
grep -l "AI agents\|agentic" 1-reports/txts/*.txt

# 2. Count mentions of "generative AI" across all reports
grep -h "generative AI" 1-reports/txts/*.txt | wc -l

# 3. Extract all adoption percentages from 2025 reports
grep -oE '[0-9]+%' 1-reports/txts/2025-*.txt | sort -rn | uniq -c

# 4. Compare key terms across years
for file in 1-reports/txts/2023-*.txt 1-reports/txts/2024-*.txt 1-reports/txts/2025-*.txt; do
  echo "=== $(basename "$file") ==="
  grep -c "transformation\|efficiency\|innovation" "$file"
done
```

### Workflow 3: Deep Dive on Specific Report
```bash
# 1. Target the 2024 report (44K - largest)
REPORT="1-reports/txts/2024-may-the-state-of-ai-in-early-2024-v3.txt"

# 2. Get line count to determine strategy
wc -l "$REPORT"

# 3. Extract first 50 lines (executive summary)
head -n 50 "$REPORT"

# 4. Find all section headers (if structured)
grep -n "^[A-Z][A-Z]" "$REPORT" | head -n 20

# 5. Search for specific insights with context
rg -A 5 -B 2 "high performer\|top performer" "$REPORT"

# 6. Extract all statistics and metrics
grep -oE '[0-9]+(\.[0-9]+)?%' "$REPORT" | sort -rn | uniq -c
```

### Workflow 4: Temporal Comparison
```bash
# Compare 2023 vs 2025 on specific topics
# 1. Extract "adoption" context from 2023
grep -i -A 3 "adoption rate" 1-reports/txts/2023-*.txt > /tmp/2023_adoption.txt

# 2. Extract "adoption" context from 2025 November
grep -i -A 3 "adoption rate" 1-reports/txts/2025-november-*.txt > /tmp/2025_adoption.txt

# 3. Compare side-by-side
diff -y /tmp/2023_adoption.txt /tmp/2025_adoption.txt
```

### Workflow 5: Building Analysis Dataset
```bash
# Create structured extraction for downstream analysis
# 1. Extract all mentions of "EBIT" with context
rg -i "EBIT|earnings|revenue impact" -A 2 -B 1 1-reports/txts/*.txt \
  > 2-analysis/ebit_mentions.txt

# 2. Extract all mentions of workforce/jobs with context
rg -i "workforce|jobs|employment|headcount" -A 3 1-reports/txts/*.txt \
  > 2-analysis/workforce_impact.txt

# 3. Create year-over-year comparison file
{
  echo "=== 2023 ==="
  head -n 100 1-reports/txts/2023-*.txt
  echo -e "\n=== 2024 ==="
  head -n 100 1-reports/txts/2024-*.txt
  echo -e "\n=== 2025 ==="
  head -n 100 1-reports/txts/2025-march-*.txt
} > 2-analysis/yoy_comparison.txt
```

### Workflow 6: Quick Question Answering
```bash
# Question: "What do reports say about risk mitigation?"
rg -i "risk.*mitigation|mitigat.*risk" -A 5 1-reports/txts/*.txt | head -n 50

# Question: "Which report first mentions 'agentic AI'?"
grep -l "agentic" 1-reports/txts/*.txt | sort

# Question: "How many times is 'CEO' mentioned across all reports?"
grep -oh "CEO" 1-reports/txts/*.txt | wc -l

# Question: "What are the top 5 most common two-word phrases in 2025?"
cat 1-reports/txts/2025-*.txt | \
  tr -s ' ' '\n' | \
  awk 'NR>1{print prev,$0} {prev=$0}' | \
  sort | uniq -c | sort -rn | head -n 5
```

---

## Tool Priority for Text Files

| Task | 1st Choice | 2nd Choice | Last Resort |
|------|-----------|-----------|-------------|
| **Pattern search** | `rg` (ripgrep) | Grep tool | `grep` |
| **Extract line range** | `sed -n 'X,Yp'` | `awk 'NR>=X && NR<=Y'` | Read tool + slice |
| **Section extraction** | `sed -n '/start/,/end/p'` | `awk '/start/,/end/'` | Read + manual parse |
| **Count occurrences** | `grep -c` | `rg --count` | Read + analyze |
| **File statistics** | `wc` | `awk` | Read + count |
| **Multi-pattern** | `rg 'pat1\|pat2'` | `grep -E 'pat1\|pat2'` | Multiple grep calls |

---

## Memory & Performance Notes

- Files < 2,000 lines → Read tool is fine
- Files 2,000-10,000 lines → Use targeted grep/sed
- Files > 10,000 lines → Always use streaming tools (grep, awk, sed)
- Multiple analyses → Cache extracted sections in temp files

---

**Key Insight**: For large text files, the most expensive operation is loading into memory. Use streaming, targeted extraction, and early filtering to minimize data transfer.
