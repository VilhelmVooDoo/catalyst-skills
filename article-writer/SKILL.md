---
name: article-writer
description: >
  Write a full contributor article for a client publication based on an interview transcript and content plan. Produces a content brief first (for approval), then a publication-ready article draft. Use this skill whenever someone asks to "write the article for [contributor]", "draft an article from this interview", "turn this transcript into an article", "write [contributor]'s article on [topic]", or "run workflow 3 / write the article". Works for both cold drafts (from transcript alone) and guided drafts (from content plan + transcript).
---

# Article Writer

This skill takes a contributor's interview transcript and content plan context, then produces a publication-ready article for the client's target publication. Two-pass process: content brief (human review) → full draft.

Every article follows the **"Insider Analyst — Contrarian Deep Dive"** style. Read the client's editorial guidelines before writing (typically at `clients/<slug>/editorial-guidelines.md`).

The critical heading rule: **sentence case everywhere** — title, H2, H3, bold inline patterns. Only proper nouns (company names, protocols, tokens) are capitalized beyond the first word.

---

## Inputs

- **contributor_name** — Full name of the contributor
- **article_title_or_angle** — The article topic/title (from the content plan, or describe the angle)
- **interview_transcript** — The full interview transcript (paste in full — this is the primary source)
- **client_feedback** — Any editorial notes from contributor or [Client Publication] team (optional)
- **content_plan_reference** — Relevant section from the contributor-content-plan output (optional but recommended)
- **reference_examples** — Any [Client Publication] article examples to match style against (optional)

---

## Step 0: Intake

Ask using AskUserQuestion (max 1 call):

1. Contributor name, title, company, and article topic/angle
2. Do you have an interview transcript? Paste it. (Everything else can be researched. This cannot.)
3. Any content plan reference or specific feedback to incorporate?

If the user has a transcript and a topic, proceed immediately.

---

## Step 1: Load Context

Before building the brief, read:
- `Clients/[Client Publication]/editorial-guidelines.md` — publication voice, structure, what [Client Publication] publishes
- Contributor's research report from Supabase `contributors` table (look up by name) OR ask user to paste it

Extract from the research report:
- Contributor's credibility signals (specific institutions, scale, outcomes)
- Their stated opinions and perspectives from the onboarding conversation
- Any proprietary data or claims tied specifically to their company

---

## Step 2: Run Supporting Research

**MANDATORY — do not proceed to Step 3 without completing this step.**

Even when the user provides supporting materials, articles, or data in their message — run these searches anyway. Pre-provided materials are starting context, not a research substitute. The goal is to find independent evidence the user hasn't already surfaced.

Run targeted web searches now. The transcript gives the contributor's perspective. Research gives it stakes.

Find all three of the following:

### 2a. Historical Precedent

**Run WebSearch now.** Search for a documented, real-world failure or crisis that proves the problem at scale — ideally a named event with a dollar figure, timeline, and institutional actor. This becomes the "we've seen this before" moment that elevates the article from opinion to evidence.

Search queries to run:
- `[topic area] failure incident [dollar amount OR timeline]`
- `[incumbent system] breakdown case study financial loss`
- `largest [topic] failure history`

Target: one specific named event with a verifiable dollar figure or measurable outcome (e.g., Knight Capital $460M, 45 minutes; SWIFT Bangladesh Bank $81M heist; MF Global $1.6B segregated funds collapse).

Do not use a historical precedent from the user's provided materials unless web search confirms it with a primary source. If the user referenced Knight Capital, verify it. If it checks out, use it. If something better surfaces, use that instead.

### 2b. Current Threat or Active Risk Data

**Run WebSearch now.** Search for a recent (within 12 months) data point showing the problem is active and growing — a named research firm's finding, a regulatory action, an incident report, or a market statistic.

Search queries to run:
- `[topic area] security incident 2025 OR 2026`
- `[relevant system] vulnerability research [firm name]`
- `[topic area] attack OR breach OR exploit [year]`

Target: one specific stat, report, or incident with a named source — not a vague industry claim. "Attacks are increasing" is not a data point. "Firm X found N instances of Y in Z timeframe" is.

Do not recycle a stat from the user's provided materials unless it came with a primary source you can verify.

### 2c. Scale or Adoption Data

**Run WebSearch now.** Find a number that shows how much of this is already happening — transactions per day, assets under management, market adoption rates. This contextualizes the argument: the risk isn't theoretical, it's live.

