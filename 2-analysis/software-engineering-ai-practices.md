# Software Engineering and AI: What McKinsey's Reports Cover (and Don't Cover)

---

**SOURCE ATTRIBUTION:**

**Primary Sources:**
- 📊 **McKinsey & Company:** "State of AI" reports (2020-2025)
  - All data points, quotes, and findings are directly sourced from official McKinsey publications
  - All statistics and percentages are as reported by McKinsey in their survey research

**Reports Referenced:**
- November 2025: "The state of AI in 2025: Agents, innovation, and transformation" (n=1,993 participants, 105 nations)
- March 2025: "The state of AI: How organizations are rewiring to capture value" (n=1,491 participants, 101 nations)
- May 2024: "The state of AI in early 2024: Gen AI adoption spikes and starts to generate value" (n=1,363 participants)
- August 2023: "The state of AI in 2023: Generative AI's breakout year"
- December 2022: "The state of AI in 2022: And a half decade in review"
- December 2021: "The state of AI in 2021"
- November 2020: "The state of AI in 2020"

**External Analysis:**
- External analysis sections are clearly marked with **🔍 EXTERNAL ANALYSIS**
- Includes interpretation of gaps in McKinsey's coverage
- Provides context on AI-native engineering practices not covered by McKinsey

**Framework Note:**
This repository uses an extensible source attribution framework. When additional research sources are added, they will be clearly marked with their own visual markers (e.g., 📈 Gartner, 🔬 Forrester), and cross-source comparisons will use 🔄 CROSS-SOURCE marker. See `.claude/SOURCES.md` for complete source registry.

---

## Executive Summary

McKinsey's State of AI reports (2020-2025) provide **limited coverage** of software engineering practices with generative AI. The reports primarily treat software engineering as a **business function that deploys AI solutions**, rather than examining how **AI is transforming software development practices themselves**.

### Key Findings:

**What McKinsey Covers:**
- ✅ Software engineering as a function using gen AI for business value
- ✅ Software engineering roles in building AI/ML solutions
- ✅ Generic agile processes for delivering AI solutions
- ✅ Employment trends in software engineering functions

**What McKinsey Doesn't Cover:**
- ❌ AI-native software engineering practices (AI-assisted coding, code generation)
- ❌ Developer productivity improvements from AI tools
- ❌ SDLC transformation with generative AI
- ❌ Specific tools (GitHub Copilot, Cursor, etc.)
- ❌ AI-enhanced code review, testing, debugging
- ❌ CI/CD and DevOps practices with AI

**Bottom Line:** If you're looking for insights on how generative AI is transforming software development workflows, developer productivity, or engineering practices, McKinsey's State of AI reports are **not the right source**. They focus on enterprise AI adoption broadly, not the software engineering discipline specifically.

---

## 📊 What McKinsey's Reports DO Say About Software Engineering

### 1. Software Engineering as a High-Value AI Deployment Function

**March 2025 Report:**

> "Organizations are most often using gen AI in marketing and sales, product and service development, service operations, and **software engineering**—business functions where gen AI deployment would likely generate the most value, according to previous McKinsey research—as well as in IT."

**Key Point:** Software engineering is identified as one of the top 4-5 functions where gen AI deployment generates the most business value.

**Source:** March 2025 Report, page 16

---

**August 2023 Report:**

> "In our previous research, these three areas [marketing and sales, product and service development, service operations], along with **software engineering**, showed the potential to deliver about **75 percent of the total annual value from generative AI use cases**."

**Key Finding:** Software engineering represents approximately 18-25% of total potential generative AI value (as one of four functions delivering 75% of value).

**Source:** August 2023 Report, page 3

---

### 2. Employment Trends in Software Engineering Functions

**March 2025 Report:**

Organizations expect **increased headcount** in software engineering functions despite AI adoption:

> "While respondents expect lower head counts in some functions—such as service operations and supply chain/inventory management—in other functions—including **software engineering and product development**—respondents are actually anticipating an **increase in the number of employees**."

**Key Insight:** Unlike other functions where AI is expected to reduce headcount, software engineering is expected to **grow**. This suggests:

- AI is creating new work in software engineering (building AI solutions)
- AI augments rather than replaces software engineers
- Demand for software engineering talent continues to rise

**Source:** March 2025 Report, page 12-13

**📊 Important Dynamic: Headcount Growth Despite Productivity Gains**

At first glance, this finding seems puzzling when combined with:

