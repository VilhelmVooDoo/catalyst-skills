---
name: case-study-writer
description: >
  Writes pipeline-first B2B case studies from client data, interview transcripts,
  or performance metrics. Outputs to Notion Case Studies database. Use when the user
  mentions case studies, customer stories, client success stories, /customers page
  content, or wants to document results for a specific client engagement. Do NOT use
  for testimonial quotes alone (those are just pull quotes, not full case studies).
metadata:
  author: Catalyst GTM Agency
  version: 1.0.0
  category: content-production
  dependencies: Notion MCP
  schedule: on-demand
---

# Case Study Writer

## Overview

Produces ~800-word, pipeline-first B2B case studies for the Catalyst GTM /customers page. Every case study connects Catalyst's work directly to business outcomes — pipeline generated, revenue closed, deals influenced, cost-per-lead reduction. Vanity metrics (followers, impressions, engagement rate) are supporting evidence only, never the headline.

The benchmark is [Verbatim Labs /customers](https://www.verbatimlabs.com/customers): outcome-obsessed, ~800 words, 60% results / 40% process, decision-maker quotes about business impact.

## Notion Target

- **Database:** Case Studies — `12771f4be481807ea272cd1d171aff6e`
- **Data Source:** `collection://1c7d907a-02e6-4fc2-92b8-ae1842700cbf`
- **Schema:** Client (title), Status, Tags, Owner, Project Start Date, Project Due Date
- **Status flow:** Not started → Interview → Writing → Editing → Done → Published

## The Rules

### 1. Hero Metrics Must Be Business Outcomes

The three hero stats at the top of every case study follow this hierarchy:

| Priority | Metric Type | Examples |
|----------|-------------|---------|
| 1 (MUST lead) | Pipeline / Revenue | "$1.3M+ pipeline", "$150K deal closed", "3 retail partnerships" |
| 2 | Efficiency / Cost | "$11 cost per MQL", "90% time saved", "203% efficiency gain" |
| 3 | Scale / Volume | "2,700 leads", "70+ demos", "500 MQLs/month" |

**Never lead with:** follower growth, engagement rate, impressions, post reach, content volume.

If pipeline dollar value is not directly known, estimate it:
```
Pipeline estimate = Leads × SQL conversion rate × Close rate × Estimated ACV

Conservative defaults by vertical:
- SaaS:        5% SQL rate × 20% close × $50-75K ACV
- HR Tech:     5% SQL rate × 15% close × $30-50K ACV
- Fintech:     5% SQL rate × 20% close × $50-100K ACV
- E-commerce:  3% SQL rate × 15% close × $25-50K ACV
- Beauty/CPG:  N/A — use partnership count or retail doors instead
```

Always flag estimated metrics with "estimated" or "~" in the text. Never present estimates as confirmed numbers.

### 2. Structure — Challenge → Solution → Results

Every case study follows this exact structure. No exceptions.

```
# [Headline: Company + Verb + Pipeline Metric + Timeframe]

**[Metric 1]** [pipeline/revenue — MUST be first]
**[Metric 2]** [efficiency/cost]
**[Metric 3]** [scale/volume]

> "[Quote about business impact — NOT about process]"

**[Name]**, [Title] at [Company]

---

## Challenge
### [One-line summary of business problem]

[2-3 paragraphs. Focus on: revenue at stake, competitive pressure,
sales cycle friction, resource constraints. Quantify the "before" state.]

---

## Solution
### [One-line summary of what Catalyst did]

[2-3 short benefit blocks. Bold the benefit name. Keep each to 2-3 sentences.
Focus on WHAT changed, not HOW the sausage was made. No internal process details.
No mention of "weekly calls" or "content calendars" — prospects don't care.]

---

## Results
### [One-line summary tying back to pipeline/revenue]

**[Metric 1]** [with context]
**[Metric 2]** [with context]
**[Metric 3]** [with context]

[1-2 paragraphs on business impact: deals closed, sales conversations changed,
enterprise buyers reached, pipeline created. Name specific companies where possible.]

> "[Closing quote — about ROI, pipeline, or business transformation]"

---

**[Company]**
**Industry:** X
**Funding:** X (if known)
**Stage:** X
**HQ:** X
```

### 3. Headline Formula

```
How [Company] [Past-tense verb] [Pipeline metric] [Timeframe qualifier]
```

**Strong headlines (pipeline-first):**
- "How Coinflow Generated $1M+ in Pipeline and 2,700 Enterprise Leads in 7 Months"
- "How Abode Closed a $150K Enterprise Deal from LinkedIn Content"
- "How Fazit Beauty Landed 3 Major Retail Partnerships Through LinkedIn"

**Weak headlines (vanity-first) — NEVER write these:**
- "How X Grew Engagement 85% in 90 Days"
- "How X Doubled Their LinkedIn Following"
- "How X Got 100K Impressions"

### 4. Word Count and Ratio

- **Target:** 700-850 words total
- **Challenge:** ~150 words (20%)
- **Solution:** ~200 words (25%)
- **Results:** ~250 words (30%)
- **Hero + quotes + company profile:** ~200 words (25%)

If a draft exceeds 900 words, cut from Solution first. Process detail is always the most expendable.

### 5. Quotes

Every case study needs exactly 2 quotes:
1. **After hero metrics** — about the business problem or transformation (sets the stakes)
2. **End of Results** — about ROI, pipeline impact, or recommendation (closes with proof)

**Strong quotes (business impact):**
- "We landed a $150K deal in month 12 — that alone paid for the entire year three times over."
- "Our sales team uses the content to close deals."
- "When we walk into enterprise deals, buyers already trust our expertise."

**Weak quotes (process praise) — avoid or reframe:**
- "Great to work with" → reframe: "The system runs on 45 minutes of my time per week"
- "Really organized team" → reframe: "They freed me to focus on selling instead of posting"
- "Love the content" → reframe: "The content shortened our sales cycle"

If the only available quotes are process-praise, reframe them toward the business outcome they enabled.

### 6. What Never Belongs in a Case Study

- Internal process details (weekly interview schedule, content review workflow)
- Catalyst team structure or methodology names
- Engagement rate as a standalone metric without business context
- Follower count as a hero metric
- Predictions or projections ("on track to hit $X by Q4")
- Competitor comparisons by name
- "Vanity math" (e.g., "13,370% engagement increase" — reframe as what it produced)

### 7. Tags

Assign exactly one tag per case study based on client vertical:
- **SaaS** — B2B software companies
- **Agency** — service businesses
- **FinTech** — payment, banking, crypto, stablecoin
- **Ecom** — e-commerce, DTC, retail, beauty/CPG
- **VC** — venture capital, investment firms

## Workflow

### From Interview Transcript

1. Read transcript (likely in the Case Studies DB as a linked sub-page)
2. Extract: company background, business problem, quantified before-state, what changed, quantified results, 2 strongest quotes
3. Calculate pipeline estimate if direct pipeline data isn't available
4. Write case study following the structure above
5. Update the Notion page with the new content
6. Set Status to "Editing" (human review before Done)

### From Performance Data

1. Gather metrics from Supabase, Ordinal, or client-provided data
2. Identify the strongest pipeline/revenue metric — this becomes the headline
3. Build backward: what problem did this solve? What did Catalyst do?
4. Write case study following the structure above
5. Flag any estimated metrics and any quotes that need client approval

### From Existing Case Study (Upgrade)

1. Fetch current Notion page content
2. Audit against this skill's rules — check: hero metrics pipeline-first? Under 850 words? Quotes about business impact? Solution section lean?
3. Rewrite with pipeline-first framing
4. Replace content on the existing Notion page

## Quality Checklist

Before marking any case study as Done, verify:

- [ ] Headline contains a pipeline/revenue metric
- [ ] First hero stat is pipeline, revenue, or deals — not engagement/followers
- [ ] Under 850 words
- [ ] Solution section is under 200 words
- [ ] Both quotes reference business outcomes
- [ ] No internal process details leaked
- [ ] Pipeline estimates flagged with "estimated" or "~"
- [ ] Company profile block present at bottom
- [ ] Tag assigned
- [ ] No filler language, no padding