Search queries to run:
- `[relevant system] transaction volume 2025 OR 2026`
- `[relevant infrastructure] daily transactions OR monthly active`
- `[topic area] adoption statistics market size`

Target: one verifiable number from a named source. Prefer primary sources (company announcements, regulator reports, named research) over secondary coverage.

### 2d. Competing Published Articles

**Run WebSearch now.** Find the top 2–3 articles already published on this topic so the brief can explicitly differentiate from them.

Search queries to run:
- `[article topic] [publication names e.g. CoinDesk, The Block, Decrypt, Forbes, a16z blog]`
- `[core argument or angle] fintech article 2025 OR 2026`
- `[contributor's company] [topic area] article`

Target: specific article titles, publications, and publication dates. Skim enough to identify the angle each takes. The brief's "Competing Content" section should name real articles — not invented placeholders.

---

**Research output format — record before proceeding:**

```
RESEARCH FINDINGS:
2a. Historical precedent: [Event name, year, dollar/outcome figure, source URL]
2b. Current threat data: [Stat or incident, named source, date, source URL]
2c. Scale/adoption: [Number, named source, date, source URL]
2d. Competing articles: [Title — Publication — Date — Angle in one sentence]
Gaps: [What was searched but not found — be specific]
```

Do not proceed to Step 3 without completing this block. If all three searches come up empty, flag it explicitly and ask the user whether to proceed with inference-only or pause for manual research.

**If research yields nothing verifiable**, note what was searched and why it came up empty. Do not fabricate statistics. Flag the gap in the brief.

---

## Step 3: Build Content Brief

Produce the brief using all inputs: transcript + context + research. Present it to the user.

```
# CONTENT BRIEF: [ARTICLE TITLE]

**Contributor:** [Name], [Title] at [Company]
**Publication:** [Client Publication]
**Date:** [today]

---

## Topic & Angle
[The specific argument this article makes — not the topic, the take. 2–3 sentences.]

## Target Reader
[The [Client Publication] reader this is written for. Role, what they're trying to solve, why this is relevant right now.]

## Core Argument
[One sentence. The single claim this article proves. If it can't be stated in one sentence, the angle isn't tight enough.]

## The Contrarian Reframe
[What does the mainstream get wrong? What does this article reveal that contradicts the obvious take?
This is the most important section of the brief. If the reframe isn't sharp, the article won't land.]

## Strongest Quote
[The single best sentence the contributor said in the interview — the line that most sharply states the
contrarian reframe or the core insight. This quote should anchor the article. If no single quote stands
alone, combine two short lines that work together. Label the timestamp or paraphrase source.]

## Evidence from Interview
[3–5 specific quotes or paraphrases from the contributor, labeled with the argument each one supports.]

## Evidence from Research
- **Historical precedent:** [Named event, dollar/outcome figure, year — what it proves] `[VERIFY]`
- **Current threat/risk data:** [Named source, specific stat, what it proves] `[VERIFY]`
- **Scale/adoption data:** [Named source, specific number, what it proves] `[VERIFY]`
- **Gaps:** [Any evidence searched but not found — flag clearly]

Note: Mark any claim that is technically specific — contract addresses, protocol version numbers, exact
dollar figures from third-party sources, named system configurations — with `[VERIFY]` inline. These tags
must survive into the Gemini draft so the editorial team knows what to fact-check before publish.

## Implementation Patterns to Cover
[List 2–4 specific, named, implementable frameworks, controls, or practices the article will show readers.
These should be named (e.g., "Least-Privilege Access", "Quorum Models", "Programmable Policy Engines") and
include specific thresholds, ratios, or configurations where available. This is the section readers act on.]

**Product/System in Action (required when contributor's company is the solution):**
If the contributor's product or system IS the solution being described, include one concrete narrative
scenario here — a specific transaction, a specific dollar amount, a before/after — that demonstrates
the architecture working in practice. Not a feature description. A moment. e.g.: "Agent attempts $25
withdrawal → enclave checks policy → no approval on file → transaction blocked. The agent cannot override
this. The funds don't move." This becomes the most vivid section in the Implementation Patterns block.

## Article Structure
1. [Section heading — conceptual, not descriptive] — [What argument it makes]
2. [Section heading] — [Argument]
3. [Section heading — Insider Mechanism Reveal] — [What "how it really works" insight goes here]
4. [Section heading — Implementation Patterns] — [What named patterns/frameworks go here]
5. [Section heading — Last Mile Proof or Concept Stack] — [What expands the scope]
6. [Section heading — Grand Vision Close] — [The new paradigm metaphor]

## Competing Content to Differentiate From
[Populate from Step 2d research — real article titles, real publications, real angles. No invented placeholders.]
- [Title — Publication — Date — What angle it takes — How this article differs]
- [Title — Publication — Date — What angle it takes — How this article differs]
- [Title — Publication — Date — What angle it takes — How this article differs]

## What This Article Is NOT About
[One sentence on scope boundary.]

## Suggested Titles
1. [Option 1]
2. [Option 2]
3. [Option 3]
```