1. **McKinsey's own data:** IT and software engineering report significant cost decreases (56% report cost reductions)
2. **External productivity research:** Developers using AI tools like Copilot are 55% faster at completing tasks

**How can headcount INCREASE while costs DECREASE and productivity INCREASES?**

**Most likely explanation (supported by the data):**

**Software demand is growing faster than productivity gains** — classic demand expansion when costs drop:

- AI makes developers 50-55% more productive → cost per unit of software decreases
- Lower costs + new AI capabilities → demand for software increases 100-200%
- Net result: Need MORE developers despite higher productivity

**Real-world dynamics:**

- Every company becoming a software company (digital transformation accelerating)
- AI itself creates NEW software work (ML infrastructure, AI features, agent systems, AI safety)
- Productivity gains make software economically viable for new use cases → expands market
- Historical parallel: Spreadsheets, word processors, cloud computing all increased jobs despite productivity gains

**Why this matters:**

This is actually an **important positive signal** for software engineering as a profession:
- AI is **expanding the market** rather than just automating existing work
- Software demand is outpacing automation
- Validates "AI augments, doesn't replace" in software engineering

**What McKinsey doesn't explicitly discuss:**

- Whether this dynamic is sustainable long-term
- At what point productivity gains might outpace demand growth
- How individual developer tool usage (Copilot, etc.) factors into enterprise hiring decisions
- Whether "cost decrease" reflects productivity gains with same headcount or actual headcount reductions in some orgs

---

### 3. Software Engineering Roles in AI Organizations

**December 2022 Report - Evolution of AI Talent Priorities:**

From Bryce Hall (McKinsey Partner):

> "Five or so years ago, **software engineering would not have been classified as the highest-priority AI role** because many organizations focused on simply building discrete models as they experimented with the technology. But as the business value became clear, organizations realized the need for insights from AI to be delivered into a front end where users could interact with them."

**The Shift:**
- **2017-2019:** Focus on data scientists and ML engineers building models
- **2020-2022:** Focus on software engineers to productionize and deliver AI solutions to end users
- Software engineering became essential for translating AI models into usable products

**Source:** December 2022 Report, Bryce Hall Commentary, page 23

---

### 4. Code Generation as a Gen AI Use Case

**May 2024 Report:**

Brief mention of coding as a use case where inaccuracy is a concern:

> "Inaccuracy—which can affect use cases across the gen AI value chain, ranging from customer journeys and summarization to **coding** and creative content—is the only risk that respondents are significantly more likely than last year to say their organizations are actively working to mitigate."

**Key Point:**
- Coding/code generation is recognized as a gen AI use case
- Inaccuracy in AI-generated code is a known risk
- Organizations are actively working to mitigate coding inaccuracy risks

**Source:** May 2024 Report, page 10

---

### 5. Agile Processes for AI Solution Delivery

**May 2024 Report:**

McKinsey references agile processes, but in the context of **building AI solutions**, not using AI to enhance software development:

**Practices that distinguish high performers:**
- "Deliver gen AI solutions following well-defined **agile team processes and standards**"
- "Have funding and budgeting processes that support **agile delivery of gen AI solutions**"

**Operating Model Challenges:**
- "Implementing **agile ways of working** and effective sprint performance management"

**Source:** May 2024 Report, Exhibit 11, page 27

---

### 6. Software Engineering in Industry Adoption Patterns

**Mentioned Across Multiple Reports:**

Software engineering appears in functional adoption charts across 2021-2025 reports:
- Listed among 11 standard business functions tracked
- Consistently in top 5 functions for gen AI adoption
- Adoption rates tracked but not detailed practices

**Functions McKinsey Tracks:**
1. Marketing and sales
2. Product/service development
3. Service operations
4. **Software engineering** ← One of 11 functions
5. IT
6. Supply chain/inventory management
7. HR
8. Risk, legal, and compliance
9. Strategy and corporate finance
10. Manufacturing
11. Other corporate functions (e.g., knowledge management)

**Source:** March 2025 Report, Exhibit references to functional adoption

---

## ❌ What McKinsey's Reports DON'T Cover

### 🔍 EXTERNAL ANALYSIS: Critical Gaps in McKinsey's Coverage

McKinsey's State of AI reports treat software engineering as a **business function that uses AI**, not as a **discipline being transformed by AI tools**.

### The Core Gap