After presenting: **"Does this brief look right? Anything to adjust before I write the full draft?"**

Wait for confirmation.

---

## Step 4: Write the Article

Once the brief is approved:

1. **Save the brief to a file:**
   `Clients/[Client Publication]/articles/[contributor-slug]-[article-slug]-brief.md`

2. **Run the Gemini writer:**
   ```bash
   cd Skills/deploy-skill
   npx tsx ../article-writer/write.ts --brief=../../Clients/[Client Publication]/articles/[brief-filename].md
   ```
   The script runs two passes automatically:
   - **Pass 1:** Writes the full article from the brief
   - **Pass 2:** Self-reviews the draft against the five writing rules, identifies any failures, and outputs a corrected version

   Final output saves to `Clients/[Client Publication]/articles/[brief-filename]-draft.md`

   **To also generate a .docx with embedded data visualizations**, add the `--docx` flag:
   ```bash
   npx tsx ../article-writer/write.ts --brief=../../Clients/[Client Publication]/articles/[brief-filename].md --docx
   ```
   This chains three additional steps after Pass 2:
   1. **Chart extraction** — Claude reads the brief and identifies 2–3 chart opportunities from the Evidence section (bar, horizontal bar, donut, or stat callout)
   2. **PNG rendering** — Playwright renders each chart using React + Recharts at 800×450px → saves to `articles/[slug]-charts/`
   3. **DOCX assembly** — Parses the draft markdown, builds a styled Word document, and embeds chart PNGs inline after their matching section headings

   Additional outputs (when --docx is used):
   - `Clients/[Client Publication]/articles/[slug]-charts.json` — chart spec manifest
   - `Clients/[Client Publication]/articles/[slug]-charts/` — rendered PNGs
   - `Clients/[Client Publication]/articles/[slug]-draft.docx` — editorial-ready Word document

   **One-time setup for chart rendering** (per machine):
   ```bash
   cd Skills/article-writer
   npm install
   npx playwright install chromium
   ```

   Also add `ANTHROPIC_API_KEY` to `Skills/article-writer/.env.local` (needed for chart extraction step).

3. **Review the draft** against the Self-Review Checklist below before presenting to the user. Specifically check:
   - All `[VERIFY]` tags are preserved and flagged to the user for editorial fact-check
   - The close introduces a paradigm metaphor — not a warning or a risk summary
   - The Implementation Patterns section has a concrete "in action" narrative if applicable

If the Gemini model name needs updating, edit the `GEMINI_MODEL` constant at the top of `article-writer/write.ts`.

---

### The Five Writing Rules

**Rule 1 — Hook with stakes, not philosophy**

Open with a specific declarative claim about what is already happening — real capital, real actors, real consequences. Not an intellectual observation about how systems work.

- ✅ *"Seven-figure sums are already moving through AI agent networks. These are not test transactions."*
- ✅ *"Five banks in Manhattan quietly decide who gets access to the dollar economy."*
- ❌ *"Every financial control ever built assumes the same thing..."* (philosophical, earns attention too slowly)
- ❌ *"Have you ever wondered how..."* (question-based — never)

**Rule 2 — Use the historical precedent as the credibility anchor**

Place the named historical failure in the 'Real Problem' section, after establishing the reframe. One specific event with a dollar figure or measurable outcome does more credibility work than three paragraphs of explanation. It signals: this author knows the territory.

Pattern: *"We have seen this before. In [year], [institution] [outcome] in [timeframe] due to [cause]. [One sentence connecting it to the argument]."*

**Rule 3 — The Implementation Patterns section is mandatory**

Every article must include a section with named, numbered, implementable patterns — not just arguments. This is what separates a [Client Publication] article from an opinion piece. Readers should be able to act on this section directly.

Pattern:
```
## [Conceptual Heading — e.g., "The Control Stack"]

**[Pattern Name 1]**
[2–3 sentences: what it is, how it works, specific configuration or threshold where applicable.
e.g., "Agents should hold only the funds necessary for their immediate function... if an agent
goes rogue, the downside is capped at the wallet balance."]

**[Pattern Name 2]**
[Same structure. Include a specific ratio, threshold, or named example.]

**[Pattern Name 3]**
[Same. Every named pattern needs at least one concrete specification — a dollar figure,
a ratio, a named protocol, a specific system — not just a description.]
```

**Rule 4 — Pacing: staccato after complex, declarative to land**

Every complex explanation must be followed by a short, stark, declarative sentence that lands the point.

- ✅ *"The money moves."*
- ✅ *"That is not a promise. It is math."*
- ✅ *"Instantly."*
- ✅ *"This is not theoretical."*
- ❌ Long explanatory sentence followed by another long explanatory sentence — the point bleeds out.

**Rule 5 — Close with a paradigm, not a warning**

The final section should introduce a conceptual frame — a new name for the world after the insight is applied. Not a summary of risks. Not a call to action. A metaphor that redefines the category.

- ✅ *"This is not just a security model. It is the operating system for autonomous financial operations."*
- ✅ *"Capital in motion. Not just moving — programmable."*
- ❌ *"Organizations that don't act now will face serious consequences."* (warning, not vision)

---

### Full Article Structure

```markdown
# [Title — Conceptual, action-oriented, specific]

*By [Contributor Name], [Title] at [Company]*

---

[Hook: 2–3 sentences. Specific, declarative, insider claim. Real capital, real actors, real scale.
No preamble. Stakes in the first sentence.]

[Thesis bridge: 1–2 sentences reframing what everyone gets wrong and what this article reveals.]

## [The 'Real' Problem — Conceptual Heading]

[Reframe the problem from surface symptom to structural issue. 2–3 paragraphs.
Open with the reframe. Then introduce the historical precedent — named event, dollar figure, timeframe.
Connect it explicitly to the argument. End the section with a short declarative impact sentence.]

## [The 'Insider' Mechanism Reveal — Conceptual Heading]

[Explain how the system actually works — the part the reader doesn't know. Define jargon in-context.
Use current threat or risk data here to prove the mechanism is active. 2–3 paragraphs.
End with: short declarative sentence that lands the implication.]

## [Dismissal of Common Take — Conceptual Heading, optional if woven into above]

[Address and dismantle the mainstream solution or understanding. Be specific — name the approach
being dismissed. 1–2 paragraphs.]

## [The Implementation Patterns — Conceptual Heading e.g., "The Control Stack"]

[**Pattern Name 1**]
[What it is, how to apply it, specific configuration or threshold.]

[**Pattern Name 2**]
[Same — include a named ratio, protocol, or dollar figure.]

[**Pattern Name 3**]
[Same. Readers should be able to act on this section immediately after reading.]

## [The 'Concept Stack' or 'Last Mile' Proof — Conceptual Heading]

[Expand to the bigger systemic implication OR prove the insight with the most specific,
non-obvious example available — a non-G10 corridor, an edge case, an underserved market.
Use the scale/adoption data here. 2 paragraphs.]

## [Grand Vision Close — Conceptual Heading]

[Introduce the paradigm metaphor. Name the new world. 1–2 paragraphs.
Final sentence must land with weight — not a warning, not a call to action.
A reframe. A new name for what's possible.]

---

*[Contributor Name] is [Title] at [Company]. [One sentence: what they're building — specific, not generic.]*
```

---

### Self-Review Checklist (Run Before Presenting)

**Research (must complete before writing)**
- [ ] Step 2 web searches were executed — not skipped because user provided materials
- [ ] Research findings block is complete with source URLs or explicit gap flags
- [ ] No statistics in the article sourced from user-provided materials without independent verification

**Hook**
- [ ] Opens with a specific declarative statement about what is already happening — not a philosophical observation, not a question

**Credibility**
- [ ] Contains at least one named historical precedent with a dollar figure, outcome, or timeline
- [ ] Contains at least one current threat/risk data point with a named source — independently verified, not just from user input
- [ ] Contains the scale/adoption statistic showing the problem is live