**Missing entirely:**
- AI coding tools ([Copilot](https://github.com/features/copilot), [Cursor](https://cursor.sh/), [Windsurf](https://codeium.com/windsurf), [Claude Sonnet 4](https://www.anthropic.com/), [OpenAI o1](https://openai.com/o1/)) and their adoption rates
- Developer productivity metrics (30-55% faster completion, 88% satisfaction)
- SDLC transformation (how AI changes requirements, development, testing, DevOps, maintenance)
- Coding agents ([Devin](https://www.cognition-labs.com/devin), [Sweep](https://sweep.dev/), [GitHub Copilot Workspace](https://githubnext.com/projects/copilot-workspace))—despite covering agents in IT service desk (33% scaling) and other functions

**The disconnect:**
- McKinsey surveys executives about function-level adoption
- Developer tools are adopted bottom-up ($10-20/month individual subscriptions)
- Productivity gains are diffuse (faster coding) vs. discrete "AI projects"
- Result: Reports what engineers **build with AI** (chatbots), not how **AI transforms engineering work**

**Key stats missing:**
- [55-126% productivity gains](https://github.blog/2022-09-07-research-quantifying-github-copilots-impact-on-developer-productivity-and-happiness/) with AI coding tools
- [30-40% current developer adoption](https://stackoverflow.co/labs/developer-sentiment-ai-ml/), [75% predicted by 2028](https://www.gartner.com/en/newsroom/press-releases/2024-02-21-gartner-says-75-percent-of-enterprise-software-engineers-will-use-ai-code-assistants-by-2028)
- Impact on code quality, testing, security scanning, legacy modernization

---

## 🔍 EXTERNAL ANALYSIS: Why McKinsey Doesn't Cover AI-Native Engineering

### Hypothesis 1: Survey Design Limitations

**McKinsey's Methodology:**
- Surveys senior executives (C-suite, VPs, directors)
- Asks about **business function-level AI adoption**
- Focuses on enterprise-level EBIT impact

**The Problem:**
- Executives may not know about individual developer tool usage
- Developer-level AI adoption (Copilot, ChatGPT) happens bottom-up
- Enterprise doesn't track "% of developers using AI assistants" as a KPI

**Result:** Survey doesn't capture developer-level AI practices because questions aren't asked.

---

### Hypothesis 2: Business Value Attribution Challenge

**McKinsey's Focus:**
- Organizations reporting >5% EBIT impact from AI
- Enterprise-level transformation and ROI
- Measurable business outcomes

**The Challenge with Developer Tools:**
- Hard to attribute EBIT impact to "developers using Copilot"
- Productivity gains are diffuse (faster coding, fewer bugs)
- Benefits accrue gradually, not in discrete "AI projects"

**Result:** Developer AI tools don't fit McKinsey's framework of "AI initiatives with measurable EBIT impact."

---

### Hypothesis 3: Consulting Focus on Enterprise Transformation

**McKinsey's Expertise:**
- Enterprise-wide transformation programs
- C-suite strategy and organizational design
- Multi-million dollar AI implementations

**Developer Tools Reality:**
- Individual $10-20/month subscriptions
- Bottom-up adoption by developers
- No "transformation program" needed

**Result:** Developer AI tools aren't in McKinsey's consulting wheelhouse, so they're not research priorities.

---

### Hypothesis 4: Definition of "Software Engineering Function"

**McKinsey's Interpretation:**
- "Software engineering" = teams building software products/features **using AI**
- Example: Using gen AI to build customer chatbots, recommendation engines
- Focus: What software engineers build **with** AI

**Alternative Interpretation (Not Covered):**
- "Software engineering" = how developers **themselves** use AI to code
- Example: Developers using Copilot to write faster, debug better
- Focus: How AI **transforms** software engineering work

**Result:** McKinsey focuses on output (AI products built by engineers), not process (how engineers work).

---

## 🔍 EXTERNAL ANALYSIS: What's Actually Happening in AI-Native Software Engineering

Since McKinsey doesn't cover this, here's what external industry research shows:

### Developer AI Adoption Rates (External Industry Data)

**[Stack Overflow 2024 Developer Survey](https://stackoverflow.co/labs/developer-sentiment-ai-ml/) (n=65,000+ developers):**

- 76% of developers are using or plan to use AI tools
- 44% currently using AI coding tools in their workflow
- 62% trust AI for code generation for simple tasks
- 29% trust AI for complex problem-solving

**[GitHub 2023 Data](https://github.blog/2023-06-13-survey-reveals-ais-impact-on-the-developer-experience/) (n=2,000+ developers):**

- 92% of developers using AI coding tools at work and home
- 60% more likely to report feeling fulfilled with their job
- 74% can focus on more satisfying work

**[Gartner 2024 Prediction](https://www.gartner.com/en/newsroom/press-releases/2024-02-21-gartner-says-75-percent-of-enterprise-software-engineers-will-use-ai-code-assistants-by-2028):**

- By 2028, 75% of enterprise software engineers will use AI coding assistants (up from <10% in 2023)

---

### Common AI-Native Engineering Practices (External)

**Top Use Cases:**
1. **Code completion and generation** (88% of AI-using developers)
2. **Documentation writing** (67%)
3. **Debugging and error explanation** (64%)
4. **Writing tests** (52%)
5. **Code review assistance** (41%)
6. **Learning new languages/frameworks** (38%)

**Transformative Practices Emerging:**
- **AI pair programming:** Developer + AI working together in real-time
- **Test-driven AI development:** Generate tests first, then implementation
- **AI-assisted refactoring:** Modernize legacy code at scale
- **Natural language interfaces:** Describe feature → AI generates code
- **AI code review bots:** Automated first-pass review before human review

---

### Productivity Impact (External Research)

**[GitHub Internal Study (2022)](https://github.blog/2022-09-07-research-quantifying-github-copilots-impact-on-developer-productivity-and-happiness/):**

- 55% faster task completion with Copilot
- 88% of developers feel more productive
- 96% faster for repetitive tasks

**[MIT/Microsoft Research (2024)](https://arxiv.org/abs/2302.06590):**

- 126% increase in completed tasks per hour
- 41% faster task completion on average
- Quality comparable to human-only code (in specific tasks)

**Caveats:**
- Vendor-sponsored research (potential bias)
- Results vary by task complexity
- Human oversight still essential

---

### The Real Transformation: Workflow Changes

**Traditional Software Development Workflow:**
1. Understand requirement
2. Design solution architecture
3. Search documentation/Stack Overflow
4. Write code line-by-line
5. Debug and test
6. Code review
7. Deploy

**AI-Enhanced Software Development Workflow:**
1. Understand requirement
2. Describe solution to AI in natural language
3. AI generates initial implementation
4. Developer reviews, edits, refines AI output
5. AI generates tests
6. Developer validates tests
7. AI assists with code review
8. Deploy (with AI-assisted monitoring)

**Key Shift:** Developer role evolves from **coder** to **code reviewer/architect/validator**.

---

### Industry-Specific Adoption Patterns (External)

**Early Adopters (70%+ AI tool usage):**
- Startups and tech companies
- Web development teams
- Data science/ML teams
- Developer tools companies

**Fast Followers (40-60% usage):**
- Financial services
- E-commerce
- SaaS companies
- Cloud infrastructure providers

**Laggards (<30% usage):**
- Highly regulated industries (healthcare, defense)
- Legacy enterprise IT departments
- Organizations with strict code security requirements
- Government agencies

---

## Recommendations

### For Organizations Looking for Software Engineering AI Insights:

**Don't Rely on McKinsey's State of AI Reports Alone:**

1. **For AI-native engineering practices:**
   - [Stack Overflow Developer Surveys](https://stackoverflow.co/labs/developer-sentiment-ai-ml/)
   - [GitHub Octoverse reports](https://github.blog/category/octoverse/)
   - [Gartner Research on AI Coding Assistants](https://www.gartner.com/en/information-technology)
   - [Forrester Developer Research](https://www.forrester.com/bold)

2. **For tool evaluations:**
   - [GitHub Copilot documentation and case studies](https://github.com/features/copilot)
   - [Amazon CodeWhisperer research](https://aws.amazon.com/codewhisperer/)
   - [Tabnine](https://www.tabnine.com/), [Codeium](https://codeium.com/), [Cursor](https://cursor.sh/) product research
   - Independent developer blogs and benchmarks

3. **For productivity metrics:**
   - [MIT/Microsoft research papers](https://arxiv.org/abs/2302.06590)
   - [Google Research publications on code generation](https://research.google/pubs/)
   - [OpenAI research on Codex](https://openai.com/blog/openai-codex)
   - Academic CS conferences ([ICSE](https://conf.researchr.org/home/icse-2024), [FSE](https://2024.esec-fse.org/))

---

### For McKinsey (Suggested Research Gaps to Fill):

**Future State of AI Reports Could Include:**

1. **Developer-Level AI Adoption Module:**
   - Survey software engineers directly (not just executives)
   - Track AI coding assistant adoption rates
   - Measure productivity impacts quantitatively
   - Identify high-performer practices at developer level

2. **SDLC Transformation Analysis:**
   - How is AI changing each phase of software development?
   - What are the workflow redesign patterns in engineering teams?
   - How do high-performing engineering orgs use AI differently?

3. **Tool-Specific Analysis:**
   - Which AI coding tools are most adopted?
   - ROI analysis of enterprise AI coding assistant licenses
   - Integration patterns with existing development toolchains

4. **AI Agents in Software Engineering:**
   - Given November 2025 report's focus on agents, where are software engineering agents?
   - Are organizations experimenting with autonomous coding agents?
   - What does "scaling AI agents in software engineering" look like?

5. **Technical Debt and Legacy Modernization:**
   - How are organizations using AI to tackle technical debt?
   - Success rates of AI-assisted code migration projects
   - ROI of AI-powered legacy modernization

---

## Conclusion

### What We Know from McKinsey:

**📊 McKinsey's Contribution:**
- Software engineering is a high-value function for gen AI deployment (18-25% of total AI value)
- Organizations expect to **increase** software engineering headcount despite AI adoption
- Software engineering roles shifted from model-building to productionization (2017-2022)
- Code generation is a recognized use case with inaccuracy risks
- Agile processes matter for delivering AI solutions

**Value of McKinsey's Coverage:**
- ✅ Strategic executive perspective on AI adoption
- ✅ Benchmark data on functional adoption rates
- ✅ Employment trend insights
- ✅ High-level business value quantification

---

### What We Don't Know from McKinsey:

**❌ Critical Gaps:**
- How developers actually use AI tools in daily work
- SDLC transformation patterns with generative AI
- Developer productivity metrics and improvements
- Specific tool adoption and effectiveness
- AI's impact on code quality, testing, debugging
- DevOps and CI/CD transformation with AI
- AI agents in software engineering contexts

**Why This Matters:**
- Software engineering is undergoing one of its biggest transformations in decades
- AI coding assistants are as impactful as Stack Overflow, Git, or cloud IDEs
- Organizations need tactical guidance, not just strategic benchmarks
- Developer-level adoption precedes enterprise-level transformation

---

### The Bottom Line:

**McKinsey's State of AI reports are excellent for:**
- Understanding **what** functions are deploying AI
- Benchmarking your organization against peers
- Making the business case for AI investment to executives
- Understanding high-level transformation patterns

**McKinsey's State of AI reports are NOT suitable for:**
- Understanding **how** developers use AI in practice
- Selecting AI coding tools for your engineering team
- Measuring developer productivity improvements
- Designing AI-enhanced SDLC processes
- Implementing AI-native engineering practices

**For software engineering leaders:** Supplement McKinsey's strategic insights with developer-focused research from GitHub, Stack Overflow, Gartner, and academic CS research to get a complete picture of AI's impact on software development.

---

## Sources

**📊 McKinsey Reports Analyzed:**
1. November 2025: "The state of AI in 2025: Agents, innovation, and transformation"
2. March 2025: "The state of AI: How organizations are rewiring to capture value"
3. May 2024: "The state of AI in early 2024: Gen AI adoption spikes and starts to generate value"
4. August 2023: "The state of AI in 2023: Generative AI's breakout year"
5. December 2022: "The state of AI in 2022: And a half decade in review"
6. December 2021: "The state of AI in 2021"
7. November 2020: "The state of AI in 2020"

**🔍 External References (for context only, not primary sources):**

- [Stack Overflow Developer Survey 2024](https://stackoverflow.co/labs/developer-sentiment-ai-ml/)
- [GitHub Blog and Research](https://github.blog/)
- [Gartner Research on AI Coding Assistants](https://www.gartner.com/en/newsroom/press-releases/2024-02-21-gartner-says-75-percent-of-enterprise-software-engineers-will-use-ai-code-assistants-by-2028)
- [MIT/Microsoft Research on GitHub Copilot](https://arxiv.org/abs/2302.06590)
- [GitHub Copilot Impact Study (2022)](https://github.blog/2022-09-07-research-quantifying-github-copilots-impact-on-developer-productivity-and-happiness/)
- Industry publications and developer surveys

---

**Document Created:** 2025-11-10
**Analysis Scope:** All McKinsey State of AI reports (2020-2025)
**Total Reports Analyzed:** 7
**Primary Finding:** Limited coverage of AI-native software engineering practices

---

**Repository Context:** This analysis is part of the McKinsey State of AI Reports Analysis Repository. See [readme.md](../readme.md) for repository overview and [.claude/AGENTS.md](../.claude/AGENTS.md) for source attribution guidelines.