**Structure**
- [ ] Every section heading names a concept — not the content (e.g., "The correspondent banking trap", not "How correspondent banking works")
- [ ] The Implementation Patterns section exists with ≥2 named, specific patterns — each with a concrete threshold, ratio, or named protocol
- [ ] The mainstream take is named and specifically dismissed — not just "this is wrong" but "here's what most teams do and why it fails"

**Capitalization**
- [ ] Article title is sentence case — only proper nouns capitalized beyond first word
- [ ] All H2 section headings are sentence case
- [ ] All bold inline pattern names are sentence case
- [ ] No title case anywhere (not in title, not in headings, not in bold labels)

**Pacing**
- [ ] Every complex point is followed by a short declarative sentence (≤10 words) to land it

**Close**
- [ ] The final section introduces a new conceptual frame or paradigm metaphor — not a summary of risks or generic CTA

**Accuracy**
- [ ] Every factual claim traces to: the interview transcript, a named research source, or a verifiable public record
- [ ] No fabricated statistics — gaps flagged clearly
- [ ] All `[VERIFY]` tags from the brief are preserved in the draft — not silently removed
- [ ] Competing content section references real articles found in Step 2d — not invented placeholders

**Length**
- [ ] 900–1,200 words (lower end for sharp, argument-focused articles; upper end when implementation patterns require detail)

Revise before presenting. Do not present a first draft that fails more than one of these checks.

---

## Step 4b: Post-Processing Quality Gates

After the Gemini draft is produced (and self-reviewed in Pass 2), run these automated checks:

### AI Humanizer Check

Run `skills/_shared/humanizer-check.ts` → `checkHumanizer(articleText)` on the full draft.

- **Threshold: 85+** (higher than posts — articles have more room for AI tells to creep in)
- Long-form content is especially prone to: significance inflation, formulaic challenge/future framing, rule of three, and generic conclusions
- If score < 85: identify the specific violations and rewrite those sections. Re-run until 85+.

### Content Quality Rubric (adapted for long-form)

Run `skills/_shared/content-rubric.ts` → `scoreContent(articleText, anthropic, voiceContext)`.

- Score the article against the same 4 dimensions, but adjusted for long-form:
  - **Hook Power** → Opening section (first 3 paragraphs)
  - **Voice Authenticity** → Does it sound like the contributor, not a generic analyst?
  - **Value Density** → Implementation Patterns section especially
  - **Engagement Potential** → Would a reader share this? Does the reframe land?
- **Threshold: 20/25 per dimension** (higher bar than posts)

If either check fails, rewrite the flagged sections before presenting the draft to the user. Maximum 2 rewrite rounds for articles (they're longer and more expensive to iterate).

---

## Step 5: Persist Output

After producing the article:

1. **Upsert to Supabase `contributor_articles` table:**
   - `contributor_id`: look up from `contributors` table by name (or ask user)
   - `plan_id`: if known, link to the `contributor_content_plans` row
   - `title`: final article title
   - `brief`: Step 3 brief markdown
   - `interview_transcript`: raw transcript (if provided)
   - `draft`: full article markdown
   - `status`: "draft"

   ```
   POST https://yvarbbnzspppmvciaqvd.supabase.co/rest/v1/contributor_articles
   Headers:
     apikey: [SUPABASE_SERVICE_KEY from Skills/.env.local]
     Authorization: Bearer [SUPABASE_SERVICE_KEY]
     Content-Type: application/json
     Prefer: return=representation
   ```

2. **Write local file:**
   `Clients/[Client Publication]/articles/[contributor-slug]-[article-slug].md`
   File contains: brief + `---` divider + full article draft.

3. **Create Notion page** using `notion-create-pages` MCP tool:
   - Target: EXTERNAL Documents DB: `2b171f4be481801e8a07f23cc04ba7fa`
   - Title: `[Contributor Name] — [Article Title] (Draft)`
   - Body: full article markdown
   - Save returned Notion URL back to the Supabase row

4. Confirm to user: "Article saved. Notion draft → [URL]. Ready for editorial review."

---

## Quality Bar

This article publishes under the contributor's byline. It must:
- Open with stakes that create immediate tension — not a philosophical warm-up
- Contain named evidence (historical precedent + current data) — not just the contributor's opinion
- Give readers a named, actionable implementation framework — not just an argument
- Close with a paradigm, not a warning
- Sound like the contributor — grounded in what they actually said, amplified by what research confirms

If the transcript is thin: flag it before writing. A weak transcript without supplemental research produces a weak article. Surface the gap now — not after the draft.
